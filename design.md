# AI News Engine - System Design Document

## 1. System Overview

### Architecture Pattern
**Event-Driven Microservices Architecture** with real-time streaming pipelines and AI processing layers.

### Core Principles
- **Real-time First**: Sub-second latency from ingestion to processing
- **Scalability**: Handle 10K+ social media events per second
- **Reliability**: 99.9% uptime with fault-tolerant design
- **Modularity**: Independent services for easy scaling and maintenance

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        INGESTION LAYER                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │
│  │ Twitter  │  │ Telegram │  │Instagram │                     │
│  │   API    │  │   Bot    │  │   API    │                     │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                     │
│       │             │             │                             │
│       └─────────────┴─────────────┘                             │
│                     │                                           │
└─────────────────────┼───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MESSAGE QUEUE (Kafka)                        │
│              Topic: raw-social-media-events                     │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PROCESSING LAYER                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Spike      │  │ Verification │  │ Context      │         │
│  │  Detection   │→ │   Engine     │→ │ Enrichment   │         │
│  │   Service    │  │  (AI Agent)  │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                   CONTENT GENERATION LAYER                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Syllabus   │  │  Sentiment   │  │ Video Gen    │         │
│  │   Mapper     │  │  Analyzer    │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DELIVERY LAYER                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Mobile     │  │    Push      │  │   Content    │         │
│  │     API      │  │Notification  │  │     CDN      │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Component Design

### 3.1 Ingestion Layer

#### Twitter Ingestion Service
**Technology**: Node.js + Twitter API v2

**Responsibilities**:
- Monitor filtered streams for specific hashtags
- Track trending topics in real-time
- Handle rate limiting and reconnection logic

**Configuration**:
```json
{
  "tracked_hashtags": [
    "#ElectionResults", "#MarketCrash", "#ForeignPolicy",
    "#GDP", "#Budget", "#FedRate", "#CryptoNews"
  ],
  "rate_limit": "500 requests/15min",
  "retry_strategy": "exponential_backoff"
}
```

#### Telegram Ingestion Service
**Technology**: Python + Telethon

**Responsibilities**:
- Monitor specific channels (news agencies, official handles)
- Extract messages with media
- Handle channel authentication

#### Instagram Ingestion Service
**Technology**: Python + Instagram Graph API

**Responsibilities**:
- Track trending reels and posts
- Monitor verified news accounts
- Extract hashtags and captions

**Output Format** (All Services):
```json
{
  "event_id": "uuid",
  "source": "twitter|telegram|instagram",
  "timestamp": "ISO8601",
  "content": {
    "text": "string",
    "media_urls": ["url1", "url2"],
    "hashtags": ["tag1", "tag2"],
    "author": {
      "handle": "string",
      "verified": boolean,
      "followers": number
    }
  },
  "metadata": {
    "engagement": {
      "likes": number,
      "shares": number,
      "comments": number
    }
  }
}
```

---

### 3.2 Message Queue

**Technology**: Apache Kafka

**Topics**:
- `raw-social-media-events`: Incoming unprocessed data
- `spike-detected-events`: Events that passed spike detection
- `verified-events`: Events that passed verification
- `enriched-events`: Events with added context
- `ready-for-generation`: Final events ready for content creation

**Configuration**:
- Partitions: 10 (for parallel processing)
- Replication Factor: 3
- Retention: 7 days

---

### 3.3 Processing Layer

#### Spike Detection Service
**Technology**: Python + Redis

**Algorithm**:
```python
# Pseudo-code
def detect_spike(event):
    hashtag = event.hashtags[0]
    current_count = redis.incr(f"count:{hashtag}:{current_minute}")
    
    # Get baseline (average of last 10 minutes)
    baseline = get_average_count(hashtag, last_10_minutes)
    
    # Spike threshold: 3x baseline
    if current_count > baseline * 3:
        return True, calculate_spike_score(current_count, baseline)
    
    return False, 0
```

**Responsibilities**:
- Track hashtag frequency in real-time
- Identify abnormal spikes (3x+ baseline)
- Calculate spike score (urgency metric)
- Filter out noise (low engagement posts)

**Output**:
```json
{
  "event_id": "uuid",
  "spike_score": 0.85,
  "spike_reason": "3.2x baseline for #MarketCrash",
  "priority": "high|medium|low"
}
```

---

#### Verification Engine (AI Agent)
**Technology**: Python + LangChain + OpenAI GPT-4

