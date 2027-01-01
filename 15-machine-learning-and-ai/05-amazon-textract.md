# Amazon Textract

## 1. What is Amazon Textract?

Amazon Textract is a fully managed machine learning service that automatically extracts text, handwriting, and structured data from scanned documents.

Unlike traditional Optical Character Recognition (OCR) solutions, Amazon Textract goes beyond simple text recognition by understanding document layouts, forms, tables, and relationships between data elements.

It enables organizations to automate document processing without manually entering data or developing custom machine learning models.

### Key Benefits

- Automatically extracts printed and handwritten text.
- Identifies structured data within documents.
- Recognizes forms, tables, and key-value pairs.
- Reduces manual data entry.
- Automates document processing workflows.
- Extracts specific information using natural language queries.
- Integrates with other AWS services.
- Requires no underlying machine learning infrastructure management.

## 2. Traditional OCR vs Amazon Textract

Optical Character Recognition (OCR) is a technology that converts text within images and scanned documents into machine-readable text.

Amazon Textract extends traditional OCR capabilities by using machine learning to understand document structure and relationships between extracted information.

| Feature | Traditional OCR | Amazon Textract |
|---------|-----------------|-----------------|
| Printed Text Extraction | Supported | Supported |
| Handwriting Recognition | Depends on the OCR solution | Supported for applicable languages |
| Form Understanding | Typically requires additional processing | Supported |
| Table Extraction | Typically requires additional processing | Supported |
| Key-Value Pair Extraction | Typically requires custom logic | Supported |
| Document Layout Understanding | Limited in basic OCR solutions | Supported |
| Natural Language Queries | Not typically supported | Supported |
| Invoice and Receipt Processing | Requires additional processing | Specialized API |
| Identity Document Processing | Requires additional processing | Specialized API |

### Example – Document Understanding

Consider a scanned customer registration form containing the following information:

| Field | Value |
|-------|-------|
| Customer Name | John Smith |
| Customer ID | CUST-1001 |
| Account Type | Savings |
| Registration Date | January 1, 2027 |

A basic OCR solution may extract the individual words and values without preserving their relationships.

Amazon Textract can identify the relationship between each field and its corresponding value, allowing downstream applications to process the information as structured data.

## 3. How Amazon Textract Works

```mermaid
flowchart LR
    A[Scanned Documents] --> B[Amazon S3]
    B --> C[Amazon Textract]
    C --> D[Machine Learning Analysis]
    D --> E[Extracted Text]
    D --> F[Forms and Tables]
    D --> G[Structured Data]

    E --> H[Downstream Applications]
    F --> H
    G --> H
```

### Processing Workflow

1. A document is scanned or uploaded.
2. The document is stored in Amazon S3 or submitted directly through a supported API.
3. Amazon Textract analyzes the document using machine learning.
4. Printed text, handwriting, and document structures are identified.
5. Structured extraction results are returned.
6. Applications process, validate, or store the extracted information.

Amazon Textract can return information such as detected text, confidence scores, bounding boxes, page numbers, and relationships between document elements.

## 4. Key Features of Amazon Textract

| Feature | Description |
|---------|-------------|
| Text Extraction | Extracts printed and handwritten text from supported documents. |
| Form Extraction | Identifies form fields and corresponding values. |
| Table Extraction | Identifies rows, columns, cells, and supported table structures. |
| Queries | Extracts specific information by asking natural language questions. |
| Custom Queries | Uses trained adapters to improve query extraction for specialized documents. |
| Expense Processing | Extracts information from invoices and receipts. |
| Identity Document Processing | Extracts information from supported US identity documents. |
| Lending Workflow | Automates information extraction from mortgage loan document packages. |
| Layout Analysis | Identifies document elements such as headings, paragraphs, and lists. |
| Signature Detection | Identifies the presence and location of signatures. |

Signature detection identifies signatures within documents but does not verify their authenticity.

## 5. Amazon Textract APIs

Amazon Textract provides specialized APIs for different document processing requirements.

| API Operation | Purpose |
|---------------|---------|
| `DetectDocumentText` | Extracts printed and handwritten text. |
| `AnalyzeDocument` | Extracts structured information, including forms, tables, queries, signatures, and layout. |
| `AnalyzeExpense` | Extracts information from invoices and receipts. |
| `AnalyzeID` | Extracts information from supported US identity documents. |
| `StartLendingAnalysis` | Initiates asynchronous analysis of mortgage loan document packages. |
| `StartDocumentTextDetection` | Initiates asynchronous text extraction. |
| `StartDocumentAnalysis` | Initiates asynchronous structured document analysis. |
| `StartExpenseAnalysis` | Initiates asynchronous invoice and receipt processing. |

