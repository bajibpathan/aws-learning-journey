# Amazon Comprehend

## 1. What is Amazon Comprehend?

Amazon Comprehend is a fully managed machine learning service that uses Natural Language Processing (NLP) to analyze text and extract meaningful information from unstructured data.

It enables organizations to understand the content, context, sentiment, and relationships within text without requiring specialized machine learning expertise.

Amazon Comprehend supports both real-time and asynchronous batch analysis using pretrained models and customer-trained models.

### Key Benefits

- Extracts meaningful insights from unstructured text.
- Identifies entities, key phrases, and dominant languages.
- Performs sentiment analysis.
- Identifies personally identifiable information (PII).
- Supports custom document classification and entity recognition.
- Supports real-time and batch processing.
- Integrates with other AWS services.
- Requires no underlying machine learning infrastructure management.

## 2. Natural Language Processing (NLP)

Natural Language Processing is a branch of artificial intelligence that enables computers to analyze, interpret, and understand human language.

Amazon Comprehend uses NLP to transform unstructured text into structured information that applications can process.

### Examples of Unstructured Data

- Customer support emails.
- Customer reviews.
- Social media posts.
- Chat conversations.
- Business documents.
- Meeting transcripts.
- Clinical notes.

### How Amazon Comprehend Works

```mermaid
flowchart TD
    A[Unstructured Text] --> B[Amazon Comprehend]
    B --> C[Natural Language Processing]

    C --> D[Entity Recognition]
    C --> E[Key Phrase Extraction]
    C --> F[Sentiment Analysis]
    C --> G[Language Detection]
    C --> H[PII Detection]

    D --> I[Structured Insights]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J[Downstream Applications]
```

## 3. Key Features of Amazon Comprehend

| Feature | Description |
|---------|-------------|
| Entity Recognition | Identifies people, organizations, locations, dates, quantities, and other supported entities. |
| Key Phrase Extraction | Identifies important phrases and concepts within text. |
| Sentiment Analysis | Determines whether text expresses positive, negative, neutral, or mixed sentiment. |
| Dominant Language Detection | Identifies the dominant language within text. |
| PII Detection | Identifies supported personally identifiable information. |
| PII Redaction | Supports redacting sensitive information through applicable processing workflows. |
| Syntax Analysis | Identifies grammatical elements such as nouns, verbs, and adjectives. |
| Topic Modeling | Identifies common topics across a collection of documents. |
| Custom Classification | Classifies documents using customer-defined categories. |
| Custom Entity Recognition | Identifies business-specific entities using customer-trained models. |
| Targeted Sentiment | Identifies sentiment associated with specific entities within supported text. |

Feature availability depends on the supported language, processing mode, and AWS Region.

## 4. Entity Recognition

Entity recognition identifies and categorizes meaningful elements within unstructured text.

Amazon Comprehend provides pretrained models that recognize common entity types.

### Supported Entity Types

| Entity Type | Description | Example |
|-------------|-------------|---------|
| PERSON | Names of individuals | John Smith |
| LOCATION | Geographical locations | Toronto |
| ORGANIZATION | Companies and organizations | Amazon |
| COMMERCIAL_ITEM | Products and commercial items | Smartphone |
| DATE | Dates and time-related references | January 1, 2027 |
| QUANTITY | Numerical quantities and measurements | 14 hours |
| EVENT | Named events | AWS re:Invent |
| TITLE | Titles of creative works | Book title |
| OTHER | Other recognized entities | Miscellaneous entities |

### Example

Consider the following sentence:

> John purchased a new smartphone in Toronto for $800.

Amazon Comprehend may identify the following entities.

| Entity | Entity Type |
|--------|-------------|
| John | PERSON |
| Smartphone | COMMERCIAL_ITEM |
| Toronto | LOCATION |
| $800 | QUANTITY |

The extracted information can be stored in a database or used by downstream applications.

### Confidence Scores

Amazon Comprehend returns confidence scores for detected entities.

Confidence scores generally range from 0 to 1.

| Confidence Score | Percentage Equivalent |
|------------------|-----------------------|
| 0.99 | 99% |
| 0.90 | 90% |
| 0.75 | 75% |
| 0.50 | 50% |

