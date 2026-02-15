# Design Document: MunimJi.AI

## Overview

MunimJi.AI is a voice-first AI assistant designed for small and medium retailers in India. The system leverages AWS cloud services to provide a scalable, secure, and cost-effective solution that enables retailers to manage sales, inventory, expenses, and business insights through natural voice interactions in Hindi and English.

### Design Principles

1. **Voice-First Architecture**: All interactions optimized for voice input/output
2. **Serverless-First**: Minimize operational overhead and enable automatic scaling
3. **Cost-Optimized**: Keep per-retailer costs under ₹50/month
4. **Low-Latency**: Sub-2-second response times for 95% of requests
5. **Multilingual**: Native support for Hindi and English with code-mixing
6. **Security-First**: End-to-end encryption and compliance with Indian regulations
7. **Mobile-Optimized**: Efficient data usage for 2G/3G networks

### Technology Stack

- **Frontend**: React Native (mobile), AWS Amplify (hosting)
- **Voice Processing**: Amazon Transcribe (STT), Amazon Polly (TTS)
- **AI/NLP**: Amazon Lex (intent detection), Amazon Bedrock (business insights)
- **Compute**: AWS Lambda (serverless functions)
- **API Layer**: Amazon API Gateway (REST/WebSocket)
- **Database**: Amazon DynamoDB (NoSQL), Amazon S3 (file storage)
- **Authentication**: Amazon Cognito (user management)
- **Analytics**: Amazon OpenSearch (search/analytics), Amazon CloudWatch (monitoring)
- **Orchestration**: AWS Step Functions (complex workflows)
- **Notifications**: Amazon SNS (push notifications)
- **Security**: AWS IAM (access control), AWS KMS (encryption)


## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile[React Native Mobile App]
    end
    
    subgraph "Edge Layer"
        CloudFront[Amazon CloudFront CDN]
        Amplify[AWS Amplify Hosting]
    end
    
    subgraph "API Layer"
        APIGateway[Amazon API Gateway]
        WSGateway[WebSocket API Gateway]
    end
    
    subgraph "Authentication Layer"
        Cognito[Amazon Cognito]
    end
    
    subgraph "Voice Processing Layer"
        Transcribe[Amazon Transcribe]
        Polly[Amazon Polly]
    end
    
    subgraph "AI/NLP Layer"
        Lex[Amazon Lex]
        Bedrock[Amazon Bedrock]
        Comprehend[Amazon Comprehend]
    end
    
    subgraph "Application Layer"
        Lambda1[Sales Lambda]
        Lambda2[Inventory Lambda]
        Lambda3[Expense Lambda]
        Lambda4[Reports Lambda]
        Lambda5[Insights Lambda]
        StepFunctions[AWS Step Functions]
    end
    
    subgraph "Data Layer"
        DynamoDB[(DynamoDB)]
        S3[(S3 Storage)]
        OpenSearch[(OpenSearch)]
    end
    
    subgraph "Notification Layer"
        SNS[Amazon SNS]
        SES[Amazon SES]
    end
    
    subgraph "Monitoring Layer"
        CloudWatch[Amazon CloudWatch]
        XRay[AWS X-Ray]
    end
    
    Mobile --> CloudFront
    CloudFront --> Amplify
    Mobile --> APIGateway
    Mobile --> WSGateway
    APIGateway --> Cognito
    WSGateway --> Cognito
    
    APIGateway --> Lambda1
    APIGateway --> Lambda2
    APIGateway --> Lambda3
    APIGateway --> Lambda4
    APIGateway --> Lambda5
    
    Lambda1 --> Transcribe
    Lambda1 --> Lex
    Lex --> Bedrock
    Lambda5 --> Bedrock
    
    Lambda1 --> DynamoDB
    Lambda2 --> DynamoDB
    Lambda3 --> DynamoDB
    Lambda4 --> DynamoDB
    Lambda5 --> OpenSearch
    
    Lambda4 --> Polly
    Lambda5 --> Polly
    
    StepFunctions --> Lambda1
    StepFunctions --> Lambda2
    StepFunctions --> Lambda4
    
    Lambda4 --> SNS
    Lambda5 --> SNS
    
    DynamoDB --> S3
    Lambda1 --> CloudWatch
    Lambda2 --> CloudWatch
    Lambda3 --> CloudWatch
    Lambda4 --> CloudWatch
    Lambda5 --> CloudWatch
```

### Architecture Flow

**Voice Command Processing Flow:**

1. **Voice Input**: User speaks command in mobile app
2. **Audio Streaming**: Audio streamed to Amazon Transcribe via WebSocket
3. **Speech-to-Text**: Transcribe converts speech to text (Hindi/English)
4. **Intent Detection**: Text sent to Amazon Lex for intent classification
5. **Entity Extraction**: Lex extracts entities (product, quantity, price)
6. **Business Logic**: Lambda function processes the intent
7. **Database Operation**: Data persisted to DynamoDB
8. **Response Generation**: Lambda generates response text
9. **Text-to-Speech**: Amazon Polly converts response to speech
10. **Audio Delivery**: Audio streamed back to mobile app

**Daily Report Generation Flow:**

1. **Scheduled Trigger**: EventBridge triggers Step Function at configured time
2. **Data Aggregation**: Lambda queries DynamoDB for daily transactions
3. **Report Compilation**: Lambda generates report with metrics
4. **Insight Generation**: Bedrock analyzes data for insights
5. **Voice Synthesis**: Polly converts report to audio
6. **Notification**: SNS sends push notification to retailer
7. **Storage**: Report stored in S3 for historical access


## Components and Interfaces

### 1. Frontend Layer

#### React Native Mobile Application

**Purpose**: Cross-platform mobile app for iOS and Android

**Key Features**:
- Voice recording and playback
- Real-time audio streaming
- Offline command queuing
- Local caching for low connectivity
- Push notification handling
- Language selection UI

**Technology Choices**:
- **React Native**: Single codebase for iOS/Android, reduces development cost
- **React Native Voice**: Native voice recording capabilities
- **AsyncStorage**: Local data persistence for offline mode
- **React Navigation**: Screen navigation and deep linking

**Interfaces**:
```typescript
interface VoiceCommand {
  audioData: Blob;
  language: 'hi' | 'en';
  timestamp: number;
  sessionId: string;
}

interface VoiceResponse {
  audioUrl: string;
  transcription: string;
  intent: string;
  success: boolean;
}
```

#### AWS Amplify Hosting

**Purpose**: Host static web assets and provide CDN distribution

**Rationale**: 
- Integrated with CloudFront for global edge caching
- Automatic HTTPS and custom domain support
- CI/CD integration for deployments
- Cost-effective for static content delivery

### 2. API Layer

#### Amazon API Gateway (REST)

**Purpose**: RESTful API endpoints for synchronous operations

**Endpoints**:
- `POST /api/v1/sales` - Record sales transaction
- `GET /api/v1/inventory` - Query inventory
- `PUT /api/v1/inventory/{id}` - Update inventory
- `POST /api/v1/expenses` - Record expense
- `GET /api/v1/reports/daily` - Get daily report
- `GET /api/v1/reports/profit-loss` - Get P&L summary
- `GET /api/v1/insights` - Get business insights

**Configuration**:
- Request throttling: 1000 requests/second per user
- Request validation using JSON schemas
- CORS enabled for mobile app origins
- API keys for client authentication
- CloudWatch logging for all requests

**Rationale**: API Gateway provides managed API infrastructure with built-in throttling, caching, and monitoring without server management.

#### Amazon API Gateway (WebSocket)

**Purpose**: Real-time bidirectional communication for voice streaming

**Routes**:
- `$connect` - Establish WebSocket connection
- `$disconnect` - Clean up connection
- `voice-stream` - Stream audio chunks
- `voice-response` - Receive audio responses

**Rationale**: WebSocket API enables low-latency streaming of audio data, essential for real-time voice interactions.

### 3. Authentication Layer

#### Amazon Cognito

**Purpose**: User authentication, authorization, and management

**User Pools Configuration**:
- Phone number as username
- OTP-based authentication (no password)
- Custom attributes: language preference, store name, GSTIN
- MFA optional (SMS-based OTP)
- Session duration: 24 hours
- Password policy: N/A (OTP-only)

**Identity Pools Configuration**:
- Federated identities for AWS service access
- Temporary credentials with limited scope
- Role-based access control

**User Attributes**:
```json
{
  "phone_number": "+919876543210",
  "custom:language": "hi",
  "custom:store_name": "Sharma Kirana Store",
  "custom:gstin": "27AABCU9603R1ZM",
  "custom:store_id": "store_123456"
}
```

**Rationale**: 
- Cognito provides managed authentication without building custom auth
- OTP-based auth is familiar to Indian users
- Scales automatically with user growth
- Integrates seamlessly with API Gateway and Lambda
- Complies with Indian data residency requirements (ap-south-1 region)

### 4. Voice Processing Layer

#### Amazon Transcribe

**Purpose**: Convert speech to text in real-time

**Configuration**:
- Languages: Hindi (hi-IN), English (en-IN)
- Streaming mode for real-time transcription
- Custom vocabulary for retail terms (kirana, dukaan, maal, etc.)
- Profanity filtering disabled (retail context)
- Automatic punctuation enabled

**Custom Vocabulary Examples**:
```
kirana, किराना
dukaan, दुकान
maal, माल
bechna, बेचना
khareedna, खरीदना
```

**Rationale**:
- Native support for Indian English and Hindi accents
- Streaming API reduces latency vs batch processing
- Custom vocabulary improves accuracy for domain-specific terms
- Managed service eliminates ML model maintenance

#### Amazon Polly

**Purpose**: Convert text responses to natural speech

**Configuration**:
- Voices: Aditi (Hindi), Raveena (Indian English)
- Neural TTS for natural prosody
- SSML support for emphasis and pauses
- Output format: MP3 (compressed for mobile)
- Speech rate: 100% (normal speed)

**SSML Example**:
```xml
<speak>
    आज की कुल बिक्री <emphasis level="strong">पांच हजार रुपये</emphasis> है।
    <break time="500ms"/>
    सबसे ज्यादा बिकने वाला सामान चावल है।