The appropriate API should be selected according to the document type and information extraction requirements.

## 6. Text Extraction – DetectDocumentText

The `DetectDocumentText` API extracts printed and handwritten text from supported documents.

It identifies text at the word and line levels.

### Common Use Cases

- Digitizing handwritten notes.
- Extracting text from scanned letters.
- Converting scanned documents into searchable content.
- Processing historical records.
- Digitizing paper-based documentation.

### Example

A scanned handwritten note contains:

```text
AWS Cloud Engineering

Complete IAM and Amazon S3 labs.
Review CloudWatch monitoring concepts.
```

Amazon Textract extracts the handwritten content into machine-readable text that can be processed by other applications.

Handwriting recognition accuracy depends on handwriting clarity, image quality, and supported languages.

## 7. Document Analysis – AnalyzeDocument

The `AnalyzeDocument` API extracts structured information from documents in addition to recognizing text.

### Supported Feature Types

| Feature Type | Description |
|--------------|-------------|
| `FORMS` | Extracts key-value pairs from forms. |
| `TABLES` | Extracts structured table information. |
| `QUERIES` | Extracts answers to specific questions. |
| `SIGNATURES` | Detects signatures within documents. |
| `LAYOUT` | Identifies document layout elements. |

### Form Extraction

Amazon Textract identifies relationships between form fields and their corresponding values.

For example:

| Key | Value |
|-----|-------|
| Employee Name | John Smith |
| Employee ID | EMP-1001 |
| Department | Cloud Engineering |
| Employment Type | Full-Time |

Applications can transform the extracted key-value relationships into structured JSON.

### Illustrative Application Output

```json
{
    "employee_name": "John Smith",
    "employee_id": "EMP-1001",
    "department": "Cloud Engineering",
    "employment_type": "Full-Time"
}
```

This is an example of application-processed output rather than the native Amazon Textract API response.

### Table Extraction

Amazon Textract can identify rows, columns, cells, and relationships within document tables.

Consider the following invoice table:

| Product | Quantity | Unit Price | Total |
|---------|----------|------------|-------|
| Laptop | 2 | $1,200 | $2,400 |
| Monitor | 2 | $300 | $600 |
| Keyboard | 2 | $50 | $100 |

Amazon Textract extracts the table structure, allowing downstream applications to process individual entries without manually reconstructing the table.

## 8. Amazon Textract Queries

Amazon Textract Queries enables applications to extract specific information from documents using natural language questions.

Instead of extracting and manually searching through all document content, applications can specify the information they require.

### Example – Employee Registration Form

| Query | Expected Answer |
|-------|-----------------|
| What is the employee name? | John Smith |
| What is the employee ID? | EMP-1001 |
| What is the department? | Cloud Engineering |
| What is the employment type? | Full-Time |

### Example API Query Configuration

```json
{
    "QueriesConfig": {
        "Queries": [
            {
                "Text": "What is the employee name?",
                "Alias": "EMPLOYEE_NAME"
            },
            {
                "Text": "What is the employee ID?",
                "Alias": "EMPLOYEE_ID"
            }
        ]
    }
}
```

Queries are used with the `QUERIES` feature type of the document analysis API.

### Custom Queries

Amazon Textract Custom Queries allows organizations to improve query extraction accuracy for business-specific document formats using trained adapters.

Examples include:

- Organization-specific insurance forms.
- Customized financial documents.
- Internal business application forms.
- Specialized industry documents.

Custom Queries is useful when standard query extraction does not provide sufficient accuracy for a particular document type.

## 9. Expense Processing – AnalyzeExpense

The `AnalyzeExpense` API provides specialized document processing capabilities for invoices and receipts.

It automatically identifies common financial information and line-item details.

### Information That Can Be Extracted

- Vendor name.
- Invoice number.
- Invoice date.
- Payment due date.
- Subtotal.
- Tax amount.
- Total amount.
- Product descriptions.
- Quantities.
- Unit prices.

### Example – Invoice Processing

| Field | Extracted Value |
|-------|-----------------|
| Vendor Name | ABC Technologies |
| Invoice Number | INV-2027-001 |
| Invoice Date | January 1, 2027 |
| Subtotal | $1,000 |
| Tax | $130 |
| Total | $1,130 |

### Common Use Cases

- Accounts payable automation.
- Employee expense reimbursement.
- Financial document processing.
- Invoice digitization.
- Receipt management.
- Accounting system integration.