A higher confidence score indicates greater model confidence in the prediction. However, it does not guarantee that the prediction is correct.

## 5. Key Phrase Extraction

Key phrase extraction identifies important phrases within a document that represent significant concepts or information.

### Example

Consider the following customer feedback:

> I am disappointed with the new smartphone because the battery life is significantly shorter than advertised.

Amazon Comprehend may extract phrases such as:

- The new smartphone.
- The battery life.

These phrases help organizations identify important subjects discussed within customer feedback.

### Common Use Cases

- Identifying frequently reported customer issues.
- Extracting important phrases from support tickets.
- Analyzing product reviews.
- Improving document indexing and search.
- Identifying common business concerns.

Key phrase extraction identifies significant phrases rather than generating a complete document summary.

## 6. Sentiment Analysis

Sentiment analysis determines the overall emotional tone expressed within text.

This is particularly useful for customer service, help desk operations, product reviews, and customer experience management.

### Sentiment Categories

| Sentiment | Description | Example |
|-----------|-------------|---------|
| POSITIVE | Expresses satisfaction or appreciation. | The application works perfectly. |
| NEGATIVE | Expresses dissatisfaction or frustration. | The application keeps crashing. |
| NEUTRAL | Provides information without a strong emotional tone. | The application was updated yesterday. |
| MIXED | Contains both positive and negative opinions. | The application is fast, but the interface is difficult to use. |

### Illustrative API Response

```json
{
    "Sentiment": "NEGATIVE",
    "SentimentScore": {
        "Positive": 0.002,
        "Negative": 0.990,
        "Neutral": 0.005,
        "Mixed": 0.003
    }
}
```

Amazon Comprehend returns confidence scores for all four sentiment categories and identifies the predicted dominant sentiment.

### Customer Support Use Case

An organization receives thousands of customer support emails every day.

Amazon Comprehend can analyze incoming messages and identify customers expressing dissatisfaction.

```mermaid
flowchart TD
    A[Customer Support Messages] --> B[Amazon Comprehend]
    B --> C[Sentiment Analysis]

    C --> D{Detected Sentiment}

    D -->|Positive| E[Standard Processing]
    D -->|Neutral| F[Standard Support Queue]
    D -->|Negative| G[Priority Review Queue]
    D -->|Mixed| H[Further Investigation]

    G --> I[Customer Support Team]
    H --> I
```

The application can use sentiment results alongside business rules to prioritize customer complaints.

Amazon Comprehend identifies sentiment, while the application implements routing and prioritization decisions.

Negative sentiment should not be the only factor used to determine incident severity or customer support priority.

## 7. Dominant Language Detection

Amazon Comprehend can identify the dominant language within a block of text.

### Example

| Input Text | Detected Language | Language Code |
|------------|-------------------|---------------|
| Welcome to AWS. | English | en |
| Bonjour tout le monde. | French | fr |
| Hola, buenos días. | Spanish | es |

### Common Use Cases

- Routing customer support messages to language-specific teams.
- Identifying the language of uploaded documents.
- Processing multilingual customer feedback.
- Integrating with Amazon Translate.
- Selecting appropriate language-specific processing workflows.

Amazon Comprehend identifies languages but does not translate text.

Amazon Translate should be used when language translation is required.

## 8. Personally Identifiable Information (PII) Detection

Amazon Comprehend can identify supported personally identifiable information within unstructured text.

PII refers to information that can identify or be associated with an individual.

### Examples of PII

- Personal names.
- Telephone numbers.
- Email addresses.
- Physical addresses.
- Credit card numbers.
- Bank account numbers.
- Social Security numbers.
- Passport numbers.
- Other supported personal identifiers.

### Example – Original Text

```text
My name is John Smith.
You can contact me at 416-555-0100.
```

### Example – Redacted Text

```text
My name is [NAME].
You can contact me at [PHONE].
```

### PII Processing Workflow

```mermaid
flowchart LR
    A[Unstructured Text] --> B[Amazon Comprehend]
    B --> C[PII Detection]
    C --> D[Redaction Workflow]
    D --> E[Redacted Text]
    E --> F[Storage or Analytics]
```

Amazon Comprehend supports real-time PII detection and applicable asynchronous PII redaction jobs.