</speak>
```

**Rationale**:
- Neural voices sound more natural than standard voices
- Aditi voice specifically trained for Hindi
- SSML allows emphasizing important numbers and metrics
- MP3 compression reduces bandwidth for mobile users

### 5. AI/NLP Layer

#### Amazon Lex

**Purpose**: Natural language understanding and intent classification

**Bot Configuration**:
- Bot name: MunimJiAssistant
- Languages: Hindi, English
- Session timeout: 5 minutes
- Clarification prompts enabled
- Fallback intent configured

**Intents**:
1. **RecordSale**
   - Utterances: "बिक्री दर्ज करो", "sale record karo", "sold 5 kg rice"
   - Slots: product_name, quantity, price, unit
   - Fulfillment: Lambda function

2. **CheckInventory**
   - Utterances: "स्टॉक बताओ", "inventory check", "how much rice left"
   - Slots: product_name
   - Fulfillment: Lambda function

3. **RecordExpense**
   - Utterances: "खर्च दर्ज करो", "expense add", "paid 500 for electricity"
   - Slots: amount, category, description
   - Fulfillment: Lambda function

4. **GetDailyReport**
   - Utterances: "आज की रिपोर्ट", "daily report", "today's sales"
   - Slots: None
   - Fulfillment: Lambda function

5. **GetProfitLoss**
   - Utterances: "लाभ हानि बताओ", "profit loss", "how much profit this month"
   - Slots: time_period (optional)
   - Fulfillment: Lambda function

**Slot Types**:
- ProductName: Custom slot with retailer's product catalog
- Quantity: AMAZON.NUMBER
- Price: AMAZON.NUMBER
- Unit: Custom slot (kg, liter, piece, dozen)
- ExpenseCategory: Custom slot (rent, utilities, supplies, wages, transport, other)
- TimePeriod: AMAZON.DATE

**Context Management**:
- Session attributes store conversation context
- Previous product/quantity remembered for follow-up questions
- Language preference persisted across turns

**Rationale**:
- Lex provides managed NLU without training custom models
- Multi-language support built-in
- Context management handles multi-turn conversations
- Integration with Lambda for business logic
- Automatic scaling with usage

#### Amazon Bedrock

**Purpose**: Generate business insights and recommendations using foundation models

**Model Selection**: Claude 3 Haiku (Anthropic)

**Rationale for Claude 3 Haiku**:
- Fast inference (sub-second latency)
- Cost-effective for high-volume usage
- Strong reasoning for business insights
- Multilingual support (Hindi + English)
- Context window sufficient for retailer data

**Use Cases**:
1. **Inventory Optimization Insights**
   - Analyze sales velocity
   - Identify slow-moving products
   - Recommend reorder quantities

2. **Pricing Recommendations**
   - Analyze margin trends
   - Compare with market data
   - Suggest optimal pricing

3. **Sales Pattern Analysis**
   - Identify seasonal trends
   - Detect anomalies
   - Predict demand

**Prompt Template Example**:
```
You are a business advisor for a small retail store in India. 
Analyze the following sales data and provide 3 actionable insights in Hindi:

Sales Data (Last 30 days):
- Rice: 150 kg sold, ₹45/kg, Profit margin: 12%
- Wheat: 80 kg sold, ₹35/kg, Profit margin: 10%
- Sugar: 200 kg sold, ₹42/kg, Profit margin: 8%

Provide insights in this format:
1. [Insight about best-performing product]
2. [Insight about inventory optimization]
3. [Insight about pricing or margins]

Keep language simple and actionable.
```

**Rationale**:
- Foundation models provide sophisticated analysis without custom ML
- Pay-per-use pricing aligns with cost goals
- Managed service eliminates model hosting complexity
- Regular model updates improve quality over time

#### Amazon Comprehend

**Purpose**: Language detection and sentiment analysis

**Use Cases**:
- Detect language (Hindi vs English) for mixed input
- Analyze sentiment of voice commands for UX improvement
- Extract key phrases from voice logs for analytics

**Rationale**:
- Automatic language detection handles code-mixing
- Sentiment analysis helps identify user frustration
- Managed service with no model training required


### 6. Application Layer

#### AWS Lambda Functions

**Purpose**: Serverless compute for business logic execution

**Function Architecture**:
- Runtime: Node.js 20.x (for TypeScript)
- Memory: 512 MB (standard), 1024 MB (AI functions)
- Timeout: 30 seconds (API), 5 minutes (batch)
- Concurrency: Reserved 100, Provisioned 10 (for low latency)
- VPC: No VPC (DynamoDB/S3 via VPC endpoints if needed)

**Core Lambda Functions**:

1. **SalesProcessorFunction**
   - Trigger: API Gateway POST /api/v1/sales
   - Purpose: Process sales transactions
   - Operations:
     - Validate input data
     - Calculate GST
     - Create sales record in DynamoDB
     - Update inventory quantities
     - Return confirmation
   - Memory: 512 MB
   - Avg Duration: 200ms

2. **InventoryManagerFunction**
   - Trigger: API Gateway GET/PUT /api/v1/inventory
   - Purpose: Manage inventory operations
   - Operations:
     - Query inventory levels
     - Update stock quantities
     - Check low stock thresholds
     - Trigger stock alerts
   - Memory: 512 MB
   - Avg Duration: 150ms

3. **ExpenseTrackerFunction**
   - Trigger: API Gateway POST /api/v1/expenses
   - Purpose: Record and categorize expenses
   - Operations:
     - Validate expense data
     - Extract GST from expense
     - Categorize expense
     - Store in DynamoDB
   - Memory: 512 MB
   - Avg Duration: 180ms

4. **ReportGeneratorFunction**
   - Trigger: EventBridge schedule, API Gateway
   - Purpose: Generate daily and P&L reports
   - Operations:
     - Query sales/expense data
     - Calculate aggregates
     - Generate report JSON
     - Invoke Polly for voice version
     - Store in S3
     - Send SNS notification
   - Memory: 1024 MB
   - Avg Duration: 2 seconds

5. **InsightsEngineFunction**
   - Trigger: EventBridge schedule, API Gateway
   - Purpose: Generate AI-powered business insights
   - Operations:
     - Fetch retailer data from DynamoDB
     - Query OpenSearch for trends
     - Invoke Bedrock for analysis
     - Format insights
     - Store in DynamoDB
     - Send notifications
   - Memory: 1024 MB
   - Avg Duration: 3 seconds

6. **VoiceOrchestratorFunction**
   - Trigger: WebSocket API Gateway
   - Purpose: Orchestrate voice command flow
   - Operations:
     - Receive audio stream
     - Invoke Transcribe
     - Send text to Lex
     - Route to appropriate Lambda
     - Invoke Polly for response
     - Stream audio back
   - Memory: 512 MB
   - Avg Duration: 1.5 seconds

7. **AuthorizerFunction**
   - Trigger: API Gateway authorizer
   - Purpose: Custom authorization logic
   - Operations:
     - Validate Cognito tokens
     - Check user permissions
     - Return IAM policy
   - Memory: 256 MB
   - Avg Duration: 50ms

**Lambda Layer Strategy**:
- Shared utilities layer (logging, error handling)
- AWS SDK layer (reduce package size)
- Business logic layer (GST calculations, validations)

**Rationale**:
- Serverless eliminates server management
- Auto-scaling handles variable load
- Pay-per-use aligns with cost goals
- Fast cold start with provisioned concurrency
- Easy deployment and rollback

#### AWS Step Functions

**Purpose**: Orchestrate complex multi-step workflows

**State Machines**:

1. **DailyReportWorkflow**
   ```json
   {
     "StartAt": "FetchDailyData",
     "States": {
       "FetchDailyData": {
         "Type": "Task",
         "Resource": "arn:aws:lambda:...:function:ReportGenerator",
         "Next": "GenerateInsights"
       },
       "GenerateInsights": {
         "Type": "Task",
         "Resource": "arn:aws:lambda:...:function:InsightsEngine",
         "Next": "CreateVoiceReport"
       },
       "CreateVoiceReport": {
         "Type": "Task",
         "Resource": "arn:aws:lambda:...:function:VoiceSynthesizer",
         "Next": "SendNotification"
       },
       "SendNotification": {
         "Type": "Task",
         "Resource": "arn:aws:states:::sns:publish",
         "End": true
       }
     }
   }
   ```

2. **LowStockAlertWorkflow**
   - Check inventory levels
   - Identify low stock items
   - Generate alert message
   - Send voice notification
   - Log alert in DynamoDB

**Rationale**:
- Visual workflow management
- Built-in error handling and retry logic
- Audit trail for complex operations
- Parallel execution support
- Integration with AWS services

### 7. Data Layer

#### Amazon DynamoDB

**Purpose**: Primary NoSQL database for transactional data

**Table Design**:

**1. Retailers Table**
```
Table Name: munimji-retailers
Partition Key: retailer_id (String)
Attributes:
  - phone_number (String)
  - store_name (String)
  - gstin (String)
  - language_preference (String)
  - business_hours (Map)
  - created_at (Number)
  - updated_at (Number)

GSI: phone_number-index (for login lookup)
```

**2. Products Table**
```
Table Name: munimji-products
Partition Key: retailer_id (String)
Sort Key: product_id (String)
Attributes:
  - product_name (String)
  - category (String)
  - unit (String)
  - current_stock (Number)
  - low_stock_threshold (Number)
  - cost_price (Number)
  - selling_price (Number)
  - gst_rate (Number)
  - created_at (Number)
  - updated_at (Number)

LSI: product_name-index (for name-based queries)
```

**3. Sales Table**
```
Table Name: munimji-sales
Partition Key: retailer_id (String)
Sort Key: transaction_id (String)
Attributes:
  - timestamp (Number)
  - items (List of Maps)
    - product_id (String)
    - product_name (String)
    - quantity (Number)
    - unit_price (Number)
    - gst_amount (Number)
  - total_amount (Number)
  - total_gst (Number)
  - payment_method (String)
  - created_at (Number)

GSI: timestamp-index (for date-range queries)
```

**4. Expenses Table**
```
Table Name: munimji-expenses
Partition Key: retailer_id (String)
Sort Key: expense_id (String)
Attributes:
  - timestamp (Number)
  - amount (Number)
  - category (String)
  - description (String)
  - gst_amount (Number)
  - payment_method (String)
  - created_at (Number)