Amazon Textract returns expense information through structured results, including summary fields and line-item groups.

## 10. Identity Document Processing – AnalyzeID

The `AnalyzeID` API extracts information from supported identity documents.

It is designed to process supported identity documents issued by the United States, including US driver's licenses and passports.

### Information That Can Be Extracted

- First name.
- Last name.
- Date of birth.
- Document number.
- Address.
- Expiration date.
- Document issue date.

### Common Use Cases

- Customer onboarding.
- Identity document digitization.
- Financial account opening.
- Application processing.
- Document-based registration workflows.

### Important Considerations

Amazon Textract extracts information from identity documents but does not independently guarantee:

- Document authenticity.
- Identity verification.
- Fraud detection.
- Identity document validity.

Additional verification services and business controls may be required for identity verification and regulatory compliance.

## 11. Lending Workflow – Analyze Lending

Amazon Textract provides specialized lending document processing capabilities for mortgage loan applications.

Mortgage applications frequently contain multiple documents with different formats and structures.

The lending workflow helps automate document classification and information extraction across supported loan packages.

### Example Mortgage Loan Documents

- Mortgage application forms.
- Bank statements.
- Pay statements.
- Tax documents.
- Employment verification documents.
- Other supported lending documents.

### Solution Workflow

```mermaid
flowchart TD
    A[Mortgage Loan Document Package] --> B[Amazon S3]
    B --> C[Amazon Textract Lending Analysis]

    C --> D[Document Classification]
    D --> E[Information Extraction]
    E --> F[Structured Lending Data]

    F --> G[Loan Processing Application]
    G --> H[Validation and Review]
    H --> I[Loan Processing Workflow]
```

### Key Benefits

- Reduces manual document classification.
- Automates information extraction.
- Improves document processing efficiency.
- Reduces repetitive data entry.
- Supports downstream mortgage processing applications.

### Lending API Operations

| API Operation | Purpose |
|---------------|---------|
| `StartLendingAnalysis` | Starts asynchronous lending document analysis. |
| `GetLendingAnalysis` | Retrieves detailed lending analysis results. |
| `GetLendingAnalysisSummary` | Retrieves summarized lending analysis results. |

Amazon Textract supports document processing within the lending workflow. It does not independently approve or reject mortgage applications.

## 12. Synchronous vs Asynchronous Processing

Amazon Textract supports synchronous and asynchronous document processing.

### Synchronous Processing

Synchronous operations return document analysis results directly in the API response.

Commonly used for individual images and supported single-page documents.

Examples include:

- `DetectDocumentText`
- `AnalyzeDocument`
- `AnalyzeExpense`
- `AnalyzeID`

### Asynchronous Processing

Asynchronous operations are designed for longer-running document processing tasks, including supported multi-page documents.

```mermaid
flowchart TD
    A[Multi-Page Document] --> B[Amazon S3]
    B --> C[Start Textract Job]
    C --> D[Amazon Textract]

    D --> E[Job Completion]
    E --> F[Amazon SNS]
    F --> G[Amazon SQS or AWS Lambda]

    G --> H[Retrieve Analysis Results]
    H --> I[Downstream Application]
```

### Processing Workflow

1. Upload the document to Amazon S3.
2. Initiate an asynchronous Textract operation.
3. Amazon Textract returns a job ID.
4. Amazon Textract processes the document.
5. A completion notification can be published to Amazon SNS.
6. An application retrieves the analysis results using the appropriate Get API.
7. Extracted information is processed or stored.

### Comparison

| Feature | Synchronous | Asynchronous |
|---------|-------------|--------------|
| Processing | Immediate API response | Background processing job |
| Typical Input | Individual images or single-page documents | Supported multi-page documents |
| Amazon S3 | Optional for supported direct inputs | Required for source documents |
| Output | Direct API response | Retrieved using job ID or configured output location |
| Completion Notification | Not required | Amazon SNS integration supported |
| Typical Use Case | Individual receipt processing | Large document processing workflows |

## 13. Supported Document Formats

Amazon Textract supports common document and image formats.

| Format | Description |
|--------|-------------|
| JPEG | Scanned images and photographs. |
| PNG | Image-based documents. |
| PDF | Portable Document Format files. |
| TIFF | Scanned document images. |

Supported formats, document sizes, page limits, and language capabilities depend on the selected API and processing mode.

## 14. Real-World Example – Automated Invoice Processing

Consider an organization that receives hundreds of supplier invoices every month.

Traditionally, employees manually review invoices and enter financial information into an accounting system.

Amazon Textract can automate much of this document processing workflow.