**Architecture**:
```
Input Event
    ↓
Extract Claims
    ↓
┌─────────────────────────────────┐
│  RAG (Retrieval-Augmented Gen)  │
│                                 │
│  Vector DB: Pinecone            │
│  - Official govt statements     │
│  - Verified news archives       │
│  - Historical data              │
└─────────────────────────────────┘
    ↓
Cross-Reference
    ↓
Calculate Truth Score
    ↓
Output: Verified Event
```

**Verification Process**:
1. **Claim Extraction**: Use LLM to identify factual claims
2. **Source Check**: Verify author credibility
3. **Cross-Reference**: Query vector DB for matching verified sources
4. **Temporal Check**: Ensure claim timing makes sense
5. **Scoring**: Calculate truth score (0-100)

**Truth Score Algorithm**:
```python
def calculate_truth_score(event, references):
    score = 0
    
    # Author credibility (0-30 points)
    if event.author.verified:
        score += 20
    score += min(event.author.followers / 100000, 10)
    
    # Source matching (0-40 points)
    matching_sources = find_matching_sources(event.content, references)
    score += len(matching_sources) * 10  # Max 4 sources
    
    # Engagement quality (0-20 points)
    engagement_ratio = event.engagement.shares / event.engagement.likes
    score += min(engagement_ratio * 100, 20)
    
    # Temporal consistency (0-10 points)
    if is_temporally_consistent(event):
        score += 10
    
    return min(score, 100)
```

**Thresholds**:
- Score ≥ 70: Auto-approve
- Score 40-69: Human review queue
- Score < 40: Auto-reject

**Output**:
```json
{
  "event_id": "uuid",
  "truth_score": 85,
  "verification_status": "verified|pending|rejected",
  "matched_sources": [
    {
      "source": "Official Govt Handle",
      "url": "https://...",
      "confidence": 0.92
    }
  ],
  "claims": [
    {
      "claim": "GDP growth is 7.2%",
      "verified": true,
      "source": "Ministry of Finance"
    }
  ]
}
```

---

#### Context Enrichment Service
**Technology**: Python + LangChain + GPT-4

**Responsibilities**:
- Add background context to verified events
- Map to relevant domains (syllabus topics, market sectors)
- Generate "why it matters" explanations

**For Students**:
```python
def enrich_for_students(event):
    # Map to syllabus topics
    topics = syllabus_mapper.map(event.content)
    
    # Generate context
    context = llm.generate(
        prompt=f"""
        News: {event.content}
        Syllabus Topics: {topics}
        
        Provide:
        1. Background context (2-3 sentences)
        2. Key points for exam preparation
        3. Related topics to study
        """
    )
    
    return {
        "syllabus_topics": topics,
        "context": context,
        "exam_relevance": calculate_relevance(topics)
    }
```

**For Traders**:
```python
def enrich_for_traders(event):
    # Sentiment analysis
    sentiment = analyze_sentiment(event.content)
    
    # Historical correlation
    correlations = find_historical_patterns(event.content)
    
    # Simplify jargon
    simplified = llm.generate(
        prompt=f"""
        Financial news: {event.content}
        
        Translate to plain language and provide:
        1. What happened (simple terms)
        2. Market impact prediction
        3. Affected sectors/assets
        """
    )
    
    return {
        "sentiment": sentiment,
        "market_impact": correlations,
        "simplified_explanation": simplified
    }
```

---

### 3.4 Content Generation Layer

#### Syllabus Mapper Service
**Technology**: Python + Vector Database (Pinecone)

**Syllabus Database Structure**:
```json
{
  "exam": "UPSC",
  "subject": "General Studies - Paper 2",
  "topic": "International Relations",
  "subtopics": [
    "India-France Relations",
    "Defense Cooperation",
    "Nuclear Energy Agreements"
  ],
  "keywords": ["france", "rafale", "jaitapur", "strategic partnership"],
  "embedding": [0.123, 0.456, ...]
}
```

**Mapping Process**:
1. Generate embedding for news content
2. Similarity search in vector DB
3. Return top 3 matching topics
4. Calculate relevance score

---

#### Sentiment Analyzer Service
**Technology**: Python + FinBERT (Financial Sentiment Model)