GSI: timestamp-index (for date-range queries)
```

**5. Suppliers Table**
```
Table Name: munimji-suppliers
Partition Key: retailer_id (String)
Sort Key: supplier_id (String)
Attributes:
  - supplier_name (String)
  - phone_number (String)
  - outstanding_amount (Number)
  - payment_due_date (Number)
  - payment_status (String)
  - created_at (Number)
  - updated_at (Number)

GSI: payment_due_date-index (for reminder queries)
```

**6. VoiceLogs Table**
```
Table Name: munimji-voice-logs
Partition Key: retailer_id (String)
Sort Key: log_id (String)
Attributes:
  - timestamp (Number)
  - audio_url (String)
  - transcription (String)
  - intent (String)
  - entities (Map)
  - success (Boolean)
  - error_message (String)
  - ttl (Number) - 90 days retention

GSI: timestamp-index
```

**Capacity Planning**:
- On-Demand billing mode (unpredictable traffic)
- Auto-scaling for provisioned mode (if traffic becomes predictable)
- Point-in-time recovery enabled
- Encryption at rest with AWS KMS

**Rationale**:
- Single-digit millisecond latency
- Automatic scaling with on-demand mode
- No server management
- Built-in replication for high availability
- Cost-effective for key-value access patterns
- TTL for automatic data expiration (voice logs)

#### Amazon S3

**Purpose**: Object storage for audio files, reports, and backups

**Bucket Structure**:
```
munimji-production/
├── audio/
│   ├── recordings/{retailer_id}/{date}/{recording_id}.mp3
│   └── responses/{retailer_id}/{date}/{response_id}.mp3
├── reports/
│   ├── daily/{retailer_id}/{date}/report.json
│   └── monthly/{retailer_id}/{year}/{month}/report.json
├── backups/
│   └── dynamodb/{table_name}/{date}/
└── exports/
    └── {retailer_id}/{export_id}.csv
```

**Lifecycle Policies**:
- Audio recordings: Delete after 90 days
- Daily reports: Transition to Glacier after 1 year
- Backups: Transition to Glacier after 30 days, delete after 1 year

**Security**:
- Bucket encryption with AWS KMS
- Block public access enabled
- Versioning enabled for reports
- Access logging to separate bucket

**Rationale**:
- Unlimited scalability
- Cost-effective for large files
- Lifecycle policies reduce storage costs
- Integrated with Lambda for processing
- Durability: 99.999999999%

#### Amazon OpenSearch

**Purpose**: Search and analytics for business intelligence

**Cluster Configuration**:
- Instance type: t3.small.search (2 nodes for HA)
- Storage: 100 GB EBS per node
- Dedicated master: No (cost optimization)
- Automated snapshots: Daily

**Indices**:

1. **sales-analytics**
   ```json
   {
     "mappings": {
       "properties": {
         "retailer_id": {"type": "keyword"},
         "timestamp": {"type": "date"},
         "product_name": {"type": "text"},
         "product_category": {"type": "keyword"},
         "quantity": {"type": "integer"},
         "amount": {"type": "float"},
         "gst_amount": {"type": "float"}
       }
     }
   }
   ```

2. **inventory-analytics**
   ```json
   {
     "mappings": {
       "properties": {
         "retailer_id": {"type": "keyword"},
         "product_name": {"type": "text"},
         "current_stock": {"type": "integer"},
         "stock_velocity": {"type": "float"},
         "last_updated": {"type": "date"}
       }
     }
   }
   ```

**Use Cases**:
- Aggregate sales by product/category/time
- Calculate sales velocity and trends
- Identify top-performing products
- Market trend analysis (aggregated data)
- Full-text search on products

**Rationale**:
- Fast aggregations for analytics
- Full-text search capabilities
- Kibana for internal dashboards
- Scales horizontally with data growth
- Real-time indexing from DynamoDB Streams


### 8. Notification Layer

#### Amazon SNS

**Purpose**: Push notifications and SMS delivery

**Topics**:
1. **daily-reports-topic**: Daily report notifications
2. **low-stock-alerts-topic**: Inventory alerts
3. **payment-reminders-topic**: Supplier payment reminders
4. **insights-topic**: Business insights notifications

**Subscription Types**:
- Mobile push (via Firebase Cloud Messaging)
- SMS (for critical alerts)
- Email (for reports)

**Message Format**:
```json
{
  "default": "You have a new notification from MunimJi",
  "GCM": {
    "notification": {
      "title": "Daily Report Ready",
      "body": "Today's sales: ₹5,000. Tap to listen.",
      "sound": "default"
    },
    "data": {
      "type": "daily_report",
      "report_id": "report_123",
      "audio_url": "https://..."
    }
  }
}
```

**Rationale**:
- Managed pub/sub messaging
- Multiple delivery protocols
- Message filtering for targeted delivery
- Delivery retry logic built-in
- Cost-effective (₹0.50 per 1M requests)

### 9. Monitoring and Observability Layer

#### Amazon CloudWatch

**Purpose**: Centralized logging, metrics, and monitoring

**Log Groups**:
- `/aws/lambda/sales-processor`
- `/aws/lambda/inventory-manager`
- `/aws/lambda/expense-tracker`
- `/aws/lambda/report-generator`
- `/aws/lambda/insights-engine`
- `/aws/apigateway/munimji-api`
- `/aws/lex/munimji-assistant`

**Custom Metrics**:
- Voice command success rate
- Average response latency
- Daily active users
- Sales transactions per hour
- Inventory accuracy rate
- Cost per retailer

**Alarms**:
- Lambda error rate > 5%
- API Gateway 5xx errors > 1%
- DynamoDB throttling events
- Average latency > 2 seconds
- Daily cost > budget threshold

**Dashboards**:
- Real-time operations dashboard
- Business metrics dashboard
- Cost optimization dashboard

**Rationale**:
- Unified monitoring across all services
- Custom metrics for business KPIs
- Automated alerting
- Log retention policies
- Integration with AWS services

#### AWS X-Ray

**Purpose**: Distributed tracing for performance analysis

**Instrumentation**:
- All Lambda functions
- API Gateway requests
- DynamoDB operations
- External service calls (Transcribe, Polly, Lex)

**Use Cases**:
- Identify latency bottlenecks
- Trace request flow across services
- Debug errors in production
- Optimize cold start times

**Rationale**:
- Visual service map
- End-to-end request tracing
- Performance insights
- Root cause analysis

### 10. Security Layer

#### AWS IAM

**Purpose**: Identity and access management

**Roles**:

1. **LambdaExecutionRole**
   - Permissions: DynamoDB read/write, S3 read/write, CloudWatch logs, Transcribe, Polly, Lex, Bedrock
   - Trust policy: Lambda service

2. **APIGatewayRole**
   - Permissions: Invoke Lambda, CloudWatch logs
   - Trust policy: API Gateway service

3. **CognitoAuthenticatedRole**
   - Permissions: API Gateway invoke, S3 read (own data)
   - Trust policy: Cognito Identity Pool

4. **StepFunctionsRole**
   - Permissions: Invoke Lambda, SNS publish, CloudWatch logs
   - Trust policy: Step Functions service

**Policies**:
- Least privilege principle
- Resource-level permissions
- Condition keys for additional security

**Example Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:*:table/munimji-*",
      "Condition": {
        "ForAllValues:StringEquals": {
          "dynamodb:LeadingKeys": ["${cognito-identity.amazonaws.com:sub}"]
        }
      }
    }
  ]
}
```

**Rationale**:
- Fine-grained access control
- Separation of concerns
- Audit trail via CloudTrail
- Temporary credentials for users

#### AWS KMS

**Purpose**: Encryption key management

**Keys**:
1. **munimji-data-key**: Encrypt DynamoDB tables
2. **munimji-s3-key**: Encrypt S3 buckets
3. **munimji-logs-key**: Encrypt CloudWatch logs

**Key Policy**:
- Automatic key rotation enabled
- Key usage auditing via CloudTrail
- Cross-account access disabled

**Rationale**:
- Centralized key management
- Automatic rotation
- Compliance with data protection regulations
- Audit trail for key usage

#### AWS WAF

**Purpose**: Web application firewall for API Gateway

**Rules**:
- Rate limiting: 1000 requests per 5 minutes per IP
- Geo-blocking: Allow only India traffic
- SQL injection protection
- XSS protection
- Known bad inputs blocking

**Rationale**:
- Protect against DDoS attacks
- Prevent abuse and fraud
- Reduce costs from malicious traffic
- Compliance with security best practices


## Data Models

### Core Entities

#### Retailer
```typescript
interface Retailer {
  retailer_id: string;           // UUID
  phone_number: string;          // +919876543210
  store_name: string;            // "Sharma Kirana Store"
  gstin?: string;                // "27AABCU9603R1ZM"
  language_preference: 'hi' | 'en';
  business_hours: {
    open: string;                // "09:00"
    close: string;               // "22:00"
    days: string[];              // ["Mon", "Tue", ...]
  };
  address?: {
    street: string;
    city: string;
    state: string;
    pincode: string;
  };
  created_at: number;            // Unix timestamp
  updated_at: number;
}
```

#### Product
```typescript
interface Product {
  retailer_id: string;           // Partition key
  product_id: string;            // Sort key (UUID)
  product_name: string;          // "Basmati Rice"
  category: string;              // "Grains"
  unit: 'kg' | 'liter' | 'piece' | 'dozen';
  current_stock: number;         // 150
  low_stock_threshold: number;   // 20
  cost_price: number;            // 40.00
  selling_price: number;         // 45.00
  gst_rate: number;              // 5 (percentage)
  hsn_code?: string;             // "1006" (for GST)
  created_at: number;
  updated_at: number;
}
```

#### SalesTransaction
```typescript
interface SalesTransaction {
  retailer_id: string;           // Partition key
  transaction_id: string;        // Sort key (UUID)
  timestamp: number;             // Unix timestamp
  items: SalesItem[];
  total_amount: number;          // 225.00
  total_gst: number;             // 11.25
  payment_method: 'cash' | 'upi' | 'card' | 'credit';
  customer_name?: string;
  customer_phone?: string;
  notes?: string;
  created_at: number;
}

interface SalesItem {
  product_id: string;
  product_name: string;
  quantity: number;
  unit: string;
  unit_price: number;
  gst_rate: number;
  gst_amount: number;
  total: number;
}
```