### Solution Architecture

```mermaid
flowchart TD
    A[Supplier Invoices] --> B[Amazon S3 Input Bucket]

    B -->|Object Created Event| C[AWS Lambda]
    C --> D[Amazon Textract AnalyzeExpense]

    D --> E[Extracted Invoice Data]
    E --> F[Validation and Business Rules]

    F --> G{Validation Successful?}

    G -->|Yes| H[Amazon DynamoDB]
    G -->|No| I[Manual Review]

    H --> J[Accounting Application]
    I --> J
```

### AWS Services Used

| AWS Service | Responsibility |
|-------------|----------------|
| Amazon S3 | Stores uploaded invoices. |
| AWS Lambda | Invokes Amazon Textract and processes extracted information. |
| Amazon Textract | Extracts invoice fields and line-item details. |
| Amazon DynamoDB | Stores structured invoice records. |
| Amazon CloudWatch | Monitors processing activity and errors. |
| AWS IAM | Controls access to documents and AWS APIs. |

### Processing Workflow

1. A supplier invoice is uploaded to Amazon S3.
2. An S3 event notification invokes a Lambda function.
3. Lambda calls the `AnalyzeExpense` API for a supported single-page invoice.
4. Amazon Textract extracts invoice information.
5. The application validates extracted fields and confidence scores.
6. Validated invoice records are stored in DynamoDB.
7. Documents requiring additional verification are routed for manual review.
8. The accounting application consumes the validated invoice data.

For multi-page invoices or larger document processing requirements, asynchronous expense analysis can be used instead.

### Benefits

- Reduced manual data entry.
- Faster invoice processing.
- Improved data consistency.
- Reduced operational overhead.
- Scalable document processing.
- Better integration with financial applications.

## 15. Amazon Textract Output Structure

Amazon Textract returns structured JSON containing information about detected document elements.

For general document analysis, these elements are represented as blocks.

### Common Block Types

| Block Type | Description |
|------------|-------------|
| `PAGE` | Represents a document page. |
| `LINE` | Represents a detected line of text. |
| `WORD` | Represents an individual word. |
| `KEY_VALUE_SET` | Represents form keys and values. |
| `TABLE` | Represents a detected table. |
| `CELL` | Represents an individual table cell. |
| `QUERY` | Represents a configured query. |
| `QUERY_RESULT` | Represents the extracted answer to a query. |
| `SIGNATURE` | Represents a detected signature. |
| `SELECTION_ELEMENT` | Represents a selection element such as a checkbox. |

### Additional Output Information

| Field | Description |
|-------|-------------|
| Confidence | Model confidence associated with the detected element. |
| Geometry | Position and dimensions of the detected element. |
| Relationships | Connections between related document elements. |
| Page | Page associated with the detected element. |
| Text | Extracted textual content, where applicable. |

Applications can use these relationships to reconstruct forms, tables, and other document structures.

Specialized APIs such as `AnalyzeExpense` and `AnalyzeID` provide additional domain-specific response structures.

## 16. Integration with AWS Services

| AWS Service | Integration Purpose |
|-------------|---------------------|
| Amazon S3 | Stores source documents and extracted results. |
| AWS Lambda | Initiates document analysis and processes results. |
| Amazon SNS | Provides completion notifications for supported asynchronous operations. |
| Amazon SQS | Queues document processing tasks and completion notifications. |
| AWS Step Functions | Orchestrates multi-step document processing workflows. |
| Amazon DynamoDB | Stores structured extracted information. |
| Amazon Comprehend | Analyzes extracted text for entities, sentiment, and other language insights. |
| Amazon OpenSearch Service | Indexes extracted document content for search. |
| Amazon Bedrock | Supports downstream generative AI applications using extracted content. |
| Amazon CloudWatch | Monitors application processing activity and errors. |
| AWS IAM | Controls access to Textract APIs and associated resources. |

## 17. Amazon Textract vs Amazon Rekognition

Both Amazon Textract and Amazon Rekognition can extract visible text, but they are designed for different use cases.

| Feature | Amazon Textract | Amazon Rekognition |
|---------|-----------------|--------------------|
| Primary Purpose | Document understanding | Image and video analysis |
| Printed Text Extraction | Supported | Supported |
| Handwriting Extraction | Supported for applicable languages | Not its primary capability |
| Form Extraction | Supported | Not supported as structured form extraction |
| Table Extraction | Supported | Not supported as structured table extraction |
| Key-Value Pair Extraction | Supported | Not its primary capability |
| Invoice Processing | Specialized API | No specialized invoice API |
| Object Detection | Not its primary capability | Supported |
| Facial Analysis | Not supported | Supported |
| Video Analysis | Not supported | Supported |
| Typical Use Case | Extract financial information from invoices | Identify vehicles and visible text in images |

