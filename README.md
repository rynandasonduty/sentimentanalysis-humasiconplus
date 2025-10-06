# PLN ICON PLUS - Sentiment Analysis Dashboard
## Technical Documentation & System Architecture (built with the help of AI)

---

## 📋 Table of Contents 
1. [Executive Summary](#executive-summary)
2. [Business Objectives](#business-objectives)
3. [System Architecture](#system-architecture)
4. [Technology Stack](#technology-stack)
5. [Data Flow & Processing Pipeline](#data-flow--processing-pipeline)
6. [Feature Specifications](#feature-specifications)
7. [Database Design](#database-design)
8. [API Design](#api-design)
9. [Performance & Scalability Metrics](#performance--scalability-metrics)

---

## 1. Executive Summary

**PLN ICON PLUS Sentiment Analysis Dashboard** adalah platform web intelligence yang dirancang untuk memantau, menganalisis, dan memvisualisasikan sentimen publik terhadap PLN ICON PLUS secara real-time dari berbagai sumber media sosial dan berita online.

### Key Capabilities:
- **Multi-source Data Aggregation**: 7+ platforms including X/Twitter, YouTube, Instagram, Facebook, Reddit, TikTok, News Articles
- **AI-powered Sentiment Analysis**: Klasifikasi positif, negatif, dan netral dengan IndoBERT dan VADER
- **Real-time Monitoring Dashboard**: Visualisasi interaktif dengan React dan D3.js
- **Advanced Filtering & Search**: Tier-based categorization dan pencarian penuh teks
- **Automated Bi-weekly Reporting**: Export ke PDF/Excel dengan jadwal otomatis
- **Aspect-based Sentiment Analysis**: Monitoring untuk 7 aspek PLN ICON PLUS

---

## 2. Business Objectives

### Primary Goals:
1. **Brand Reputation Management**: Memantau persepsi publik terhadap PLN ICON PLUS secara real-time
2. **Crisis Detection**: Identifikasi dini isu negatif yang berpotensi viral
3. **Competitive Intelligence**: Analisis positioning brand di industri
4. **Data-Driven Decision Making**: Menyediakan insights untuk strategi komunikasi dan marketing
5. **Stakeholder Reporting**: Laporan berkala untuk manajemen dan stakeholder

### Success Metrics:
- Data collection coverage: >90%
- Sentiment accuracy: >85%
- Dashboard response time: <2 detik
- Report generation: <30 detik
- System uptime: 99.5%

---

## 3. System Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Layer 1: Data Acquisition"
        A1["Web Scrapers\nNews Sites & Articles\nSelenium + BeautifulSoup"]
        A2["Social Media APIs\nTwitter, YouTube, Instagram\nFacebook, Reddit, TikTok"]
        A3["Scheduling System\nCron Jobs + Webhooks\nQueue Management"]
    end

    subgraph "Layer 2: Data Processing & NLP"
        B1["Data Cleaning Pipeline\nText Preprocessing\nLanguage Detection\nDeduplication"]
        B2["Sentiment Analysis\nIndoBERT Model\nVADER Fallback\nMulti-class Classification"]
        B3["Named Entity Recognition\nLocation, Product\nPerson, Competitor"]
        B4["Aspect-Based Analysis\n7 PLN ICON PLUS Aspects\nKeyword Classification"]
    end

    subgraph "Layer 3: Data Storage"
        C1(("PostgreSQL\nStructured Data\nTime-series Data"))
        C2(("Redis Cache\nQuery Cache\nSession Management"))
        C3(("MinIO/S3\nRaw Data\nMedia Files\nReports"))
        C4(("Elasticsearch\nFull-text Search\nAnalytics"))
    end

    subgraph "Layer 4: Application Layer"
        D1["FastAPI Backend\nRESTful Endpoints\nAPI Gateway"]
        D2["Celery Workers\nBackground Tasks\nReport Generation"]
        D3["Email System\nNotifications\nAlerts"]
    end

    subgraph "Layer 5: Presentation"
        E1["React Dashboard\nSentiment Overview\nReal-time Charts"]
        E2["Search Interface\nAdvanced Filters\nSentiment Badges"]
        E3["Report Generator\nBi-weekly Reports\nCustom Exports"]
    end

    %% Data Flow
    A1 --> B1
    A2 --> B1
    A3 --> A1
    A3 --> A2

    B1 --> B2
    B1 --> B3
    B2 --> B4
    B3 --> B4

    B4 --> C1
    B4 --> C4
    C1 <--> C2
    C1 --> C3

    C1 --> D1
    C2 --> D1
    C4 --> D1
    D1 --> D2
    D1 --> D3

    D1 --> E1
    D1 --> E2
    D2 --> E3
    
    %% External Sources
    SRC1["Twitter/X API"] --> A2
    SRC2["YouTube Data API"] --> A2
    SRC3["News Sites\nGoogle News, Detik\nKompas, CNN"] --> A1
    SRC4["Instagram/Facebook\nMeta Graph API"] --> A2
    SRC5["TikTok/Reddit\nApify Scrapers"] --> A2
```

### 3.1 High-Level Architecture

**Arsitektur sistem menggunakan pendekatan microservices dengan 5 layer utama:**

#### **Layer 1: Data Acquisition Layer (Scraping & API Integration)**
- **Web Scrapers**: 
  - News scraper untuk artikel berita dari Google News, Detik, Kompas, CNN Indonesia, dll
  - Menggunakan rotating proxies dan rate limiting untuk menghindari blocking
  - Selenium untuk dynamic content, BeautifulSoup untuk static content
  
- **Social Media API Integrations**:
  - **X/Twitter**: Official API v2 atau Apify/RapidAPI untuk extended access
  - **YouTube**: YouTube Data API v3 untuk comments & video metadata
  - **Instagram**: Apify Instagram Scraper atau Meta Graph API (terbatas)
  - **Facebook**: Meta Graph API untuk public pages/groups
  - **Reddit**: Reddit API (PRAW) untuk submissions & comments
  - **TikTok**: Apify TikTok Scraper atau unofficial APIs
  
- **Scheduling System**:
  - Cron jobs untuk periodic scraping (setiap 2-4 jam)
  - Real-time webhooks untuk platform yang support (Twitter, Reddit)
  - Queue system untuk manage scraping tasks

#### **Layer 2: Data Processing & NLP Layer**
- **Data Cleaning Pipeline**:
  - Text preprocessing (lowercase, remove URLs, mentions, hashtags cleanup)
  - Language detection (fokus Bahasa Indonesia dan Inggris)
  - Duplicate detection dan deduplication
  - Spam/bot detection
  
- **Sentiment Analysis Engine**:
  - **Primary Model**: Fine-tuned Indonesian BERT (IndoBERT) untuk akurasi tinggi
  - **Secondary Model**: VADER atau TextBlob sebagai fallback
  - Multi-class classification: Positif, Negatif, Netral (dengan confidence score)
  - Aspect-based sentiment untuk 7 aspek PLN ICON PLUS
  
- **Named Entity Recognition (NER)**:
  - Ekstraksi entitas: lokasi, produk, nama orang, kompetitor
  - Topic modeling untuk kategorisasi otomatis
  
- **Aspect-Based Analysis**:
  - Analisis sentimen berdasarkan aspek spesifik dari PLN ICON PLUS
  - Menggunakan kamus kata kunci dan klasifikasi berbasis aturan
  
#### **Layer 3: Data Storage Layer**
- **Primary Database**: PostgreSQL
  - Menyimpan structured data: posts, sentiment results, user metadata
  - Full-text search dengan pg_trgm extension
  - Time-series data untuk trend analysis
  
- **Cache Layer**: Redis
  - Cache dashboard queries untuk response cepat
  - Session management
  - Rate limiting counters
  
- **Object Storage**: MinIO atau AWS S3
  - Menyimpan raw scraped data (JSON)
  - Media files (images, videos) jika diperlukan
  - Generated reports (PDF/Excel)
  
- **Search Engine**: Elasticsearch
  - Full-text search dengan advanced filtering
  - Aggregations untuk dashboard analytics
  - Real-time indexing

#### **Layer 4: Application Layer (Backend API)**
- **RESTful API** menggunakan FastAPI atau Django REST Framework
- **Endpoints**:
  - `/api/posts` - CRUD operations untuk post data
  - `/api/sentiment` - Sentiment analysis results dengan filtering
  - `/api/dashboard` - Aggregated data untuk dashboard
  - `/api/reports` - Report generation dan export
  - `/api/search` - Advanced search dengan filters
  - `/api/aspects` - Aspect-based sentiment breakdown
  
- **Background Workers**:
  - Celery workers untuk heavy processing tasks
  - Report generation queue
  - Email notification system

#### **Layer 5: Presentation Layer (Frontend)**
- **Web Dashboard** menggunakan React atau Next.js
- **Key Pages**:
  - **Dashboard Home**: Overview sentiment trends, KPI cards, charts
  - **Search Engine View**: Google-like search dengan sentiment badges
  - **Detailed Analysis**: Drill-down ke specific posts dengan context
  - **Aspect Monitoring**: 7 aspek PLN ICON PLUS dengan visualisasi
  - **Reports**: Bi-weekly automated reports dengan custom date range
  - **Settings**: Configuration untuk scraping, alerts, dll

### 3.2 Component Interaction Flow

**Sequence dari data acquisition hingga visualization:**

1. **Scheduler triggers** scraping task → Task masuk ke queue (RabbitMQ/Redis Queue)
2. **Worker picks up task** → Scrape data dari source specific (X, YouTube, etc)
3. **Raw data stored** di object storage → Data cleaning & preprocessing
4. **Cleaned data** masuk ke NLP pipeline → Sentiment classification + aspect extraction
5. **Results stored** di PostgreSQL → Indexed ke Elasticsearch
6. **Cache warm-up** untuk dashboard queries → Redis cache updated
7. **Frontend fetch** aggregated data via API → Real-time charts di dashboard
8. **User interactions** (search, filter) → Query Elasticsearch → Return sorted results
9. **Report generation** triggered (manual/scheduled) → Generate PDF/Excel → Store in S3 → Download link

### 3.3 Scalability Considerations

- **Horizontal Scaling**:
  - API servers behind load balancer (Nginx atau AWS ALB)
  - Multiple scraper workers untuk parallel processing
  - Database read replicas untuk heavy read operations
  
- **Vertical Scaling**:
  - NLP model inference pada GPU instances (optional)
  - In-memory caching untuk hot data
  
- **Data Partitioning**:
  - PostgreSQL partitioning by date (monthly partitions)
  - Elasticsearch indices per month untuk efficient queries

---

## 4. Technology Stack

### 4.1 Backend Stack

| Component | Technology | Justification |
|-----------|-----------|---------------|
| **Primary Language** | Python 3.11+ | Ekosistem NLP/ML terbaik, library lengkap untuk scraping |
| **Web Framework** | FastAPI | High performance, async support, auto API docs, type safety |
| **NLP Framework** | Hugging Face Transformers | State-of-the-art models, easy fine-tuning |
| **Sentiment Model** | IndoBERT / mBERT | Optimal untuk Bahasa Indonesia |
| **Web Scraping** | Selenium + BeautifulSoup + Scrapy | Kombinasi untuk dynamic & static content |
| **Task Queue** | Celery + Redis | Mature, reliable untuk background jobs |
| **ORM** | SQLAlchemy | Powerful, flexible, production-ready |
| **API Clients** | Tweepy, PRAW, google-api-python-client | Official/reliable clients untuk social media APIs |

### 4.2 Frontend Stack

| Component | Technology | Justification |
|-----------|-----------|---------------|
| **Framework** | Next.js 14 (React) | SSR/SSG support, optimal performance, SEO-friendly |
| **UI Library** | Tailwind CSS + shadcn/ui | Modern, customizable, production-ready components |
| **State Management** | Zustand atau TanStack Query | Lightweight, simple, excellent caching |
| **Charting** | Recharts + D3.js | Flexible, interactive visualizations |
| **Table Component** | TanStack Table | Powerful filtering, sorting, pagination |
| **Export Library** | jsPDF + xlsx | Client-side PDF/Excel generation |
| **HTTP Client** | Axios | Reliable, interceptors support |

### 4.3 Database & Storage

| Component | Technology | Justification |
|-----------|-----------|---------------|
| **Primary DB** | PostgreSQL 15+ | ACID compliant, full-text search, JSON support |
| **Cache** | Redis 7+ | Fast, versatile, pub/sub support |
| **Search Engine** | Elasticsearch 8+ | Best-in-class full-text search, analytics |
| **Object Storage** | MinIO (self-hosted) atau AWS S3 | Scalable, S3-compatible API |
| **Message Queue** | RabbitMQ atau Redis | Reliable message delivery |

### 4.4 DevOps & Infrastructure

| Component | Technology | Justification |
|-----------|-----------|---------------|
| **Containerization** | Docker + Docker Compose | Consistent environments, easy deployment |
| **Orchestration** | Kubernetes (optional) atau Docker Swarm | Auto-scaling, self-healing (jika scale besar) |
| **CI/CD** | GitHub Actions atau GitLab CI | Automated testing & deployment |
| **Monitoring** | Prometheus + Grafana | Metrics collection & visualization |
| **Logging** | ELK Stack (Elasticsearch, Logstash, Kibana) | Centralized logging, debugging |
| **Web Server** | Nginx | Reverse proxy, load balancing, static files |
| **SSL/TLS** | Let's Encrypt (Certbot) | Free, automated SSL certificates |

### 4.5 Third-Party Services

| Service | Purpose | Alternatives |
|---------|---------|--------------|
| **Apify** | Social media scraping (Instagram, TikTok) | ScraperAPI, Bright Data |
| **RapidAPI** | Extended API access untuk social media | Direct API access |
| **SerpAPI** | Google News scraping | Custom scraper |
| **SendGrid** | Email notifications untuk reports | AWS SES, Mailgun |
| **Sentry** | Error tracking & monitoring | Rollbar, Bugsnag |

---

## 5. Data Flow & Processing Pipeline

### Process Flow Diagram

```mermaid
flowchart LR
    %% Data Collection Process
    subgraph Collection ["Data Collection Process"]
        direction TB
        A1[Scheduler] --> A2{Source Type}
        A2 -->|Social Media| A3[API Integration]
        A2 -->|News Sites| A4[Web Scraping]
        A3 --> A5[Rate Limiter]
        A4 --> A5
        A5 --> A6(("Raw Storage\nS3/MinIO"))
    end

    %% Data Processing
    subgraph Processing ["Data Processing & Analysis"]
        direction TB
        B1[Data Cleaning] --> B2[Text Preprocessing]
        B2 --> B3[Language Detection]
        B3 --> B4[Sentiment Analysis]
        B4 --> B5[NER Processing]
        B5 --> B6[Aspect Analysis]
    end

    %% Data Storage
    subgraph Storage ["Data Storage & Indexing"]
        direction TB
        C1(("PostgreSQL")) --> C2(("Redis Cache"))
        C1 --> C3(("Elasticsearch"))
        C2 <--> C3
    end

    %% API & Frontend
    subgraph Frontend ["API & Presentation"]
        direction TB
        D1[FastAPI Backend] --> D2[React Dashboard]
        D1 --> D3[Search Interface]
        D1 --> D4[Report Generator]
    end

    %% Flow Connections
    Collection --> Processing
    Processing --> Storage
    Storage --> Frontend

    %% Styling note: Mermaid nodes use plain text and \n for line breaks
```

### 5.1 Data Acquisition Flow

**Step-by-step proses scraping:**

1. **Initialization**
   - Scheduler (APScheduler atau Celery Beat) triggers scraping task berdasarkan interval
   - Task parameters: source (Twitter/YouTube/etc), keywords ["PLN ICON PLUS", "PLN Icon Plus", "PLNICONPLUS"], date range
   
2. **Queue Management**
   - Task di-enqueue ke RabbitMQ/Redis dengan priority (breaking news = high priority)
   - Worker pool (5-10 workers) picks up tasks dari queue
   
3. **Source-Specific Scraping**
   - **Twitter/X**: 
     - API call dengan keyword search, filter by language (id, en)
     - Fetch tweets + metadata (user, timestamp, engagement)
     - Rate limit handling: max 450 requests/15 min
   - **YouTube**: 
     - Search videos dengan keyword, fetch comments via API
     - Parse video metadata, channel info
   - **News Articles**: 
     - Google News RSS atau SerpAPI untuk discover URLs
     - Selenium/BeautifulSoup untuk scrape content
     - Extract title, content, author, publish date
   - **Instagram/TikTok**: 
     - Apify actors untuk scrape posts/videos
     - Hashtag search, caption extraction
   
4. **Data Validation**
   - Check for required fields (text, timestamp, source)
   - Remove duplicates (hash-based deduplication)
   - Language detection, filter non-relevant languages
   
5. **Raw Storage**
   - Store raw JSON di object storage (S3/MinIO) dengan structure:
     ```
     /raw-data/{source}/{year}/{month}/{day}/{timestamp}_{id}.json
     ```
   - Backup strategy untuk disaster recovery

### 5.2 Data Processing Pipeline

**NLP & Sentiment Analysis workflow:**

1. **Text Preprocessing**
   - Lowercase conversion
   - Remove URLs, email addresses
   - Clean hashtags (keep text, remove #)
   - Remove excessive whitespace, special characters
   - Tokenization (word-level)
   - Stopword removal (optional, untuk feature extraction)
   
2. **Feature Extraction**
   - **Keyword matching**: Check mention of "PLN ICON PLUS" dan variations
   - **Entity extraction**: NER untuk lokasi, produk, competitor mentions
   - **Topic classification**: Categorize ke buckets (layanan, harga, kualitas, etc)
   
3. **Sentiment Classification**
   - **Model inference**:
     - Input: preprocessed text
     - Model: Fine-tuned IndoBERT (sequence classification)
     - Output: Probabilities [positive, neutral, negative]
     - Confidence threshold: 0.7 (jika < 0.7, mark as "uncertain")
   - **Post-processing**:
     - Apply business rules (e.g., detect sarcasm indicators)
     - Emoji sentiment analysis sebagai additional signal
     - Engagement-weighted sentiment (viral negative posts = higher priority)
   
4. **Aspect-Based Sentiment**
   - **7 Aspek PLN ICON PLUS** (contoh, akan diganti sesuai input Anda):
     - Layanan Pelanggan
     - Kualitas Produk/Jasa
     - Harga/Tarif
     - Infrastruktur
     - Inovasi
     - Reputasi Korporat
     - Sustainability/CSR
   - **Extraction method**:
     - Aspect keyword dictionary matching
     - Aspect-specific sentiment classification per aspect
     - Aggregate sentiment per aspect (positive%, negative%, neutral%)
   
5. **Scoring & Ranking**
   - **Sentiment Score**: -1 (very negative) to +1 (very positive)
   - **Influence Score**: Based on source credibility (verified: 1.5x, regular: 1.0x)
   - **Virality Score**: Engagement metrics (likes + shares + comments) / follower_count
   - **Priority Score**: Combined score untuk ranking di dashboard
   
6. **Data Enrichment**
   - Geo-tagging (jika available dari user profile)
   - Source tier assignment (Tier 1: news media, Tier 2: influencers, Tier 3: regular users)
   - Historical context (is this recurring issue?)

### 5.3 Storage & Indexing Flow

1. **PostgreSQL Storage**
   - Table: `posts` (id, source, text, sentiment, confidence, timestamp, metadata JSONB)
   - Table: `aspect_sentiments` (post_id, aspect, sentiment, score)
   - Table: `entities` (post_id, entity_type, entity_value)
   - Indexes: timestamp, sentiment, source, full-text search
   
2. **Elasticsearch Indexing**
   - Real-time indexing via webhook atau periodic sync (every 5 mins)
   - Index mapping: text (analyzed), sentiment (keyword), timestamp (date), source (keyword)
   - Aggregation-ready structure untuk dashboard queries
   
3. **Redis Caching**
   - Cache dashboard aggregations (TTL: 5 minutes)
   - Cache popular search queries (TTL: 10 minutes)
   - Store real-time counters (total posts today, sentiment breakdown)

### 5.4 Report Generation Flow

**Bi-weekly automated reporting:**

1. **Trigger**: Cron job setiap 2 minggu (Senin pagi 06:00 WIB)
2. **Data Aggregation**:
   - Query PostgreSQL untuk periode 2 minggu terakhir
   - Calculate KPIs: total mentions, sentiment breakdown, top topics, trending keywords
   - Aspect-based analysis: sentiment per aspect dengan time series
   - Top positive/negative posts (sorted by virality)
3. **Visualization Generation**:
   - Generate charts (matplotlib/plotly): line charts, bar charts, pie charts, word clouds
   - Export charts sebagai PNG untuk embed di PDF
4. **Report Assembly**:
   - Template engine (Jinja2) untuk generate HTML report
   - Convert HTML to PDF (WeasyPrint atau Playwright)
   - Generate Excel dengan raw data + pivot tables (openpyxl)
5. **Distribution**:
   - Store reports di S3 dengan expiry policy (6 bulan)
   - Send email notification dengan download link (SendGrid)
   - Available for download di dashboard

---

## 6. Feature Specifications

### 6.1 Core Features

#### **F1: Multi-Source Data Scraping**
- **Deskripsi**: Otomatis scrape data dari 7+ sources dengan keyword "PLN ICON PLUS"
- **Acceptance Criteria**:
  - Scraping berjalan setiap 2-4 jam tanpa manual intervention
  - Success rate >95% untuk available sources
  - Duplicate detection dengan akurasi >99%
  - Error handling & retry logic untuk failed requests
- **Technical Notes**:
  - Implement exponential backoff untuk API rate limits
  - Rotating proxies untuk anti-blocking
  - Logging semua scraping activities untuk audit

#### **F2: Sentiment Analysis**
- **Deskripsi**: Klasifikasi sentiment (positif, negatif, netral) untuk setiap post
- **Acceptance Criteria**:
  - Accuracy >85% pada validation dataset
  - Inference time <500ms per post
  - Confidence score disimpan untuk manual review jika <0.7
  - Support Bahasa Indonesia dan English
- **Technical Notes**:
  - Model di-host di dedicated inference server (GPU recommended)
  - Batch processing untuk efficiency (batch size: 32)
  - Periodic model retraining dengan new labeled data

#### **F3: Dashboard Visualizations**
- **Deskripsi**: Interactive dashboard dengan real-time sentiment trends
- **Components**:
  - **Overview Cards**: Total mentions (today, this week), sentiment breakdown (pie chart)
  - **Sentiment Trend**: Line chart (daily sentiment over past 30 days)
  - **Source Distribution**: Bar chart (mentions per source)
  - **Top Keywords**: Word cloud atau bar chart (top 20 keywords excluding "PLN")
  - **Aspect Radar Chart**: 7 aspects dengan sentiment scores
  - **Geographic Heatmap**: Sentiment by region (jika geo data available)
- **Acceptance Criteria**:
  - Dashboard load time <2 seconds
  - Auto-refresh setiap 5 minutes atau manual refresh button
  - Responsive design (desktop, tablet, mobile)
  - Export chart as PNG/SVG

#### **F4: Search Engine Interface**
- **Deskripsi**: Google-like search dengan sentiment badges, filters, dan pagination
- **Features**:
  - **Search bar**: Full-text search dengan autocomplete suggestions
  - **Filters**:
    - Sentiment (positive/negative/neutral multi-select)
    - Source (Twitter, YouTube, etc multi-select)
    - Date range (custom atau preset: today, this week, this month)
    - Tier (Tier 1/2/3 based on source credibility)
    - Aspect (7 aspek PLN ICON PLUS)
  - **Sorting**: Relevance, date (newest first), virality score, sentiment score
  - **Pagination**: 10/25/50 results per page
  - **Result Display**:
    - Snippet dengan highlighted keywords
    - Sentiment badge (color-coded: green/yellow/red)
    - Source icon, timestamp, engagement metrics
    - "View Original" button (open source link in new tab)
- **Acceptance Criteria**:
  - Search response time <1 second untuk <10K results
  - Accurate relevance ranking
  - Filters apply immediately tanpa page reload

#### **F5: Tier-Based Categorization**
- **Deskripsi**: Assign tier untuk setiap source berdasarkan credibility/influence
- **Tier Definitions**:
  - **Tier 1**: Major news outlets, verified official accounts (high credibility)
  - **Tier 2**: Influencers, community pages, regional news (medium credibility)
  - **Tier 3**: Individual users, unverified accounts (low credibility)
- **Implementation**:
  - Tier assignment rules di configuration file (editable via admin panel)
  - Display tier badge di search results & detail view
  - Filter by tier di search interface

#### **F6: Aspect-Based Monitoring**
- **Deskripsi**: Track sentiment untuk 7 specific aspects PLN ICON PLUS
- **Aspects** (placeholder, akan diupdate):
  1. Customer Service
  2. Product Quality
  3. Pricing
  4. Infrastructure
  5. Innovation
  6. Corporate Reputation
  7. Sustainability/CSR
- **Features**:
  - Dedicated page untuk each aspect dengan deep dive analysis
  - Time series chart per aspect (trend over time)
  - Compare aspects side-by-side
  - Alert jika aspect sentiment drops significantly (>20% in 48 hours)
- **Technical Implementation**:
  - Aspect keyword dictionary (manually curated + ML-assisted)
  - Separate sentiment model per aspect (optional) atau rule-based extraction

#### **F7: Report Export**
- **Deskripsi**: Generate dan export comprehensive reports
- **Report Types**:
  - **Bi-Weekly Automated Report**: Scheduled, auto-generated
  - **Custom Report**: User-defined date range, filters
- **Export Formats**:
  - **PDF**: Executive summary, charts, top posts, insights
  - **Excel**: Raw data, pivot tables, charts, multiple sheets
- **Report Contents**:
  - Executive summary (key findings, trends)
  - Sentiment overview (breakdown, trend)
  - Source analysis (most active sources)
  - Aspect deep dive (7 aspects dengan recommendations)
  - Top positive posts (untuk amplification)
  - Top negative posts (untuk crisis management)
  - Appendix (methodology, data sources)
- **Acceptance Criteria**:
  - Report generation time <30 seconds
  - PDF file size <5MB, Excel <10MB
  - Professional design dengan branding PLN ICON PLUS
  - Downloadable immediately after generation

### 6.2 Advanced Features (Phase 2)

- **Real-Time Alerts**: Email/Slack notifications untuk sentiment spikes
- **Competitor Analysis**: Compare PLN ICON PLUS sentiment vs competitors
- **Influencer Identification**: Identify key opinion leaders discussing PLN
- **Trend Prediction**: ML model untuk forecast sentiment trend
- **Sentiment Drivers**: Automatic identification of causes untuk sentiment changes
- **Multi-Language Support**: Expand beyond Indonesian & English

---

## 7. Database Design

### 7.1 PostgreSQL Schema

```sql
-- Table: sources (master data untuk source types)
CREATE TABLE sources (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL, -- e.g., 'twitter', 'youtube'
    display_name VARCHAR(100),
    icon_url VARCHAR(255),
    tier INT DEFAULT 3, -- 1: high credibility, 2: medium, 3: low
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Table: posts (main table untuk scraped data)
CREATE TABLE posts (
    id BIGSERIAL PRIMARY KEY,
    source_id INT REFERENCES sources(id),
    external_id VARCHAR(255), -- ID dari source asli (tweet_id, video_id, etc)
    author_name VARCHAR(255),
    author_handle VARCHAR(255),
    author_verified BOOLEAN DEFAULT FALSE,
    author_followers INT,
    text TEXT NOT NULL,
    url VARCHAR(500),
    published_at TIMESTAMP NOT NULL,
    scraped_at TIMESTAMP DEFAULT NOW(),
    
    -- Engagement metrics
    likes_count INT DEFAULT 0,
    shares_count INT DEFAULT 0,
    comments_count INT DEFAULT 0,
    views_count INT DEFAULT 0,
    
    -- Sentiment analysis results
    sentiment VARCHAR(10), -- 'positive', 'negative', 'neutral'
    sentiment_score FLOAT, -- -1 to 1
    confidence FLOAT, -- 0 to 1
    
    -- Additional metadata
    language VARCHAR(5), -- 'id', 'en'
    geo_location VARCHAR(255), -- if available
    metadata JSONB, -- flexible field untuk extra data
    
    -- Indexes
    UNIQUE(source_id, external_id),
    INDEX idx_published_at (published_at DESC),
    INDEX idx_sentiment (sentiment),
    INDEX idx_source_id (source_id),
    INDEX idx_text_fts (to_tsvector('indonesian', text)) -- Full-text search
);

-- Partition by month untuk scalability
CREATE TABLE posts_2025_01 PARTITION OF posts
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

-- Table: aspects (7 aspects PLN ICON PLUS)
CREATE TABLE aspects (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    keywords TEXT[], -- Array of keywords untuk aspect detection
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Table: aspect_sentiments (sentiment per aspect per post)
CREATE TABLE aspect_sentiments (
    id BIGSERIAL PRIMARY KEY,
    post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
    aspect_id INT REFERENCES aspects(id),
    sentiment VARCHAR(10),
    sentiment_score FLOAT,
    confidence FLOAT,
    UNIQUE(post_id, aspect_id),
    INDEX idx_aspect_sentiment (aspect_id, sentiment)
);

-- Table: entities (extracted entities dari NER)
CREATE TABLE entities (
    id BIGSERIAL PRIMARY KEY,
    post_id BIGINT REFERENCES posts(id) ON DELETE CASCADE,
    entity_type VARCHAR(50), -- 'location', 'product', 'person', 'organization'
    entity_value VARCHAR(255),
    INDEX idx_post_id (post_id),
    INDEX idx_entity_type (entity_type)
);

-- Table: reports (generated reports)
CREATE TABLE reports (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    report_type VARCHAR(50), -- 'bi-weekly', 'custom'
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    generated_at TIMESTAMP DEFAULT NOW(),
    generated_by VARCHAR(100), -- user or 'system'
    pdf_url VARCHAR(500),
    excel_url VARCHAR(500),
    status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'completed', 'failed'
    metadata JSONB
);

-- Table: scraping_logs (audit log untuk scraping activities)
CREATE TABLE scraping_logs (
    id BIGSERIAL PRIMARY KEY,
    source_id INT REFERENCES sources(id),
    started_at TIMESTAMP NOT NULL,
    completed_at TIMESTAMP,
    status VARCHAR(20), -- 'success', 'failed', 'partial'
    posts_scraped INT DEFAULT 0,
    error_message TEXT,
    metadata JSONB
);
```

### 7.2 Elasticsearch Index Mapping

```json
{
  "mappings": {
    "properties": {
      "post_id": { "type": "long" },
      "text": { 
        "type": "text", 
        "analyzer": "indonesian",
        "fields": {
          "keyword": { "type": "keyword" }
        }
      },
      "sentiment": { "type": "keyword" },
      "sentiment_score": { "type": "float" },
      "source": { "type": "keyword" },
      "author_name": { "type": "text" },
      "published_at": { "type": "date" },
      "engagement_total": { "type": "integer" },
      "aspects": { 
        "type": "nested",
        "properties": {
          "name": { "type": "keyword" },
          "sentiment": { "type": "keyword" }
        }
      },
      "entities": { "type": "keyword" },
      "tier": { "type": "integer" },
      "url": { "type": "keyword" }
    }
  }
}
```

### 7.3 Redis Cache Structure

```
# Dashboard cache (TTL: 5 minutes)
cache:dashboard:overview -> JSON { total_posts, sentiment_breakdown, ... }
cache:dashboard:trends:30d -> JSON { daily_data: [...] }

# Search query cache (TTL: 10 minutes)
cache:search:{query_hash} -> JSON { results: [...], total: ... }

# Real-time counters
counter:posts:today -> INT
counter:sentiment:positive:today -> INT
counter:sentiment:negative:today -> INT
counter:sentiment:neutral:today -> INT

# Rate limiting
ratelimit:api:{user_id}:{endpoint} -> INT (expires: 1 hour)
```

---

## 8. API Design

### 8.1 RESTful Endpoints

**Base URL**: `https://api.plniconplus-sentiment.com/v1`

#### **Authentication**
```
POST /auth/login
POST /auth/logout
POST /auth/refresh
```

#### **Posts & Sentiment**
```
GET    /posts                     # List posts dengan pagination & filters
GET    /posts/{id}                # Get single post detail
GET    /posts/search              # Search posts (full-text)
GET    /posts/trending            # Trending posts (by virality)
POST   /posts/{id}/review         # Manual sentiment review/override
```

**Query Parameters untuk `/posts`**:
- `sentiment`: positive|negative|neutral (comma-separated)
- `source`: twitter|youtube|instagram|... (comma-separated)
- `tier`: 1|2|3
- `aspect`: aspect_id (comma-separated)
- `start_date`: YYYY-MM-DD
- `end_date`: YYYY-MM-DD
- `keyword`: search term
- `sort_by`: published_at|sentiment_score|engagement
- `order`: asc|desc
- `page`: int (default: 1)
- `per_page`: int (default: 25, max: 100)

**Response Example**:
```json
{
  "data": [
    {
      "id": 12345,
      "source": "twitter",
      "author": {
        "name": "John Doe",
        "handle": "@johndoe",
        "verified": true,
        "followers": 15000
      },
      "text": "Senang dengan layanan PLN ICON PLUS yang cepat dan responsif
      }
    ]
  }
  ```

  ---

  ## 9. Performance & Scalability Metrics

  ### 9.1 Performance Metrics

  - **Dashboard Response Time**: <2 detik untuk 95% query (P95 latency)
  - **API Latency**: <500ms untuk 90% endpoint (P90 latency)
  - **Sentiment Inference Time**: <500ms per post (batch mode, GPU preferred)
  - **Report Generation Time**: <30 detik untuk bi-weekly report
  - **Data Freshness**: Data baru muncul di dashboard <10 menit setelah scraping
  - **Cache Hit Ratio**: >80% untuk dashboard queries
  - **System Uptime**: 99.5% (monthly average)

  ### 9.2 Scalability Metrics

  - **Horizontal Scalability**: 
    - API servers dan worker dapat di-scale out (auto-scaling group/Kubernetes HPA)
    - Scraper workers dapat ditambah sesuai kebutuhan traffic
  - **Database Throughput**:
    - PostgreSQL: >1000 inserts/sec (bulk mode), >500 read queries/sec
    - Elasticsearch: >2000 docs/sec indexing, >1000 queries/sec (aggregations)
  - **Concurrent Users**: Support minimum 100 concurrent dashboard users tanpa penurunan performa
  - **Data Volume**: 
    - Storage mampu menampung >10 juta posts/tahun
    - Object storage scalable hingga >1TB raw data
  - **Queue Backlog**: Task queue tidak boleh backlog >10 menit pada peak load

  ### 9.3 Monitoring & Alerting

  - **Real-time Monitoring**: Prometheus + Grafana untuk API, DB, worker, dan scraping metrics
  - **Alerting**: Notifikasi otomatis (email/Slack) jika:
    - API error rate >2% dalam 5 menit
    - Dashboard response time >3 detik (P95)
    - Scraping success rate <90% dalam 24 jam
    - Queue backlog >10 menit
  - **Logging**: Centralized logging (ELK Stack) untuk troubleshooting dan audit

---