#### Expense
```typescript
interface Expense {
  retailer_id: string;           // Partition key
  expense_id: string;            // Sort key (UUID)
  timestamp: number;
  amount: number;                // 5000.00
  category: 'rent' | 'utilities' | 'supplies' | 'wages' | 'transport' | 'other';
  description: string;           // "Monthly electricity bill"
  gst_amount?: number;           // 900.00
  payment_method: 'cash' | 'upi' | 'card' | 'cheque';
  vendor_name?: string;
  invoice_number?: string;
  created_at: number;
}
```

#### Supplier
```typescript
interface Supplier {
  retailer_id: string;           // Partition key
  supplier_id: string;           // Sort key (UUID)
  supplier_name: string;         // "Agarwal Wholesale"
  phone_number: string;
  email?: string;
  address?: string;
  outstanding_amount: number;    // 15000.00
  payment_due_date: number;      // Unix timestamp
  payment_status: 'pending' | 'paid' | 'overdue';
  payment_terms: string;         // "30 days"
  created_at: number;
  updated_at: number;
}
```

#### VoiceLog
```typescript
interface VoiceLog {
  retailer_id: string;           // Partition key
  log_id: string;                // Sort key (UUID)
  timestamp: number;
  audio_url: string;             // S3 URL
  transcription: string;         // "पांच किलो चावल बेचा"
  language: 'hi' | 'en';
  intent: string;                // "RecordSale"
  entities: Record<string, any>; // {product: "rice", quantity: 5}
  success: boolean;
  error_message?: string;
  latency_ms: number;
  ttl: number;                   // Auto-delete after 90 days
}
```

#### DailyReport
```typescript
interface DailyReport {
  retailer_id: string;           // Partition key
  report_id: string;             // Sort key (date-based)
  date: string;                  // "2024-01-15"
  metrics: {
    total_sales: number;         // 25000.00
    total_transactions: number;  // 45
    total_expenses: number;      // 5000.00
    net_profit: number;          // 20000.00
    total_gst_collected: number; // 1250.00
    top_selling_products: Array<{
      product_name: string;
      quantity: number;
      revenue: number;
    }>;
    low_stock_items: string[];
  };
  audio_url?: string;            // S3 URL for voice report
  created_at: number;
}
```

#### BusinessInsight
```typescript
interface BusinessInsight {
  retailer_id: string;           // Partition key
  insight_id: string;            // Sort key (UUID)
  timestamp: number;
  type: 'inventory' | 'pricing' | 'sales' | 'trend';
  priority: 'high' | 'medium' | 'low';
  title: string;                 // "Rice sales declining"
  description: string;           // Detailed insight
  recommendation: string;        // Actionable advice
  impact_score: number;          // 0-100
  read: boolean;
  created_at: number;
}
```

### Data Relationships

```mermaid
erDiagram
    RETAILER ||--o{ PRODUCT : owns
    RETAILER ||--o{ SALES_TRANSACTION : records
    RETAILER ||--o{ EXPENSE : tracks
    RETAILER ||--o{ SUPPLIER : manages
    RETAILER ||--o{ VOICE_LOG : generates
    RETAILER ||--o{ DAILY_REPORT : receives
    RETAILER ||--o{ BUSINESS_INSIGHT : gets
    
    SALES_TRANSACTION ||--|{ SALES_ITEM : contains
    SALES_ITEM }o--|| PRODUCT : references
    
    RETAILER {
        string retailer_id PK
        string phone_number
        string store_name
        string gstin
        string language_preference
    }
    
    PRODUCT {
        string retailer_id PK
        string product_id SK
        string product_name
        number current_stock
        number selling_price
    }
    
    SALES_TRANSACTION {
        string retailer_id PK
        string transaction_id SK
        number timestamp
        number total_amount
    }
    
    EXPENSE {
        string retailer_id PK
        string expense_id SK
        number amount
        string category
    }
```

### GST Calculation Logic

```typescript
interface GSTCalculation {
  base_amount: number;
  gst_rate: number;
  gst_amount: number;
  total_amount: number;
}

function calculateGST(baseAmount: number, gstRate: number): GSTCalculation {
  const gstAmount = (baseAmount * gstRate) / 100;
  const totalAmount = baseAmount + gstAmount;
  
  return {
    base_amount: baseAmount,
    gst_rate: gstRate,
    gst_amount: parseFloat(gstAmount.toFixed(2)),
    total_amount: parseFloat(totalAmount.toFixed(2))
  };
}

// GST Rates by Category (India)
const GST_RATES = {
  'essential_food': 0,      // Rice, wheat, fresh vegetables
  'processed_food': 5,      // Packaged food, sugar
  'household': 12,          // Soap, toothpaste
  'electronics': 18,        // Mobile accessories
  'luxury': 28              // Tobacco, aerated drinks
};
```



## API Specifications

### REST API Endpoints

#### Sales API

**POST /api/v1/sales**
```typescript
Request:
{
  "items": [
    {
      "product_id": "prod_123",
      "quantity": 5,
      "unit_price": 45.00
    }
  ],
  "payment_method": "cash",
  "customer_name": "Rajesh Kumar",
  "notes": "Regular customer"
}

Response:
{
  "transaction_id": "txn_456",
  "total_amount": 236.25,
  "total_gst": 11.25,
  "timestamp": 1705334400,
  "success": true
}
```

**GET /api/v1/sales?start_date={timestamp}&end_date={timestamp}**
```typescript
Response:
{
  "transactions": [
    {
      "transaction_id": "txn_456",
      "timestamp": 1705334400,
      "total_amount": 236.25,
      "items": [...]
    }
  ],
  "total_count": 45,
  "total_revenue": 25000.00
}
```

#### Inventory API

**GET /api/v1/inventory**
```typescript
Response:
{
  "products": [
    {
      "product_id": "prod_123",
      "product_name": "Basmati Rice",
      "current_stock": 150,
      "low_stock_threshold": 20,
      "selling_price": 45.00
    }
  ]
}
```

**PUT /api/v1/inventory/{product_id}**
```typescript
Request:
{
  "quantity_change": 50,
  "operation": "add" | "set"
}

Response:
{
  "product_id": "prod_123",
  "new_stock": 200,
  "success": true
}
```

**GET /api/v1/inventory/low-stock**
```typescript
Response:
{
  "low_stock_items": [
    {
      "product_id": "prod_789",
      "product_name": "Sugar",
      "current_stock": 5,
      "threshold": 20
    }
  ]
}
```

#### Expense API

**POST /api/v1/expenses**
```typescript
Request:
{
  "amount": 5000.00,
  "category": "utilities",
  "description": "Monthly electricity bill",
  "gst_amount": 900.00,
  "payment_method": "upi"
}

Response:
{
  "expense_id": "exp_789",
  "timestamp": 1705334400,
  "success": true
}
```

**GET /api/v1/expenses/summary?start_date={timestamp}&end_date={timestamp}**
```typescript
Response:
{
  "total_expenses": 15000.00,
  "by_category": {
    "rent": 8000.00,
    "utilities": 5000.00,
    "supplies": 2000.00
  },
  "total_gst": 2700.00
}
```

#### Reports API

**GET /api/v1/reports/daily?date={date}**
```typescript
Response:
{
  "report_id": "rpt_123",
  "date": "2024-01-15",
  "metrics": {
    "total_sales": 25000.00,
    "total_transactions": 45,
    "total_expenses": 5000.00,
    "net_profit": 20000.00,
    "top_selling_products": [...]
  },
  "audio_url": "https://s3.../report.mp3"
}
```

**GET /api/v1/reports/profit-loss?start_date={timestamp}&end_date={timestamp}**
```typescript
Response:
{
  "period": {
    "start": "2024-01-01",
    "end": "2024-01-31"
  },
  "revenue": 750000.00,
  "expenses": 150000.00,
  "net_profit": 600000.00,
  "gst_collected": 37500.00,
  "gst_paid": 7500.00,
  "net_gst_liability": 30000.00
}
```

#### Insights API

**GET /api/v1/insights**
```typescript
Response:
{
  "insights": [
    {
      "insight_id": "ins_456",
      "type": "inventory",
      "priority": "high",
      "title": "Rice sales declining",
      "description": "Rice sales down 20% this week",
      "recommendation": "Consider promotional pricing",
      "impact_score": 85,
      "timestamp": 1705334400
    }
  ]
}
```

**GET /api/v1/insights/market-trends**
```typescript
Response:
{
  "trends": [
    {
      "category": "Grains",
      "trend": "increasing",
      "market_average_growth": 15.5,
      "your_growth": 12.0,
      "recommendation": "Stock up on grains"
    }
  ]
}
```

### WebSocket API

**Connection**: `wss://api.munimji.ai/voice`

**Messages**:

**Client → Server: voice-stream**
```json
{
  "action": "voice-stream",
  "audio_chunk": "base64_encoded_audio",
  "language": "hi",
  "session_id": "sess_123"
}
```

**Server → Client: transcription**
```json
{
  "type": "transcription",
  "text": "पांच किलो चावल बेचा",
  "is_final": true
}
```

**Server → Client: intent-detected**
```json
{
  "type": "intent",
  "intent": "RecordSale",
  "entities": {
    "product": "rice",
    "quantity": 5,
    "unit": "kg"
  }
}
```

**Server → Client: voice-response**
```json
{
  "type": "voice-response",
  "audio_url": "https://s3.../response.mp3",
  "text": "बिक्री दर्ज हो गई। कुल राशि 225 रुपये।"
}
```



## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Sales Transaction Properties

Property 1: Intent Classification Accuracy
*For any* sales-related voice utterance in Hindi or English, the Intent_Classifier should correctly identify it as a sales logging intent with high confidence.
**Validates: Requirements 1.2**

Property 2: Entity Extraction Completeness
*For any* valid sales command, the system should extract all required entities (product name, quantity, price) without missing any mandatory fields.
**Validates: Requirements 1.3**

Property 3: Sales Record Completeness
*For any* extracted sales data, the created Sales_Transaction record should contain all required fields: timestamp, items, quantities, prices, and GST calculation.
**Validates: Requirements 1.4**

Property 4: Inventory Deduction Invariant
*For any* Sales_Transaction created, the corresponding Inventory_Item quantity should decrease by exactly the sold quantity, maintaining the invariant: new_stock = old_stock - sold_quantity.
**Validates: Requirements 1.5**