### Service Selection Examples

| Requirement | Recommended Service |
|-------------|---------------------|
| Extract text from a scanned invoice | Amazon Textract |
| Extract rows and columns from a financial statement | Amazon Textract |
| Digitize handwritten notes | Amazon Textract |
| Extract a license plate number from a vehicle image | Amazon Rekognition |
| Identify objects within a photograph | Amazon Rekognition |
| Detect inappropriate visual content | Amazon Rekognition |

## 18. Security and Compliance Considerations

Documents processed by Amazon Textract may contain sensitive personal, financial, medical, or business information.

### Recommended Security Controls

- Apply least-privilege IAM permissions.
- Encrypt documents stored in Amazon S3.
- Use HTTPS for API communication.
- Restrict public access to document storage buckets.
- Protect extracted information and analysis results.
- Configure appropriate document retention policies.
- Restrict access to sensitive financial and identity documents.
- Validate extracted information before making critical business decisions.
- Implement human review for low-confidence results.
- Comply with applicable privacy and regulatory requirements.

Amazon Textract confidence scores indicate model confidence and do not guarantee extraction accuracy.

## 19. Pricing Considerations

Amazon Textract pricing is primarily based on the number of document pages processed and the API or analysis features used.

| Capability | General Pricing Consideration |
|------------|-------------------------------|
| Text Detection | Based on document pages processed. |
| Form Extraction | Based on pages analyzed using form extraction. |
| Table Extraction | Based on pages analyzed using table extraction. |
| Queries | Based on applicable query analysis usage. |
| Expense Analysis | Based on invoice and receipt pages processed. |
| Identity Analysis | Based on applicable identity document processing. |
| Lending Analysis | Based on applicable lending document processing. |

Additional charges may apply for integrated AWS services such as Amazon S3, AWS Lambda, Amazon SNS, Amazon SQS, and DynamoDB.

### Cost Optimization Practices

- Select the API that satisfies the document processing requirements.
- Avoid enabling unnecessary analysis features.
- Prevent duplicate document processing.
- Store and reuse extracted information.
- Monitor API usage and associated costs.
- Apply appropriate document retention policies.

## Key Points for the AWS Certification Exam

- Amazon Textract is a fully managed document processing service.
- It uses machine learning to extract printed and handwritten text.
- Amazon Textract goes beyond traditional OCR by understanding document structure.
- It can extract forms, tables, and key-value pairs.
- `DetectDocumentText` extracts printed and handwritten text.
- `AnalyzeDocument` extracts structured document information.
- Queries enable natural language-based information extraction.
- Custom Queries improves extraction for specialized document formats using adapters.
- `AnalyzeExpense` processes invoices and receipts.
- `AnalyzeID` processes supported US identity documents.
- `StartLendingAnalysis` initiates mortgage loan document package analysis.
- Amazon Textract supports synchronous and asynchronous processing.
- Asynchronous document processing integrates with Amazon S3 and Amazon SNS.
- Amazon Textract provides confidence scores for extracted information.
- Amazon Textract specializes in document understanding.
- Amazon Rekognition specializes in image and video analysis.
- Amazon Comprehend can analyze text extracted by Amazon Textract.

## Best Practices

- Use high-quality scanned documents to improve extraction accuracy.
- Select the appropriate API for the document type.
- Use Queries when only specific information is required.
- Use asynchronous processing for supported multi-page documents.
- Use specialized APIs for invoices, receipts, identity documents, and lending packages.
- Validate extracted information using business rules.
- Implement manual review for low-confidence or sensitive results.
- Protect source documents and extracted information.
- Apply least-privilege IAM permissions.
- Prevent duplicate document processing.
- Monitor processing failures and associated costs.

## References

- [Amazon Textract](https://aws.amazon.com/textract/)
- [Amazon Textract Developer Guide](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
- [Amazon Textract API Reference](https://docs.aws.amazon.com/textract/latest/dg/API_Reference.html)
- [Amazon Textract Queries](https://docs.aws.amazon.com/textract/latest/dg/queryresponse.html)
- [Amazon Textract Custom Queries](https://aws.amazon.com/textract/custom-queries/)
- [Amazon Textract Asynchronous Operations](https://docs.aws.amazon.com/textract/latest/dg/async.html)
- [Amazon Textract Pricing](https://aws.amazon.com/textract/pricing/)