**Analysis Output**:
```json
{
  "overall_sentiment": "bearish|bullish|neutral",
  "confidence": 0.87,
  "affected_sectors": ["banking", "real_estate"],
  "predicted_impact": {
    "stocks": "negative",
    "gold": "positive",
    "bonds": "neutral"
  },
  "historical_correlation": {
    "similar_events": 12,
    "avg_market_reaction": "-2.3%",
    "recovery_time": "3 days"
  }
}
```

---

#### Video Generation Service
**Technology**: Python + FFmpeg + ElevenLabs (Voice) + Stable Diffusion (Visuals)

**Pipeline**:
```
Text Content
    ↓
Generate Script (GPT-4)
    ↓
┌─────────────┬─────────────┐
│   Visual    │    Audio    │
│  Generation │  Generation │
│             │             │
│ Stable      │ ElevenLabs  │
│ Diffusion   │    TTS      │
└─────────────┴─────────────┘
    ↓           ↓
    └─────┬─────┘
          ↓
    FFmpeg Composition
          ↓
    60-sec Video (MP4)
          ↓
    Upload to CDN
```

**Script Template**:
```
[0-10s]: Hook - "Breaking: [Headline]"
[10-30s]: What happened - Key facts
[30-50s]: Why it matters - Context & implications
[50-60s]: Takeaway - Action items or key learning
```

**Technical Specs**:
- Resolution: 1080x1920 (vertical/reel format)
- Duration: 60 seconds
- Format: MP4 (H.264)
- Subtitles: Burned-in (accessibility)
- File size: <10MB

---

### 3.5 Delivery Layer

#### Mobile API
**Technology**: Node.js + Express + GraphQL

**Endpoints**:
```graphql
type Query {
  # Get personalized feed
  getFeed(
    userType: UserType!
    topics: [String!]
    limit: Int
  ): [NewsItem!]!
  
  # Get specific news item
  getNewsItem(id: ID!): NewsItem
  
  # Search news
  searchNews(
    query: String!
    filters: SearchFilters
  ): [NewsItem!]!
}

type NewsItem {
  id: ID!
  headline: String!
  summary: String!
  videoUrl: String!
  truthScore: Int!
  timestamp: DateTime!
  category: Category!
  
  # Student-specific
  syllabusTopics: [SyllabusTopic!]
  examRelevance: Int
  
  # Trader-specific
  sentiment: Sentiment
  marketImpact: MarketImpact
}

type Mutation {
  # User preferences
  updatePreferences(input: PreferencesInput!): User!
  
  # Feedback
  reportNews(id: ID!, reason: String!): Boolean!
  rateNews(id: ID!, rating: Int!): Boolean!
}
```

---

#### Push Notification Service
**Technology**: Firebase Cloud Messaging (FCM)

**Notification Strategy**:
```python
def should_notify(user, news_item):
    # Priority-based
    if news_item.spike_score > 0.9:
        return True  # Breaking news
    
    # Personalization
    if user.type == "student":
        if news_item.exam_relevance > 70:
            return True
    
    if user.type == "trader":
        if news_item.sentiment.confidence > 0.8:
            return True
    
    # Frequency cap: Max 10 notifications/day
    if user.notification_count_today >= 10:
        return False
    
    return False
```

**Notification Payload**:
```json
{
  "title": "Breaking: Fed Rate Hike Announced",
  "body": "Markets expected to react. Tap for analysis.",
  "data": {
    "news_id": "uuid",
    "category": "finance",
    "priority": "high"
  },
  "android": {
    "priority": "high",
    "notification": {
      "sound": "default",
      "click_action": "OPEN_NEWS_DETAIL"
    }
  }
}
```

---

## 4. Data Models

### User Model
```json
{
  "user_id": "uuid",
  "user_type": "student|trader",
  "profile": {
    "name": "string",
    "email": "string",
    "phone": "string"
  },
  "preferences": {
    "student": {
      "exam": "UPSC|CAT|GATE",
      "subjects": ["International Relations", "Economy"],
      "notification_frequency": "high|medium|low"
    },
    "trader": {
      "interests": ["stocks", "crypto", "forex"],
      "risk_profile": "aggressive|moderate|conservative",
      "trading_style": "day_trader|swing_trader|investor"
    }
  },
  "settings": {
    "notifications_enabled": boolean,
    "video_autoplay": boolean,
    "data_saver_mode": boolean
  }
}
```