Property 5: Response Language Consistency
*For any* successfully recorded transaction, the voice confirmation should be in the same language as the input command (Hindi input → Hindi response, English input → English response).
**Validates: Requirements 1.6**

Property 6: Clarification on Ambiguity
*For any* ambiguous or incomplete sales command, the system should generate a clarifying question in the user's preferred language rather than failing or making assumptions.
**Validates: Requirements 1.7**

Property 7: Multi-Item Transaction Completeness
*For any* voice command containing multiple items, all items should be parsed and included in a single Sales_Transaction record.
**Validates: Requirements 1.8**

### Inventory Management Properties

Property 8: Stock Query Accuracy
*For any* product in the inventory, querying its stock level should return the current quantity stored in the Inventory_Item record.
**Validates: Requirements 2.1**

Property 9: Inventory Response Language
*For any* stock query, the voice response should be delivered in the Retailer's preferred language setting.
**Validates: Requirements 2.2**

Property 10: Stock Addition Invariant
*For any* inventory addition operation, the new stock quantity should equal the old quantity plus the added amount: new_stock = old_stock + added_quantity.
**Validates: Requirements 2.3**

Property 11: Inventory Update Metadata
*For any* inventory update operation, the Inventory_Item record should have both timestamp and source fields populated with valid values.
**Validates: Requirements 2.4**

Property 12: Low Stock Filter Accuracy
*For any* inventory state, querying for low-stock items should return exactly those Inventory_Items where current_stock < low_stock_threshold.
**Validates: Requirements 2.5**

Property 13: Unknown Product Handling
*For any* product name mentioned that doesn't exist in the inventory catalog, the system should prompt the Retailer to add it rather than failing or creating it automatically.
**Validates: Requirements 2.7**

### Expense Tracking Properties

Property 14: Expense Intent Classification
*For any* expense-related voice utterance, the Intent_Classifier should correctly identify it as an expense logging intent.
**Validates: Requirements 3.1**

Property 15: Expense Entity Extraction
*For any* valid expense command, the system should extract amount, category, and description entities.
**Validates: Requirements 3.2**

Property 16: Expense Record Completeness
*For any* expense data, the created Expense_Record should contain timestamp, amount, category, and GST details fields.
**Validates: Requirements 3.3**

Property 17: Expense Category Validation
*For any* created Expense_Record, the category field should be one of the predefined values: rent, utilities, supplies, wages, transport, or other.
**Validates: Requirements 3.4**

Property 18: Expense Aggregation Accuracy
*For any* time period and set of Expense_Records, the expense summary should correctly group expenses by category and sum the amounts for each category.
**Validates: Requirements 3.5**

Property 19: Expense Summary Language
*For any* generated expense summary, the voice response should be in the Retailer's preferred language.
**Validates: Requirements 3.6**

Property 20: Category Clarification
*For any* expense with an unclear or missing category, the system should prompt the Retailer to specify the category before recording.
**Validates: Requirements 3.7**

### Supplier Payment Properties

Property 21: Credit Purchase Recording
*For any* purchase recorded on credit, a Supplier_Entity record should be created with a valid payment_due_date field.
**Validates: Requirements 4.1**

Property 22: Payment Status Update
*For any* supplier payment marked as completed, the Supplier_Entity status field should change from 'pending' or 'overdue' to 'paid'.
**Validates: Requirements 4.4**

Property 23: Pending Payments Filter
*For any* query for pending payments, the system should return exactly those Supplier_Entity records where payment_status is 'pending' or 'overdue'.
**Validates: Requirements 4.5**

Property 24: Supplier Payment Information Completeness
*For any* supplier payment information response, the voice output should include supplier name, amount, and due date.
**Validates: Requirements 4.6**

### Profit and Loss Properties

Property 25: Revenue Calculation Accuracy
*For any* specified time period, total revenue should equal the sum of total_amount from all Sales_Transaction records within that period.
**Validates: Requirements 5.1**

Property 26: Expense Calculation Accuracy
*For any* specified time period, total expenses should equal the sum of amount from all Expense_Records within that period.
**Validates: Requirements 5.2**

Property 27: Net Profit Invariant
*For any* P&L calculation, net profit should always equal revenue minus expenses: net_profit = revenue - expenses.
**Validates: Requirements 5.3**

Property 28: GST Details Inclusion
*For any* P&L report, the response should include GST_Calculation details as a separate field showing collected and paid GST.
**Validates: Requirements 5.4**

Property 29: P&L Language Consistency
*For any* P&L summary, the voice response should be in the Retailer's preferred language.
**Validates: Requirements 5.5**

Property 30: Period Comparison Accuracy
*For any* P&L comparison request, the system should compare the current period with the equivalent previous period (e.g., January 2024 vs January 2023, Week 5 vs Week 4).
**Validates: Requirements 5.6**

### Stock Alert Properties

Property 31: Low Stock Alert Generation
*For any* Inventory_Item where current_stock < low_stock_threshold, a Stock_Alert should be generated.
**Validates: Requirements 6.1**

Property 32: Alert Notification Delivery
*For any* generated Stock_Alert, a voice notification should be sent to the Retailer.
**Validates: Requirements 6.2**

Property 33: Custom Threshold Precedence
*For any* Inventory_Item with a custom threshold set, stock alerts should use the custom threshold value instead of the default calculation.
**Validates: Requirements 6.4**

Property 34: Default Threshold Calculation
*For any* Inventory_Item without a custom threshold, the default threshold should be max(10 units, 10% of average monthly sales).
**Validates: Requirements 6.5**

Property 35: Alert Clearance on Restock
*For any* Inventory_Item with an active Stock_Alert, restocking above the threshold should clear the alert (alert becomes inactive).
**Validates: Requirements 6.6**

### Daily Report Properties

Property 36: Daily Report Completeness
*For any* generated Daily_Report, it should include total sales count, total revenue, top-selling items, and number of transactions.
**Validates: Requirements 7.2**

Property 37: Report Dual Delivery
*For any* generated Daily_Report, it should be both sent as a voice notification and stored in the database for later access.
**Validates: Requirements 7.3**

Property 38: On-Demand Report Accuracy
*For any* time during a business day, requesting the daily report should include all transactions from the start of the day up to the current moment.
**Validates: Requirements 7.4**

Property 39: Voice Report Duration
*For any* Daily_Report converted to voice, the audio duration should be under 60 seconds while covering all key metrics.
**Validates: Requirements 7.5**

Property 40: Report Persistence
*For any* generated Daily_Report, it should be persisted to S3 storage for historical access.
**Validates: Requirements 7.6**

### Business Insights Properties

Property 41: Product Movement Classification
*For any* set of sales data, products should be correctly classified as fast-moving or slow-moving based on sales velocity analysis.
**Validates: Requirements 8.1**

Property 42: Insight Generation on Pattern Detection
*For any* identified sales pattern (fast/slow movement, declining sales, pricing opportunity), a corresponding Business_Insight should be generated.
**Validates: Requirements 8.2, 8.3, 8.4**

Property 43: Personalized Insights
*For any* business advice request, the generated insights should be based on the specific Retailer's Store_Profile data, not generic advice.
**Validates: Requirements 8.5**

Property 44: Insight Prioritization
*For any* set of multiple Business_Insights, they should be ordered by impact_score in descending order (highest impact first).
**Validates: Requirements 8.7**

### Market Trend Properties

Property 45: Trend Identification
*For any* aggregated anonymized dataset across retailers, trending product categories should be identified based on sales growth patterns.
**Validates: Requirements 9.1**

Property 46: Performance Comparison
*For any* identified market trend, the system should compare the Retailer's performance against the market average for that category.
**Validates: Requirements 9.2**

Property 47: Seasonal Insight Generation
*For any* detected seasonal pattern, a predictive Business_Insight about upcoming demand changes should be generated.
**Validates: Requirements 9.3**

Property 48: Category-Relevant Trends
*For any* market trend request, the returned insights should be filtered to only include categories present in the Retailer's product catalog.
**Validates: Requirements 9.4**

Property 49: Privacy Protection in Trends
*For any* market trend insight, individual retailer data should not be identifiable; only aggregated statistics should be used.
**Validates: Requirements 9.5**

### Multilingual Properties

Property 50: Language Processing Consistency
*For any* set language preference, all voice input processing should use that language's NLP models and vocabulary.
**Validates: Requirements 10.2**

Property 51: Context Preservation Across Languages
*For any* conversation where language is switched mid-conversation, the Context_Manager should maintain entity references and conversation state.
**Validates: Requirements 10.3, 10.5**

Property 52: Response Language Matching
*For any* query, the voice response language should match the Retailer's language preference setting.
**Validates: Requirements 10.4**

Property 53: UI Language Consistency
*For any* text displayed in the application UI, it should be in the Retailer's selected language.
**Validates: Requirements 10.6**

### Authentication and Authorization Properties

Property 54: Credential Encryption
*For any* new retailer registration, the stored credentials should be encrypted (not stored in plaintext).
**Validates: Requirements 11.1**

Property 55: Authentication Success/Failure
*For any* login attempt with valid credentials, an authenticated session should be established. For invalid credentials, login should fail with an error.
**Validates: Requirements 11.2**

Property 56: Data Access Authorization
*For any* authenticated session, API requests should only return data belonging to the authenticated Retailer (retailer_id isolation).
**Validates: Requirements 11.3**

Property 57: MFA Enforcement
*For any* Retailer with MFA enabled, login attempts should require OTP verification in addition to credentials.
**Validates: Requirements 11.4**

Property 58: Session Expiration
*For any* session that has been inactive for 24 hours, subsequent API requests should fail with an authentication error requiring re-login.
**Validates: Requirements 11.6**

Property 59: Multi-Store Context Switching
*For any* Retailer with multiple stores, switching the active store should change the data context so subsequent queries return data for the selected store.
**Validates: Requirements 11.7**

### Data Persistence Properties

Property 60: Transaction Persistence Latency
*For any* recorded transaction (sales, expense, inventory update), it should be persisted to DynamoDB within 2 seconds of the API call.
**Validates: Requirements 12.1**

Property 61: Data Encryption at Rest
*For any* data persisted to DynamoDB or S3, encryption at rest should be enabled using AWS KMS.
**Validates: Requirements 12.2**