For real-time detection, an application can use the returned entity types and text offsets to implement its own redaction logic.

### Important Considerations

- PII detection does not guarantee identification of every sensitive data element.
- Original documents must be protected separately.
- Redaction results should be validated before sharing sensitive information.
- PII detection and redaction support compliance requirements but do not automatically guarantee regulatory compliance.

## 9. Syntax Analysis and Topic Modeling

### Syntax Analysis

Syntax analysis identifies grammatical components within text.

Examples include:

| Word | Grammatical Classification |
|------|----------------------------|
| Application | Noun |
| Performs | Verb |
| Quickly | Adverb |
| Reliable | Adjective |

Syntax analysis is useful for applications that require grammatical understanding of text.

### Topic Modeling

Topic modeling identifies common themes across a collection of documents.

For example, an organization analyzing thousands of customer support tickets may identify recurring topics such as:

- Application performance.
- Authentication failures.
- Payment processing.
- Network connectivity.
- Database errors.

Topic modeling helps organizations discover common themes without manually reviewing every document.

Unlike sentiment analysis, which identifies emotional tone, topic modeling identifies recurring subjects across documents.

## 10. Pretrained Models vs Custom Models

Amazon Comprehend provides built-in machine learning models for common NLP requirements.

Organizations can also train custom models for specialized business requirements.

| Feature | Pretrained Models | Custom Models |
|---------|-------------------|---------------|
| Training Required | No | Yes |
| Primary Purpose | General-purpose text analysis | Business-specific text analysis |
| Training Dataset | Not required | Customer-provided training data |
| Entity Types | Predefined entity types | Customer-defined entity types |
| Classification | Built-in capabilities such as sentiment analysis | Customer-defined document categories |
| Typical Use Case | Customer review sentiment analysis | Classifying IT support incidents |

### Custom Classification

Custom classification enables organizations to classify documents into predefined business categories.

For example, an IT operations team could train a model to classify support tickets into the following categories.

| Category | Example Support Ticket |
|----------|------------------------|
| Performance | Application response time has increased. |
| Infrastructure | An EC2 instance is unreachable. |
| Database | Database connections are failing. |
| Security | Unauthorized login attempts were detected. |
| Network | Connectivity between application tiers is failing. |

Custom classification can help automate support ticket categorization and routing.

### Custom Entity Recognition

Custom entity recognition enables organizations to identify entities that are specific to their business or industry.

Examples include:

| Custom Entity Type | Example |
|--------------------|---------|
| APPLICATION_NAME | Payment Processing Service |
| INCIDENT_ID | INC-100234 |
| ENVIRONMENT | Production |
| ERROR_CODE | HTTP 503 |
| AWS_RESOURCE | EC2 instance |
| SERVICE_NAME | Authentication Service |

These entity types are illustrative and would need to be defined and supported by the custom model's training data.

### Custom Model Workflow

```mermaid
flowchart TD
    A[Labeled Training Data] --> B[Amazon S3]
    B --> C[Amazon Comprehend Model Training]
    C --> D[Custom Model]
    D --> E[Model Evaluation]

    E --> F[Real-Time Endpoint]
    E --> G[Asynchronous Analysis Job]

    F --> H[Application]
    G --> H
```

Custom models can be used for supported asynchronous jobs or deployed to endpoints for real-time inference.

## 11. Real-Time vs Batch Analysis

Amazon Comprehend supports both synchronous and asynchronous text analysis.

### Real-Time Analysis

Real-time analysis allows applications to submit text through an API and receive analysis results synchronously.

```mermaid
flowchart LR
    A[Application Text] --> B[Amazon Comprehend API]
    B --> C[Analysis Results]
    C --> D[Application]
```

### Common Use Cases

- Live customer support chat analysis.
- Incoming support ticket classification.
- Real-time PII detection.
- Immediate sentiment analysis.
- Language detection.

### Batch Analysis

Batch analysis allows organizations to process large collections of documents asynchronously.

Documents are typically stored in Amazon S3.

```mermaid
flowchart LR
    A[Document Collection] --> B[Amazon S3 Input]
    B --> C[Amazon Comprehend Batch Job]
    C --> D[Analysis Results]
    D --> E[Amazon S3 Output]
```

