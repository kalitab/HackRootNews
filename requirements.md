# AI News Engine - Product Requirements Document

## 1. Executive Summary

### Concept
A zero-latency, AI-verified news ecosystem that aggregates raw data from social media and processes it into hyper-specialized content for students and investors.

### The Value Proposition
**Speed of Twitter + Trust of a Newspaper + Depth of a Tutor**

We bridge the gap between fast but unverified social media and slow but trusted traditional media, delivering instant, verified, and contextualized news.

---

## 2. Problem Statement

### The Core Trade-off
Currently, consumers face a binary choice:
- **Fast News**: Twitter/Telegram (unverified, noisy, prone to misinformation)
- **Verified News**: Traditional TV/Newspapers (slow, delayed, often too late to act)

### Target Pain Points

#### The Student's Challenge
- **Audience**: Competitive exam aspirants (UPSC, etc.)
- **Pain**: Waste 2+ hours daily filtering noise from multiple newspapers
- **Need**: Syllabus-relevant news with context, delivered in digestible reel format
- **Gap**: No tool maps breaking news to exam syllabus topics automatically

#### The Trader's Challenge
- **Audience**: Retail investors and traders
- **Pain**: Financial news arrives too late or buried in complex jargon
- **Need**: Actionable insights with sentiment analysis and trend correlation
- **Gap**: No bridge between breaking news and trading strategy

---

## 3. Solution: The AI News Engine

### Three-Layer Architecture

#### Layer 1: The Aggregation Engine (Input)
**Purpose**: Real-time data ingestion from social media sources

**Sources**:
- Twitter (X) - Direct API pipeline
- Telegram - Channel monitoring
- Instagram - Trending content tracking

**Mechanism**:
- Monitor "spike signals" in specific hashtags (#ElectionResults, #MarketCrash, #ForeignPolicy)
- Process raw data the moment it's posted
- No dependency on traditional journalism cycles

**USP**: Zero-Delay architecture

#### Layer 2: The Trust Protocol (AI Agent)
**Purpose**: Verification and credibility scoring

**The Gatekeeper Function**:
- Cross-reference incoming social media claims against verified databases
- Sources: Official government handles, verified news agencies, historical data
- Assign a "Truth Score" to each piece of content

**Example Workflow**:
1. Viral tweet claims: "GDP is down"
2. AI instantly checks official government data releases
3. If match → Pass with high trust score
4. If mismatch → Flag as misinformation

#### Layer 3: The Content Factory (Output)
**Purpose**: Automated content generation for immediate consumption

**Gen-AI Video Integration**:
- Scrape verified text content
- Convert to 60-second video summary
- Use stock footage + AI voiceover
- Deliver in reel format for maximum engagement

---

## 4. Product Verticals

### Vertical A: "The Aspirant's Edge" (Students)

#### Core Feature: Automated Syllabus Mapping

**Workflow**:
1. **Detection**: AI identifies relevant news (e.g., "Prime Minister visits France")
2. **Noise Elimination**: Strip away non-essential details (political fluff, ceremonial aspects)
3. **Context Injection**: Retrieve background context
   - Example: "This impacts India-France Strategic Partnership"
   - Specific areas: Defense (Rafale), Nuclear Energy (Jaitapur)
4. **Output**: 
   - Bulleted summary with exam-relevant points
   - 1-minute AI video explaining implications
   - Direct mapping to syllabus topics (Foreign Policy, International Relations)

**Value Proposition**: Transform 2+ hours of newspaper reading into 15 minutes of focused learning

---

### Vertical B: "Market Alpha" (Finance)

#### Core Feature: Sentiment to Strategy Decoder

**Workflow**:
1. **Tracking**: Monitor breakout financial news (e.g., "Fed Rate Hike")
2. **Simplification**: Translate jargon to plain language
   - From: "Hawkish stance on monetary policy"
   - To: "Loans will get expensive, markets might fall"
3. **Trend Reversal Alert**: Historical correlation analysis
   - Show how similar news impacted Gold/Silver prices
   - Identify potential trend reversals
4. **Output**:
   - Plain-language summary
   - Actionable trading insights
   - Historical pattern matching

**Value Proposition**: Bridge the gap between breaking news and trading strategy

---

## 5. Technical Architecture

### System Components

#### Ingestion Layer
- **Technology**: Webhooks & APIs
- **Sources**: Twitter/Telegram/Instagram
- **Function**: Real-time data capture

#### Processing Layer
- **LLM (Large Language Model)**: Text analysis and understanding
- **RAG (Retrieval-Augmented Generation)**: Fact-checking against trusted database
- **Verification Engine**: Cross-reference and truth scoring

#### Production Layer
- **Text-to-Video Pipeline**: Automated video generation
- **Content Formatting**: Reel-optimized output
- **Quality Control**: Automated review before publishing

#### Delivery Layer
- **Platform**: Mobile App
- **Notification System**: Push notifications for breaking verified news
- **Personalization**: User-specific content filtering (syllabus topics, trading interests)

---

## 6. Key Differentiators

1. **Zero-Latency**: Process news at social media speed
2. **AI Verification**: Trust score on every piece of content
3. **Context Intelligence**: Not just what happened, but why it matters
4. **Hyper-Personalization**: Syllabus mapping for students, sentiment analysis for traders
5. **Reel Format**: Digestible 60-second videos for maximum engagement

---

## 7. Success Metrics

### For Students
- Time saved per day (target: reduce from 2+ hours to <30 minutes)
- Syllabus coverage accuracy
- User engagement with video content

### For Traders
- Speed to insight (news to actionable summary)
- Accuracy of sentiment analysis
- User-reported trading decisions influenced

### Platform-wide
- Truth score accuracy rate
- Content generation speed (target: <60 seconds from detection to video)
- User retention and daily active usage