Property 62: Retry Logic on Failure
*For any* failed database operation, the system should retry up to 3 times before returning an error to the user.
**Validates: Requirements 12.4**

Property 63: Offline Command Queuing
*For any* voice command issued while the system is offline, it should be queued locally and synced to the server when connectivity is restored.
**Validates: Requirements 12.5**

Property 64: TLS Encryption in Transit
*For any* data transmitted between client and server, TLS 1.3 encryption should be used.
**Validates: Requirements 12.6**

Property 65: CSV Export Format
*For any* data export request, the output should be valid CSV format with proper headers and escaped fields.
**Validates: Requirements 12.7**

### Performance Properties

Property 66: Voice Processing Start Latency
*For any* voice command, the Voice_Interface should begin processing (send to Transcribe) within 500 milliseconds of receiving the audio.
**Validates: Requirements 13.1**

Property 67: End-to-End Response Latency
*For any* voice command, the system should return a complete response within 2 seconds under normal load conditions.
**Validates: Requirements 13.2**

Property 68: High Load Performance
*For any* system state under high load, 95% of requests should complete within 3 seconds (95th percentile latency < 3s).
**Validates: Requirements 13.3**

Property 69: Auto-Scaling Behavior
*For any* increase in concurrent users, the system should scale automatically without returning errors due to capacity limits.
**Validates: Requirements 13.4**

Property 70: Large Inventory Performance
*For any* Store_Profile with over 10,000 Inventory_Items, inventory queries should complete within 2 seconds.
**Validates: Requirements 13.5**

Property 71: Batch Report Generation Performance
*For any* scheduled daily report generation across all users, the batch process should complete within 30 minutes of the scheduled time.
**Validates: Requirements 13.6**

### Conversation Quality Properties

Property 72: Context Retention Duration
*For any* conversation, the Context_Manager should maintain entity references and conversation state for up to 5 conversational turns.
**Validates: Requirements 14.2**

Property 73: Pronoun Resolution
*For any* use of pronouns ("it", "that", "this") in a voice command, the Context_Manager should resolve them to the correct previously mentioned entity.
**Validates: Requirements 14.3**

Property 74: Clarification on Unrecognized Input
*For any* voice command that cannot be understood or classified, the system should generate a clarification request rather than failing silently or guessing.
**Validates: Requirements 14.4**

Property 75: Interrupt Handling
*For any* voice response in progress, if the Retailer interrupts with a new command, the system should stop the current response and process the new command.
**Validates: Requirements 14.6**

Property 76: Disambiguation on Ambiguity
*For any* ambiguous input (e.g., "add stock" without specifying product), the system should ask disambiguating questions before executing the action.
**Validates: Requirements 14.7**

### GST Compliance Properties

Property 77: GST Calculation Accuracy
*For any* Sales_Transaction, the GST amount should be calculated as (base_amount × gst_rate / 100) based on the product's category and applicable tax slab.
**Validates: Requirements 15.1**

Property 78: Input GST Extraction
*For any* Expense_Record with GST information, the input GST amount should be extracted and recorded in the gst_amount field.
**Validates: Requirements 15.2**

Property 79: GST Summary Calculation
*For any* time period, the GST summary should correctly sum all output GST (from sales) and input GST (from expenses).
**Validates: Requirements 15.3**

Property 80: Net GST Liability Invariant
*For any* GST report, net GST liability should equal output GST minus input GST: net_liability = output_gst - input_gst.
**Validates: Requirements 15.4**

Property 81: GSTIN Format Validation
*For any* GSTIN input, the system should validate it matches the Indian GSTIN format (15 characters: 2 digits + 10 alphanumeric + 1 letter + 1 digit + 1 alphanumeric) before storing.
**Validates: Requirements 15.5**

Property 82: Missing GST Rate Prompt
*For any* product without a configured GST rate, attempting to record a sale should prompt the Retailer to specify the applicable GST rate.
**Validates: Requirements 15.7**


## Error Handling

### Error Categories

#### 1. Voice Processing Errors

**Transcription Failures**
- Error: Amazon Transcribe fails to convert speech to text
- Handling: 
  - Retry up to 2 times with exponential backoff
  - If still failing, prompt user: "I couldn't hear that clearly. Could you please repeat?"
  - Log error to CloudWatch for analysis
  - Fallback: Offer text input option

**Intent Classification Failures**
- Error: Lex cannot determine user intent with confidence > 0.7
- Handling:
  - Ask clarifying question: "I'm not sure what you want to do. Are you trying to record a sale, check inventory, or something else?"
  - Provide voice menu of common actions
  - Log low-confidence intents for model improvement

**Entity Extraction Failures**
- Error: Required entities missing from voice command
- Handling:
  - Identify missing entities
  - Ask specific questions: "Which product?", "How much quantity?"
  - Maintain conversation context to avoid re-asking
  - Maximum 3 clarification attempts before suggesting text input

#### 2. Database Errors

**DynamoDB Throttling**
- Error: ProvisionedThroughputExceededException
- Handling:
  - Automatic retry with exponential backoff (AWS SDK default)
  - If persistent, switch to on-demand billing mode
  - Alert operations team via CloudWatch alarm
  - User message: "System is busy. Please try again in a moment."

**Item Not Found**
- Error: Product/Retailer/Transaction not found in database
- Handling:
  - For products: "I couldn't find that product. Would you like to add it?"
  - For transactions: "I couldn't find that transaction. Please check the transaction ID."
  - Log missing item queries for data integrity analysis

**Conditional Check Failures**
- Error: Optimistic locking failure (concurrent updates)
- Handling:
  - Retry operation with fresh data
  - Maximum 3 retries
  - User message: "Please try that again."

**Data Validation Errors**
- Error: Invalid data format or constraint violation
- Handling:
  - Return specific validation error to user
  - Example: "GST rate must be between 0 and 28 percent"
  - Log validation failures for pattern analysis

#### 3. Business Logic Errors

**Insufficient Inventory**
- Error: Sale quantity exceeds available stock
- Handling:
  - Warn user: "Only 10 kg available. Current stock is low."
  - Allow sale to proceed (negative inventory allowed for flexibility)
  - Generate immediate low stock alert
  - Log for inventory accuracy analysis

**Invalid GST Configuration**
- Error: Product has no GST rate configured
- Handling:
  - Prompt: "What is the GST rate for this product? 0%, 5%, 12%, 18%, or 28%?"
  - Store the rate for future transactions
  - Suggest common rate based on product category

**Duplicate Transaction Detection**
- Error: Identical transaction within 1 minute
- Handling:
  - Ask confirmation: "You just recorded a similar sale. Is this a new transaction?"
  - If yes, proceed with unique transaction_id
  - If no, return previous transaction details

**Date Range Errors**
- Error: Invalid date range (end before start, future dates)
- Handling:
  - Return error: "Invalid date range. End date must be after start date."
  - Suggest correction: "Did you mean this month?"
  - Default to current month if ambiguous

#### 4. External Service Errors

**AWS Service Outages**
- Error: Transcribe/Polly/Lex/Bedrock unavailable
- Handling:
  - Check AWS Service Health Dashboard
  - Fallback to text-only mode if voice services down
  - Queue requests for retry when service recovers
  - User message: "Voice features temporarily unavailable. You can use text input."
  - Alert operations team immediately

**Network Connectivity Issues**
- Error: Client loses internet connection
- Handling:
  - Detect offline state in mobile app
  - Queue commands locally with timestamps
  - Show offline indicator in UI
  - Sync queued commands when connectivity restored
  - Resolve conflicts (last-write-wins for same entity)

**API Gateway Timeout**
- Error: Lambda execution exceeds 30 seconds
- Handling:
  - Return timeout error to client
  - Log slow operations for optimization
  - For long-running operations (reports, insights), use async pattern:
    - Return job ID immediately
    - Process in background
    - Notify when complete

#### 5. Authentication and Authorization Errors

**Invalid Token**
- Error: Expired or malformed JWT token
- Handling:
  - Return 401 Unauthorized
  - Client automatically attempts token refresh
  - If refresh fails, redirect to login
  - User message: "Your session expired. Please log in again."

**Insufficient Permissions**
- Error: User attempts unauthorized action
- Handling:
  - Return 403 Forbidden
  - Log unauthorized access attempts
  - User message: "You don't have permission to perform this action."

**Rate Limiting**
- Error: Too many requests from single user/IP
- Handling:
  - Return 429 Too Many Requests
  - Include Retry-After header
  - User message: "Too many requests. Please wait a moment."
  - Implement exponential backoff on client

#### 6. Data Consistency Errors

**Inventory Sync Issues**
- Error: Inventory count mismatch between system and physical stock
- Handling:
  - Provide manual reconciliation feature
  - Allow retailer to set correct stock level
  - Log discrepancy for analysis
  - Generate audit report of changes

**Transaction Rollback**
- Error: Partial transaction failure (sale recorded but inventory not updated)
- Handling:
  - Implement compensating transactions
  - Retry inventory update with idempotency key
  - If retry fails, create manual reconciliation task
  - Alert operations team for data integrity check

### Error Response Format

All API errors follow consistent format:

```typescript
{
  "error": {
    "code": "INSUFFICIENT_INVENTORY",
    "message": "Only 10 kg available. Current stock is low.",
    "details": {
      "product_id": "prod_123",
      "requested_quantity": 50,
      "available_quantity": 10
    },
    "timestamp": 1705334400,
    "request_id": "req_abc123"
  }
}
```

### Error Logging Strategy

**CloudWatch Logs**:
- All errors logged with severity level (ERROR, WARN, INFO)
- Include request_id for tracing
- Include user context (retailer_id, session_id)
- Include error stack traces for debugging

**CloudWatch Metrics**:
- Error rate by error type
- Error rate by Lambda function
- Error rate by API endpoint
- 5xx error count (server errors)
- 4xx error count (client errors)

**Alarms**:
- Error rate > 5% for any Lambda function
- 5xx error rate > 1% for API Gateway
- DynamoDB throttling events > 10/minute
- Voice service failures > 10/minute

### Graceful Degradation

**Voice Services Unavailable**:
- Fall back to text input/output
- Maintain full functionality without voice
- Notify user of degraded mode

**AI Services Unavailable**:
- Disable insights generation
- Continue core operations (sales, inventory, expenses)
- Queue insight requests for later processing

**Database Read Failures**:
- Return cached data if available
- Show stale data warning to user
- Retry in background