### Processing Workflow

1. Upload source documents to Amazon S3.
2. Create an asynchronous analysis job.
3. Configure the input and output S3 locations.
4. Provide the required IAM service role.
5. Amazon Comprehend processes the documents.
6. Analysis results are delivered to the configured output location.

### Comparison

| Feature | Real-Time Analysis | Asynchronous Batch Analysis |
|---------|--------------------|-----------------------------|
| Processing | Synchronous | Asynchronous |
| Input | Text or supported document input | Document collections stored in S3 |
| Output | API response | Amazon S3 |
| Amazon S3 Required | No for direct text analysis | Yes |
| Typical Use Case | Live customer support analysis | Historical customer feedback analysis |
| Custom Models | Supported through endpoints | Supported through analysis jobs |

Amazon Comprehend also provides synchronous `BatchDetect` APIs for analyzing multiple text inputs in a single API request. These are different from asynchronous S3-based analysis jobs.

## 12. Amazon Comprehend Medical

Amazon Comprehend Medical is a specialized natural language processing service designed to extract medical information from unstructured clinical text.

It enables healthcare organizations to process medical documents without developing custom medical NLP models.

### Information That Can Be Extracted

- Medical conditions.
- Symptoms.
- Medications.
- Dosages.
- Treatment details.
- Medical procedures.
- Anatomical references.
- Protected Health Information (PHI).
- Medical terminology.

### Common Use Cases

- Clinical note analysis.
- Electronic health record processing.
- Medical document classification workflows.
- Medication information extraction.
- Healthcare research.
- Clinical documentation workflows.

### Amazon Comprehend Medical Workflow

```mermaid
flowchart LR
    A[Clinical Notes and Medical Records] --> B[Amazon Comprehend Medical]
    B --> C[Medical Entity Extraction]
    C --> D[Structured Medical Information]
    D --> E[Healthcare Application]
```

Amazon Comprehend Medical also supports linking extracted medical information to supported medical ontologies, including ICD-10-CM, RxNorm, and SNOMED CT.

### Amazon Comprehend vs Amazon Comprehend Medical

| Feature | Amazon Comprehend | Amazon Comprehend Medical |
|---------|-------------------|---------------------------|
| Primary Purpose | General-purpose text analysis | Medical text analysis |
| Input | General business text | Supported clinical text |
| Entity Recognition | General entities | Medical entities |
| Sensitive Data Detection | PII | PHI |
| Sentiment Analysis | Supported | Not its primary capability |
| Typical Use Case | Customer feedback analysis | Extract medical conditions and medications |

Amazon Comprehend Medical is a HIPAA-eligible AWS service.

Healthcare organizations must still implement appropriate security controls, privacy practices, and applicable AWS Business Associate Agreement requirements.

The service supports medical information extraction but does not independently provide medical diagnoses or treatment decisions.

## 13. Common Use Cases

| Use Case | Description |
|----------|-------------|
| Customer Feedback Analysis | Identify customer satisfaction and dissatisfaction. |
| Customer Support | Analyze and prioritize incoming support requests. |
| IT Operations | Classify incidents and extract technical information. |
| Social Media Analysis | Identify sentiment and frequently discussed topics. |
| Document Classification | Categorize documents into business-specific groups. |
| Content Search | Extract entities and key phrases to improve indexing. |
| Data Privacy | Identify and redact supported sensitive information. |
| Healthcare | Extract medical information using Amazon Comprehend Medical. |
| Multilingual Applications | Identify the dominant language of incoming text. |

## 14. Real-World Example – Automated IT Support Ticket Processing

Consider an enterprise IT operations team that receives hundreds of support tickets every day.

Manually reviewing, categorizing, and assigning these tickets requires significant operational effort.

Amazon Comprehend can help automate ticket analysis and classification.

### Solution Architecture

```mermaid
flowchart TD
    A[Incoming IT Support Tickets] --> B[Amazon API Gateway]
    B --> C[AWS Lambda]

    C --> D[Amazon Comprehend]

    D --> E[Sentiment Analysis]
    D --> F[Custom Classification]
    D --> G[Custom Entity Recognition]
    D --> H[PII Detection]

    E --> I[Application Business Rules]
    F --> I
    G --> I
    H --> I

    I --> J[Amazon DynamoDB]
    I --> K{Priority Review Required?}

    K -->|Yes| L[Amazon SNS]
    K -->|No| M[Standard Support Queue]

    L --> N[IT Operations Team]
    M --> N
```