### News Item Model
```json
{
  "news_id": "uuid",
  "headline": "string",
  "summary": "string",
  "full_content": "string",
  "video_url": "string",
  "thumbnail_url": "string",
  "source_events": ["event_id1", "event_id2"],
  "truth_score": number,
  "verification_details": {
    "status": "verified|pending|rejected",
    "matched_sources": [],
    "verified_at": "timestamp"
  },
  "category": "politics|economy|international|market|tech",
  "tags": ["tag1", "tag2"],
  "student_metadata": {
    "syllabus_topics": [],
    "exam_relevance": number,
    "context": "string",
    "key_points": []
  },
  "trader_metadata": {
    "sentiment": {},
    "market_impact": {},
    "simplified_explanation": "string"
  },
  "engagement": {
    "views": number,
    "likes": number,
    "shares": number,
    "avg_watch_time": number
  },
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

---

## 5. Database Design

### Primary Database: PostgreSQL
**Tables**:
- `users`: User profiles and preferences
- `news_items`: Processed news content
- `user_interactions`: Views, likes, shares
- `notifications`: Notification history
- `feedback`: User reports and ratings

### Vector Database: Pinecone
**Indexes**:
- `syllabus-topics`: Exam syllabus embeddings
- `verified-sources`: Historical verified news embeddings
- `news-archive`: Past news items for similarity search

### Cache: Redis
**Use Cases**:
- Spike detection counters
- User session data
- API rate limiting
- Real-time leaderboards (trending topics)

### Object Storage: AWS S3
**Buckets**:
- `videos`: Generated video content
- `thumbnails`: Video thumbnails
- `media-archive`: Original social media content

---

## 6. Scalability Considerations

### Horizontal Scaling
- All services containerized (Docker)
- Orchestration: Kubernetes
- Auto-scaling based on queue depth

### Load Balancing
- API Gateway: Kong
- Load Balancer: NGINX
- CDN: CloudFlare

### Performance Targets
- Ingestion to verification: <5 seconds
- Verification to video generation: <30 seconds
- Total latency (event to user): <60 seconds
- API response time: <200ms (p95)
- Video load time: <2 seconds

---

## 7. Security & Privacy

### Data Protection
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- PII anonymization in logs

### Authentication
- JWT-based authentication
- OAuth 2.0 for social login
- Multi-factor authentication (optional)

### API Security
- Rate limiting (100 req/min per user)
- API key rotation
- DDoS protection (CloudFlare)

### Content Moderation
- Automated profanity filter
- NSFW content detection
- User reporting system
- Human moderation queue

---

## 8. Monitoring & Observability

### Metrics
- **System**: CPU, memory, disk, network
- **Application**: Request rate, error rate, latency
- **Business**: News processed, videos generated, user engagement

### Logging
- Centralized logging: ELK Stack (Elasticsearch, Logstash, Kibana)
- Log levels: ERROR, WARN, INFO, DEBUG
- Structured logging (JSON format)

### Alerting
- PagerDuty integration
- Alert conditions:
  - Service down >1 minute
  - Error rate >5%
  - Queue depth >10K messages
  - Truth score accuracy <80%

### Dashboards
- Real-time system health
- Content pipeline metrics
- User engagement analytics
- Revenue and growth metrics

---

## 9. Deployment Strategy

### Environments
- **Development**: Local Docker Compose
- **Staging**: Kubernetes cluster (2 nodes)
- **Production**: Kubernetes cluster (10+ nodes, multi-region)

### CI/CD Pipeline
```
Code Push (GitHub)
    ↓
GitHub Actions
    ↓
Run Tests (Unit + Integration)
    ↓
Build Docker Images
    ↓
Push to Container Registry
    ↓
Deploy to Staging
    ↓
Automated E2E Tests
    ↓
Manual Approval
    ↓
Deploy to Production (Blue-Green)
```

### Rollback Strategy
- Blue-green deployment
- Automated rollback on error rate spike
- Database migrations: Backward compatible

---

## 10. Future Enhancements

### Phase 2 Features
- Multi-language support (Hindi, Spanish, etc.)
- Live news streaming
- Interactive quizzes for students
- Paper trading simulator for traders
- Community features (comments, discussions)

### AI Improvements
- Custom fine-tuned models for domain-specific verification
- Predictive analytics (forecast news trends)
- Personalized content generation
- Voice-based news consumption

### Platform Expansion
- Web application
- Browser extension
- Smart TV app
- Voice assistant integration (Alexa, Google Home)