**Database Write Failures**:
- Queue writes locally
- Retry with exponential backoff
- Sync when database recovers
- Prevent data loss


## Testing Strategy

### Overview

MunimJi.AI employs a comprehensive testing strategy combining unit tests, property-based tests, integration tests, and end-to-end tests. The dual testing approach ensures both specific examples work correctly (unit tests) and universal properties hold across all inputs (property-based tests).

### Testing Pyramid

```
                    E2E Tests (10%)
                 ┌─────────────────┐
                 │  User Journeys  │
                 └─────────────────┘
              Integration Tests (20%)
           ┌──────────────────────────┐
           │  API + Database + AWS    │
           └──────────────────────────┘
         Property-Based Tests (30%)
      ┌────────────────────────────────┐
      │  Universal Properties (100+)   │
      └────────────────────────────────┘
           Unit Tests (40%)
   ┌──────────────────────────────────────┐
   │  Functions, Classes, Components      │
   └──────────────────────────────────────┘
```

### Property-Based Testing

**Framework**: fast-check (for TypeScript/JavaScript)

**Configuration**:
- Minimum 100 iterations per property test
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing examples
- Timeout: 30 seconds per property

**Property Test Structure**:
```typescript
import fc from 'fast-check';

describe('Feature: munimji-ai, Property 4: Inventory Deduction Invariant', () => {
  it('should decrease inventory by sold quantity for any sale', () => {
    fc.assert(
      fc.property(
        fc.record({
          product_id: fc.uuid(),
          initial_stock: fc.integer({ min: 10, max: 1000 }),
          sold_quantity: fc.integer({ min: 1, max: 50 })
        }),
        async ({ product_id, initial_stock, sold_quantity }) => {
          // Setup: Create product with initial stock
          await createProduct(product_id, initial_stock);
          
          // Action: Record sale
          await recordSale(product_id, sold_quantity);
          
          // Assertion: Verify invariant
          const product = await getProduct(product_id);
          expect(product.current_stock).toBe(initial_stock - sold_quantity);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

**Custom Generators**:

```typescript
// Generate valid Indian phone numbers
const phoneNumberArb = fc.string({ minLength: 10, maxLength: 10 })
  .map(s => '+91' + s.replace(/\D/g, '').slice(0, 10));

// Generate valid GSTIN
const gstinArb = fc.tuple(
  fc.integer({ min: 10, max: 37 }),
  fc.stringOf(fc.constantFrom('0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'), { minLength: 10, maxLength: 10 }),
  fc.constantFrom('A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'),
  fc.integer({ min: 0, max: 9 }),
  fc.constantFrom('Z')
).map(([state, pan, entity, checksum, z]) => 
  `${state}${pan}${entity}${checksum}${z}`
);

// Generate sales transactions
const salesTransactionArb = fc.record({
  retailer_id: fc.uuid(),
  items: fc.array(fc.record({
    product_id: fc.uuid(),
    product_name: fc.constantFrom('Rice', 'Wheat', 'Sugar', 'Oil', 'Dal'),
    quantity: fc.integer({ min: 1, max: 100 }),
    unit_price: fc.float({ min: 10, max: 500 }),
    gst_rate: fc.constantFrom(0, 5, 12, 18, 28)
  }), { minLength: 1, maxLength: 10 }),
  payment_method: fc.constantFrom('cash', 'upi', 'card', 'credit')
});

// Generate voice commands in Hindi/English
const voiceCommandArb = fc.oneof(
  fc.constant('पांच किलो चावल बेचा'),
  fc.constant('sold 5 kg rice'),
  fc.constant('स्टॉक बताओ'),
  fc.constant('check inventory'),
  fc.constant('खर्च दर्ज करो पांच हजार बिजली बिल'),
  fc.constant('record expense 5000 electricity')
);
```

**Property Test Coverage**:
- All 82 correctness properties from design document
- Each property maps to specific requirements
- Properties cover: invariants, round-trips, error conditions, performance bounds

### Unit Testing

**Framework**: Jest (for TypeScript/JavaScript)

**Coverage Target**: 80% code coverage minimum

**Unit Test Categories**:

1. **Business Logic Tests**
   - GST calculation functions
   - Inventory threshold calculations
   - P&L computation
   - Date range validations

2. **Data Model Tests**
   - Entity validation
   - Schema compliance
   - Default value assignment

3. **Utility Function Tests**
   - Date formatting
   - Currency formatting
   - String sanitization
   - Language detection

**Example Unit Tests**:

```typescript
describe('GST Calculation', () => {
  it('should calculate 5% GST correctly', () => {
    const result = calculateGST(100, 5);
    expect(result.gst_amount).toBe(5.00);
    expect(result.total_amount).toBe(105.00);
  });

  it('should handle zero GST rate', () => {
    const result = calculateGST(100, 0);
    expect(result.gst_amount).toBe(0);
    expect(result.total_amount).toBe(100.00);
  });

  it('should round to 2 decimal places', () => {
    const result = calculateGST(33.33, 18);
    expect(result.gst_amount).toBe(6.00);
    expect(result.total_amount).toBe(39.33);
  });
});

describe('Low Stock Threshold', () => {
  it('should use 10 units for products with low sales', () => {
    const threshold = calculateDefaultThreshold(5); // 5 units avg monthly sales
    expect(threshold).toBe(10);
  });

  it('should use 10% of sales for high-volume products', () => {
    const threshold = calculateDefaultThreshold(500); // 500 units avg monthly sales
    expect(threshold).toBe(50);
  });
});

describe('GSTIN Validation', () => {
  it('should accept valid GSTIN', () => {
    expect(validateGSTIN('27AABCU9603R1ZM')).toBe(true);
  });

  it('should reject invalid length', () => {
    expect(validateGSTIN('27AABCU9603R1Z')).toBe(false);
  });

  it('should reject invalid format', () => {
    expect(validateGSTIN('INVALID_GSTIN_12')).toBe(false);
  });
});
```

### Integration Testing

**Framework**: Jest + AWS SDK mocks / LocalStack

**Scope**: Test interactions between components and AWS services

**Integration Test Categories**:

1. **Lambda + DynamoDB**
   - Test Lambda functions with real DynamoDB Local
   - Verify data persistence and retrieval
   - Test query patterns and indexes

2. **Lambda + S3**
   - Test file upload and download
   - Verify lifecycle policies
   - Test presigned URL generation

3. **API Gateway + Lambda**
   - Test request/response transformation
   - Verify authorization
   - Test error handling

4. **Step Functions Workflows**
   - Test state machine execution
   - Verify error handling and retries
   - Test parallel execution

**Example Integration Tests**:

```typescript
describe('Sales API Integration', () => {
  let dynamoClient: DynamoDBClient;
  
  beforeAll(async () => {
    // Setup DynamoDB Local
    dynamoClient = new DynamoDBClient({
      endpoint: 'http://localhost:8000'
    });
    await createTables(dynamoClient);
  });

  it('should record sale and update inventory', async () => {
    // Setup: Create product
    await createProduct({
      retailer_id: 'retailer_1',
      product_id: 'prod_1',
      current_stock: 100
    });

    // Action: Record sale via API
    const response = await request(app)
      .post('/api/v1/sales')
      .send({
        items: [{
          product_id: 'prod_1',
          quantity: 10,
          unit_price: 45.00
        }]
      });

    // Assertions
    expect(response.status).toBe(200);
    expect(response.body.success).toBe(true);

    // Verify inventory updated
    const product = await getProduct('retailer_1', 'prod_1');
    expect(product.current_stock).toBe(90);

    // Verify sale recorded
    const sale = await getSale('retailer_1', response.body.transaction_id);
    expect(sale.total_amount).toBe(472.50); // 450 + 5% GST
  });
});

describe('Daily Report Workflow', () => {
  it('should generate report and send notification', async () => {
    // Setup: Create sales data
    await createSalesData('retailer_1', 10);

    // Action: Trigger Step Function
    const execution = await stepFunctions.startExecution({
      stateMachineArn: DAILY_REPORT_STATE_MACHINE,
      input: JSON.stringify({ retailer_id: 'retailer_1' })
    });

    // Wait for completion
    await waitForExecution(execution.executionArn);

    // Assertions
    const report = await getLatestReport('retailer_1');
    expect(report).toBeDefined();
    expect(report.metrics.total_transactions).toBe(10);

    // Verify notification sent
    const notifications = await getSNSMessages();
    expect(notifications).toContainEqual(
      expect.objectContaining({
        topic: 'daily-reports-topic',
        message: expect.stringContaining('retailer_1')
      })
    );
  });
});
```

### End-to-End Testing

**Framework**: Playwright (for mobile app) + Postman/Newman (for API)

**Scope**: Test complete user journeys from UI to database

**E2E Test Scenarios**:

1. **New Retailer Onboarding**
   - Register with phone number
   - Verify OTP
   - Set language preference
   - Add first product
   - Record first sale

2. **Daily Operations Flow**
   - Login
   - Record multiple sales via voice
   - Check inventory levels
   - Record expenses
   - View daily report

3. **Business Insights Journey**
   - Accumulate sales data over time
   - Trigger insights generation
   - View personalized recommendations
   - Act on insights (e.g., reorder stock)

4. **Error Recovery**
   - Lose network connection mid-transaction
   - Verify offline queuing
   - Restore connection
   - Verify sync and data consistency

5. **Multi-Language Support**
   - Switch language from Hindi to English
   - Verify all UI updates
   - Record transaction in English
   - Verify voice responses in English

**Example E2E Test**:

```typescript
describe('Voice Sales Recording E2E', () => {
  it('should record sale via voice command end-to-end', async () => {
    // Setup: Login as retailer
    await page.goto('https://app.munimji.ai');
    await login('+919876543210', '123456');

    // Action: Tap voice button
    await page.click('[data-testid="voice-button"]');

    // Simulate voice input (using test audio file)
    await page.evaluate(() => {
      window.mockVoiceInput('पांच किलो चावल बेचा');
    });

    // Wait for processing
    await page.waitForSelector('[data-testid="confirmation-message"]');

    // Assertions
    const confirmationText = await page.textContent('[data-testid="confirmation-message"]');
    expect(confirmationText).toContain('बिक्री दर्ज हो गई');

    // Verify in database
    const sales = await getSalesForToday('retailer_1');
    expect(sales).toHaveLength(1);
    expect(sales[0].items[0].product_name).toBe('Rice');
    expect(sales[0].items[0].quantity).toBe(5);

    // Verify inventory updated
    const inventory = await getInventory('retailer_1');
    const rice = inventory.find(p => p.product_name === 'Rice');
    expect(rice.current_stock).toBeLessThan(initialStock);
  });
});
```

### Performance Testing

**Tool**: Artillery.io for load testing

**Test Scenarios**:

1. **Voice Command Load Test**
   - Simulate 1000 concurrent users
   - Each user sends 10 voice commands
   - Measure: p50, p95, p99 latency
   - Target: p95 < 2 seconds

2. **API Endpoint Load Test**
   - Test each endpoint at 100 req/sec
   - Measure: throughput, error rate, latency
   - Target: 0% error rate, p95 < 500ms

3. **Daily Report Generation**
   - Simulate 10,000 retailers
   - Trigger batch report generation
   - Measure: completion time
   - Target: < 30 minutes

4. **Database Performance**
   - Test with 10,000+ products per retailer
   - Measure query latency
   - Target: < 2 seconds for inventory queries

**Example Load Test Configuration**:

```yaml
config:
  target: 'https://api.munimji.ai'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 300
      arrivalRate: 100
      name: "Sustained load"
    - duration: 60
      arrivalRate: 200
      name: "Spike test"
  processor: "./test-helpers.js"