### AWS Services Used

| AWS Service | Responsibility |
|-------------|----------------|
| Amazon API Gateway | Provides an API for submitting support tickets. |
| AWS Lambda | Invokes analysis APIs and implements business logic. |
| Amazon Comprehend | Analyzes sentiment, entities, and document categories. |
| Amazon DynamoDB | Stores structured ticket analysis results. |
| Amazon SNS | Notifies the operations team when configured conditions are met. |
| Amazon CloudWatch | Monitors processing activity and application errors. |

### Example Support Ticket

```text
The production payment application is experiencing HTTP 503 errors.
Customers are unable to complete transactions.
This issue is extremely frustrating and requires immediate attention.
```

### Illustrative Application Output

```json
{
    "application": "Payment Application",
    "environment": "Production",
    "error_code": "HTTP 503",
    "category": "Application Availability",
    "sentiment": "NEGATIVE",
    "priority": "High"
}
```

The application name, environment, error code, and category could be extracted using appropriately trained custom models.

The priority is determined by application business rules using factors such as production impact, transaction failures, and detected sentiment.

This JSON represents illustrative application-processed output rather than a native Amazon Comprehend API response.

## 15. AWS Management Console Walkthrough

The lecture demonstrates real-time analysis using Amazon Comprehend's built-in models.

### Objective

Analyze a customer complaint to identify entities, key phrases, dominant language, PII, and sentiment.

### Step 1 – Open Amazon Comprehend

1. Sign in to the AWS Management Console.
2. Search for **Amazon Comprehend**.
3. Open the Amazon Comprehend console.
4. Navigate to **Real-time analysis**.
5. Select the built-in analysis model.

### Step 2 – Provide Sample Text

The lecture uses a fictional customer complaint similar to the following:

```text
Hi John, this is Tonio.

I am really disappointed with the new Zentrix 1X200 phone
I purchased.

The battery was advertised to last 14 hours, but it barely
makes it to two hours before dying.

This is frustrating and not what I expected at all.
```

### Step 3 – Analyze the Text

Select the option to analyze the supplied text.

Review the available analysis results.

### Step 4 – Review Entity Recognition

The lecture demonstrates recognition of entities such as:

| Entity | Detected Type |
|--------|---------------|
| John | PERSON |
| Tonio | PERSON |
| Zentrix 1X200 phone | COMMERCIAL_ITEM |
| 14 hours | QUANTITY |

The instructor observed confidence scores above 99% for the detected names and approximately 90% for the commercial item.

### Step 5 – Review Key Phrases

Review important phrases extracted from the customer complaint.

An example discussed in the lecture is:

- The new Zentrix 1X200 phone.

Other extracted phrases may relate to battery performance and the customer's experience.

### Step 6 – Review Language Detection

The dominant language is identified as English.

### Step 7 – Review PII Detection

Review the personally identifiable information detected within the sample text.

The lecture demonstrates detection of personal names.

### Step 8 – Review Sentiment Analysis

The instructor observed a negative sentiment confidence score of approximately 99%.

The result reflects the customer's dissatisfaction with the advertised and actual battery performance.

### Step 9 – Review Business Applications

The extracted information could be used to:

- Identify dissatisfied customers.
- Categorize product complaints.
- Identify recurring battery performance issues.
- Route complaints for further investigation.
- Improve customer support response times.

### Validation Checklist

- [ ] Amazon Comprehend console accessed.
- [ ] Real-time analysis performed.
- [ ] Entities reviewed.
- [ ] Key phrases reviewed.
- [ ] Dominant language reviewed.
- [ ] PII detection results reviewed.
- [ ] Sentiment analysis results reviewed.

### Cleanup

The built-in real-time analysis demonstration does not require deploying a custom inference endpoint.

If additional resources were created during experimentation, review and remove them when no longer required.

- Delete unused custom inference endpoints.
- Remove unnecessary custom models.
- Delete temporary S3 input and output files.
- Review associated AWS charges.