scenarios:
  - name: "Record Sales"
    weight: 50
    flow:
      - post:
          url: "/api/v1/sales"
          headers:
            Authorization: "Bearer {{ $processEnvironment.TEST_TOKEN }}"
          json:
            items:
              - product_id: "{{ randomProductId() }}"
                quantity: "{{ randomInt(1, 50) }}"
                unit_price: "{{ randomFloat(10, 500) }}"
          capture:
            - json: "$.transaction_id"
              as: "transactionId"
          expect:
            - statusCode: 200
            - contentType: json
            - hasProperty: success

  - name: "Check Inventory"
    weight: 30
    flow:
      - get:
          url: "/api/v1/inventory"
          headers:
            Authorization: "Bearer {{ $processEnvironment.TEST_TOKEN }}"
          expect:
            - statusCode: 200
            - contentType: json

  - name: "Get Daily Report"
    weight: 20
    flow:
      - get:
          url: "/api/v1/reports/daily"
          headers:
            Authorization: "Bearer {{ $processEnvironment.TEST_TOKEN }}"
          expect:
            - statusCode: 200
            - contentType: json
```

### Security Testing

**Tools**: OWASP ZAP, AWS Inspector

**Test Categories**:

1. **Authentication Testing**
   - Test token expiration
   - Test invalid tokens
   - Test token refresh flow
   - Test MFA bypass attempts

2. **Authorization Testing**
   - Test cross-retailer data access
   - Test privilege escalation
   - Test API endpoint permissions

3. **Input Validation**
   - SQL injection attempts (though using NoSQL)
   - XSS attempts in voice input
   - Command injection in voice commands
   - Malformed JSON payloads

4. **Rate Limiting**
   - Test API rate limits
   - Test DDoS protection
   - Test WAF rules

5. **Data Encryption**
   - Verify TLS 1.3 in transit
   - Verify KMS encryption at rest
   - Test key rotation

### Voice Recognition Testing

**Approach**: Record test audio samples in Hindi and English

**Test Data**:
- 100 Hindi voice commands from different speakers
- 100 English voice commands from different speakers
- 50 code-mixed (Hinglish) commands
- Various background noise levels
- Different accents (North Indian, South Indian, etc.)

**Metrics**:
- Transcription accuracy (target: 95%)
- Intent classification accuracy (target: 90%)
- Entity extraction accuracy (target: 85%)
- End-to-end success rate (target: 90%)

**Test Process**:
1. Record audio samples with consent
2. Manually transcribe and label (ground truth)
3. Process through Transcribe + Lex
4. Compare results with ground truth
5. Calculate accuracy metrics
6. Identify failure patterns
7. Improve custom vocabulary and Lex training

### Accessibility Testing

**Mobile App Accessibility**:
- Screen reader compatibility (TalkBack, VoiceOver)
- Voice-only navigation
- High contrast mode
- Font size adjustments
- Touch target sizes (minimum 44x44 dp)

**Testing Tools**:
- Android Accessibility Scanner
- iOS Accessibility Inspector
- Manual testing with screen readers

### Monitoring and Observability in Testing

**Test Observability**:
- All tests log to CloudWatch
- Test execution metrics tracked
- Failed test screenshots captured
- Test performance trends monitored

**Synthetic Monitoring**:
- CloudWatch Synthetics canaries
- Run critical user journeys every 5 minutes
- Alert on failures
- Measure availability and latency

**Example Canary**:
```javascript
const synthetics = require('Synthetics');
const log = require('SyntheticsLogger');

const apiCanary = async function () {
  // Test sales API
  const response = await synthetics.executeHttpStep('Record Sale', {
    url: 'https://api.munimji.ai/api/v1/sales',
    method: 'POST',
    headers: {
      'Authorization': 'Bearer ' + process.env.TEST_TOKEN
    },
    body: JSON.stringify({
      items: [{
        product_id: 'test_product',
        quantity: 1,
        unit_price: 100
      }]
    })
  });

  if (response.statusCode !== 200) {
    throw new Error('Sales API failed');
  }

  log.info('Sales API test passed');
};

exports.handler = async () => {
  return await apiCanary();
};
```

### Test Data Management

**Test Data Strategy**:
- Separate test AWS account
- Dedicated test DynamoDB tables
- Test data generation scripts
- Automated cleanup after tests

**Test Data Generators**:
```typescript
// Generate realistic test retailer
function generateTestRetailer(): Retailer {
  return {
    retailer_id: faker.datatype.uuid(),
    phone_number: '+91' + faker.phone.number('##########'),
    store_name: faker.company.name() + ' Store',
    gstin: generateGSTIN(),
    language_preference: faker.helpers.arrayElement(['hi', 'en']),
    business_hours: {
      open: '09:00',
      close: '22:00',
      days: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
    },
    created_at: Date.now(),
    updated_at: Date.now()
  };
}

// Generate sales history
function generateSalesHistory(retailer_id: string, days: number): SalesTransaction[] {
  const transactions: SalesTransaction[] = [];
  const products = ['Rice', 'Wheat', 'Sugar', 'Oil', 'Dal'];
  
  for (let i = 0; i < days; i++) {
    const numTransactions = faker.datatype.number({ min: 5, max: 20 });
    for (let j = 0; j < numTransactions; j++) {
      transactions.push({
        retailer_id,
        transaction_id: faker.datatype.uuid(),
        timestamp: Date.now() - (i * 24 * 60 * 60 * 1000),
        items: [{
          product_id: faker.datatype.uuid(),
          product_name: faker.helpers.arrayElement(products),
          quantity: faker.datatype.number({ min: 1, max: 50 }),
          unit_price: faker.datatype.float({ min: 10, max: 500 }),
          gst_rate: faker.helpers.arrayElement([0, 5, 12, 18, 28]),
          gst_amount: 0, // calculated
          total: 0 // calculated
        }],
        total_amount: 0, // calculated
        total_gst: 0, // calculated
        payment_method: faker.helpers.arrayElement(['cash', 'upi', 'card']),
        created_at: Date.now()
      });
    }
  }
  
  return transactions;
}
```

### CI/CD Testing Pipeline

**GitHub Actions Workflow**:

```yaml
name: Test Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v3

  property-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run test:property
        timeout-minutes: 30

  integration-tests:
    runs-on: ubuntu-latest
    services:
      dynamodb:
        image: amazon/dynamodb-local
        ports:
          - 8000:8000
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run test:integration
        env:
          DYNAMODB_ENDPOINT: http://localhost:8000

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx playwright install
      - run: npm run test:e2e
        env:
          TEST_ENV: staging

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### Test Environments

**Development (dev)**:
- Local DynamoDB
- Mocked AWS services
- Fast feedback loop
- Individual developer testing

**Staging (staging)**:
- Full AWS environment (separate account)
- Real AWS services
- Integration and E2E testing
- Pre-production validation

**Production (prod)**:
- Live environment
- Synthetic monitoring only
- No destructive tests
- Real user monitoring

### Test Metrics and Reporting

**Key Metrics**:
- Test coverage: 80% minimum
- Property test pass rate: 100%
- Unit test pass rate: 100%
- Integration test pass rate: 95%+
- E2E test pass rate: 90%+
- Test execution time: < 15 minutes total

**Reporting**:
- Daily test summary email
- Test trends dashboard
- Failed test alerts
- Coverage reports in PRs
- Performance regression alerts

### Continuous Testing

**Automated Testing Schedule**:
- Unit + Property tests: On every commit
- Integration tests: On every PR
- E2E tests: On every merge to main
- Load tests: Weekly
- Security scans: Daily
- Synthetic monitoring: Every 5 minutes

**Test Maintenance**:
- Review flaky tests weekly
- Update test data monthly
- Refresh voice samples quarterly
- Review and update properties when requirements change

### Testing Best Practices

1. **Test Isolation**: Each test should be independent and not rely on other tests
2. **Test Data**: Use factories and generators for consistent test data
3. **Cleanup**: Always clean up test data after tests complete
4. **Idempotency**: Tests should be repeatable with same results
5. **Fast Feedback**: Unit tests should run in < 1 minute
6. **Clear Assertions**: Use descriptive assertion messages
7. **Test Documentation**: Document complex test scenarios
8. **Property First**: Write property tests for universal behaviors, unit tests for specific examples
9. **Mock External Services**: Mock AWS services in unit tests, use real services in integration tests
10. **Monitor Test Health**: Track test execution time and flakiness

### Testing Checklist for New Features

- [ ] Write property tests for universal behaviors
- [ ] Write unit tests for specific examples and edge cases
- [ ] Write integration tests for AWS service interactions
- [ ] Add E2E test for critical user journey
- [ ] Update test data generators if needed
- [ ] Document test scenarios
- [ ] Verify test coverage meets 80% threshold
- [ ] Run full test suite locally before PR
- [ ] Review test results in CI/CD pipeline
- [ ] Update synthetic monitoring if needed