## 16. Common Amazon Comprehend APIs

| API Operation | Purpose |
|---------------|---------|
| `DetectEntities` | Identifies supported entities within text. |
| `DetectKeyPhrases` | Extracts important phrases. |
| `DetectSentiment` | Identifies overall sentiment. |
| `DetectDominantLanguage` | Identifies the dominant language. |
| `DetectPiiEntities` | Identifies supported PII entities. |
| `DetectSyntax` | Identifies grammatical components. |
| `DetectTargetedSentiment` | Identifies sentiment associated with specific entities. |
| `StartSentimentDetectionJob` | Starts asynchronous sentiment analysis. |
| `StartEntitiesDetectionJob` | Starts asynchronous entity recognition. |
| `StartPiiEntitiesDetectionJob` | Starts asynchronous PII detection or redaction. |
| `CreateDocumentClassifier` | Creates a custom document classification model. |
| `CreateEntityRecognizer` | Creates a custom entity recognition model. |
| `CreateEndpoint` | Creates an endpoint for supported custom real-time analysis. |
| `ClassifyDocument` | Classifies documents using a custom classifier. |

### Example – AWS CLI Sentiment Analysis

```bash
aws comprehend detect-sentiment \
    --text "The application keeps crashing and I am disappointed." \
    --language-code en \
    --region us-east-1
```

The AWS CLI must be configured with appropriate credentials and permissions, including `comprehend:DetectSentiment`.

The command returns the predicted sentiment and associated confidence scores.

## 17. Integration with Other AWS Services

| AWS Service | Integration Purpose |
|-------------|---------------------|
| Amazon S3 | Stores source documents and batch analysis results. |
| AWS Lambda | Invokes Comprehend APIs and processes analysis results. |
| Amazon API Gateway | Exposes text analysis capabilities through application APIs. |
| Amazon Transcribe | Converts audio into text before NLP analysis. |
| Amazon Textract | Extracts text and structured information from scanned documents. |
| Amazon Translate | Translates text between supported languages. |
| Amazon DynamoDB | Stores structured analysis results. |
| Amazon OpenSearch Service | Indexes extracted information for search. |
| Amazon SNS | Delivers notifications based on application-defined conditions. |
| AWS Step Functions | Orchestrates multi-step text processing workflows. |
| Amazon CloudWatch | Monitors processing activity and application errors. |

### Example – Customer Call Sentiment Analysis

```mermaid
flowchart LR
    A[Customer Call Recording] --> B[Amazon Transcribe]
    B --> C[Text Transcription]
    C --> D[Amazon Comprehend]
    D --> E[Sentiment and Entities]
    E --> F[Customer Support Application]
```

### Example – Intelligent Document Processing

```mermaid
flowchart LR
    A[Scanned Document] --> B[Amazon Textract]
    B --> C[Extracted Text]
    C --> D[Amazon Comprehend]
    D --> E[Entities and Key Phrases]
    E --> F[Business Application]
```

Each service performs a specialized responsibility within the overall processing workflow.

## 18. Amazon Comprehend vs Other AWS AI Services

| AWS Service | Primary Purpose | Input | Output |
|-------------|-----------------|-------|--------|
| Amazon Comprehend | Natural language processing | Text | Language insights |
| Amazon Comprehend Medical | Medical text analysis | Clinical text | Medical entities |
| Amazon Rekognition | Image and video analysis | Images and videos | Visual insights |
| Amazon Polly | Speech synthesis | Text | Audio |
| Amazon Transcribe | Speech recognition | Audio | Text |
| Amazon Translate | Language translation | Source-language text | Target-language text |
| Amazon Textract | Document understanding | Scanned documents | Text and structured data |
| Amazon Bedrock | Generative AI applications | Supported model inputs | Generated content |

### Amazon Comprehend vs Amazon Textract

| Feature | Amazon Comprehend | Amazon Textract |
|---------|-------------------|-----------------|
| Primary Purpose | Understand textual content. | Extract information from documents. |
| Sentiment Analysis | Supported | Not supported |
| Entity Recognition | Supported | Not its primary NLP capability |
| Handwriting Extraction | Not supported directly | Supported |
| Forms and Tables | Not its primary capability | Supported |
| Typical Use Case | Analyze customer complaints | Extract invoice information |

Amazon Textract extracts information from documents, while Amazon Comprehend analyzes the meaning of extracted text.

## 19. Security and Compliance Considerations

Text processed by Amazon Comprehend may contain sensitive personal, financial, medical, or business information.

### Recommended Security Controls

- Apply least-privilege IAM permissions.
- Encrypt source documents and analysis results.
- Use HTTPS for API communication.
- Restrict public access to S3 buckets.
- Configure appropriate IAM service roles for asynchronous jobs.
- Enable supported PII detection and redaction where required.
- Protect original unredacted documents.
- Implement appropriate data retention policies.
- Validate analysis results before making critical business decisions.
- Comply with applicable privacy and regulatory requirements.

## 20. Pricing Considerations

Amazon Comprehend pricing depends on the analysis capabilities used and the volume of text processed.

### Potential Cost Factors

| Capability | General Pricing Consideration |
|------------|-------------------------------|
| Built-in NLP APIs | Amount of text processed. |
| Batch Analysis | Applicable text processing usage. |
| Custom Model Training | Model training duration. |
| Custom Model Management | Applicable model management charges. |
| Real-Time Custom Endpoints | Provisioned inference capacity and endpoint duration. |
| Amazon Comprehend Medical | Applicable medical text processing usage. |

Additional charges may apply for integrated services such as Amazon S3, AWS Lambda, and DynamoDB.

### Cost Optimization Practices

- Use pretrained models when they satisfy business requirements.
- Avoid unnecessary duplicate text analysis.
- Select only the required analysis capabilities.
- Use asynchronous processing for suitable large-scale workloads.
- Delete unused custom inference endpoints.
- Monitor model training and inference costs.

## Key Points for the AWS Certification Exam

- Amazon Comprehend is a fully managed Natural Language Processing service.
- It extracts meaningful insights from unstructured text.
- Entity recognition identifies people, places, organizations, dates, and other supported entities.
- Key phrase extraction identifies significant phrases within text.
- Sentiment analysis identifies positive, negative, neutral, and mixed sentiment.
- Dominant language detection identifies the language of text.
- PII detection identifies supported personally identifiable information.
- Amazon Comprehend supports real-time and asynchronous batch analysis.
- Asynchronous analysis jobs integrate with Amazon S3.
- Custom classification enables business-specific document categorization.
- Custom entity recognition identifies business-specific entities.
- Custom models can use endpoints for supported real-time analysis.
- Amazon Comprehend Medical extracts medical information from clinical text.
- Amazon Comprehend Medical is HIPAA-eligible.
- Amazon Comprehend does not translate languages.
- Amazon Transcribe converts speech into text.
- Amazon Textract extracts information from scanned documents.
- Amazon Comprehend analyzes the meaning and sentiment of text.

## Best Practices

- Use built-in models for general-purpose text analysis.
- Train custom models for specialized business requirements.
- Use representative, high-quality training data.
- Configure confidence thresholds according to application requirements.
- Validate low-confidence predictions.
- Combine sentiment analysis with business rules for ticket prioritization.
- Use asynchronous processing for large document collections.
- Protect sensitive input text and analysis results.
- Apply least-privilege IAM permissions.
- Delete unused custom inference endpoints.
- Monitor API usage and associated costs.
- Implement human review for sensitive or high-impact decisions.

## References

- [Amazon Comprehend](https://aws.amazon.com/comprehend/)
- [Amazon Comprehend Developer Guide](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)
- [Amazon Comprehend API Reference](https://docs.aws.amazon.com/comprehend/latest/APIReference/Welcome.html)
- [Amazon Comprehend Custom Classification](https://docs.aws.amazon.com/comprehend/latest/dg/how-document-classification.html)
- [Amazon Comprehend Custom Entity Recognition](https://docs.aws.amazon.com/comprehend/latest/dg/custom-entity-recognition.html)
- [Amazon Comprehend Medical](https://aws.amazon.com/comprehend/medical/)
- [Amazon Comprehend Medical Developer Guide](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-welcome.html)
- [Amazon Comprehend Pricing](https://aws.amazon.com/comprehend/pricing/)
- [AWS HIPAA Eligible Services](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)
