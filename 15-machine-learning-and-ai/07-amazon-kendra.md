# Amazon Kendra

## 1. What is Amazon Kendra?

Amazon Kendra is a fully managed, machine learning-powered enterprise search service that enables organizations to discover relevant information across multiple data sources.

It uses Natural Language Processing (NLP) and deep learning to understand the meaning, context, and intent behind search queries rather than relying solely on keyword matching.

Amazon Kendra enables organizations to build intelligent search applications that retrieve relevant information from enterprise documents, knowledge bases, websites, and other supported data sources.

It can also provide information retrieval capabilities for generative AI applications using Retrieval-Augmented Generation (RAG).

### Key Benefits

- Provides intelligent, context-aware enterprise search.
- Supports natural language search queries.
- Understands semantic relationships between words.
- Retrieves relevant information from enterprise data sources.
- Supports multiple document formats and data source connectors.
- Supports document-level access controls.
- Integrates with generative AI applications.
- Reduces the effort required to build enterprise search solutions.

## 2. Traditional Search vs Intelligent Search

Traditional keyword-based search engines primarily retrieve documents containing words that match the search query.

Amazon Kendra uses machine learning to understand the meaning and context behind a query and retrieve relevant information, even when the exact search terms are not present in the source document.

| Feature | Traditional Keyword Search | Amazon Kendra |
|---------|----------------------------|---------------|
| Search Approach | Primarily keyword matching | Semantic and contextual search |
| Context Understanding | Limited in basic search implementations | Machine learning-powered understanding |
| Natural Language Queries | Often limited | Supported |
| Search Results | Matching documents | Relevant documents, passages, and supported answers |
| Enterprise Data Integration | May require custom development | Supported data source connectors |
| Generative AI Integration | Requires additional implementation | Supports RAG retrieval workflows |
| Infrastructure Management | Depends on implementation | Fully managed |

### Example

Consider an employee searching for the following information:

> How many vacation days am I entitled to?

An enterprise HR policy document may contain the following statement:

> Full-time employees receive 20 days of annual paid leave.

A basic keyword-based search may struggle because the document uses the term "annual paid leave" instead of "vacation days."

Amazon Kendra can understand the semantic relationship between these terms and retrieve the relevant information.

## 3. Semantic Search

Semantic search focuses on understanding the meaning and intent behind a search query.

Amazon Kendra uses natural language processing and deep learning to identify relevant information based on contextual and semantic similarity.

### Key Characteristics

- Understands natural language questions.
- Identifies relationships between words and concepts.
- Retrieves contextually relevant information.
- Reduces dependency on exact keyword matches.
- Ranks results according to relevance.

### Example – Understanding Context

Consider the following queries:

| Search Query | Intended Meaning |
|--------------|------------------|
| Address for the conference keynote | Physical location of the conference |
| Transcript of the keynote address | Written record of a speech |
| How do I address a customer complaint? | Instructions for handling a complaint |

The word "address" has different meanings depending on the context.

Amazon Kendra uses contextual information to improve the relevance of search results.

## 4. How Amazon Kendra Works

```mermaid
flowchart TD
    A[Enterprise Data Sources] --> B[Data Source Connectors]
    B --> C[Document Ingestion and Synchronization]
    C --> D[Amazon Kendra Index]

    E[User Search Query] --> F[Search Application]
    F --> D

    D --> G[Semantic Search and Relevance Ranking]
    G --> H[Relevant Documents and Passages]
    H --> F
    F --> I[User]
```

### Processing Workflow

1. Configure supported enterprise data sources.
2. Connect the data sources to an Amazon Kendra index.
3. Ingest, crawl, and synchronize documents.
4. Amazon Kendra indexes the document content and associated metadata.
5. A user submits a keyword or natural language query.
6. Amazon Kendra analyzes the meaning and context of the query.
7. Relevant documents and passages are retrieved and ranked.
8. The search application presents the results to the user.

## 5. Key Features of Amazon Kendra

| Feature | Description |
|---------|-------------|
| Semantic Search | Retrieves information based on meaning and contextual relevance. |
| Natural Language Search | Supports queries expressed using everyday language. |
| Intelligent Ranking | Ranks search results according to relevance. |
| Document Indexing | Creates searchable indexes from enterprise documents. |
| Data Source Connectors | Connects to supported enterprise content repositories. |
| Incremental Synchronization | Updates indexed content as supported source documents change. |
| Metadata Filtering | Filters search results using document attributes. |
| Access Control | Supports restricting results according to document access permissions. |
| FAQ Search | Retrieves relevant answers from configured frequently asked questions. |
| Relevance Tuning | Adjusts supported document attributes to improve search relevance. |
| Generative AI Retrieval | Retrieves relevant enterprise content for RAG applications. |

Feature availability depends on the selected index edition, connector, and API.

## 6. Types of Search Queries

Amazon Kendra supports different types of search queries.

### Factoid Questions

Factoid questions request short, factual answers.

| Query | Expected Result |
|-------|-----------------|
| Where is the nearest service center to Seattle? | Relevant service center location or address. |
| What is the company's annual vacation entitlement? | Number of vacation days specified in the HR policy. |
| What is the warranty period for the product? | Warranty duration from product documentation. |

### Descriptive Questions

Descriptive questions request detailed explanations or instructions.

| Query | Expected Result |
|-------|-----------------|
| How do I connect my smartphone to Wi-Fi? | Relevant instructions from product documentation. |
| How do I request access to a production environment? | Access request procedure from internal documentation. |
| How do I troubleshoot an unhealthy ALB target? | Relevant troubleshooting instructions from a knowledge base. |

### Keyword Queries

Users can search using keywords rather than complete sentences.

| Query | Expected Result |
|-------|-----------------|
| VPN connection failure | VPN troubleshooting documentation. |
| Employee benefits | HR benefits documentation. |
| Database connection timeout | Relevant database troubleshooting guides. |

### Contextual or Ambiguous Queries

Amazon Kendra uses semantic context to improve retrieval for queries containing ambiguous words.

For example:

> Address for the conference keynote.

Amazon Kendra may retrieve conference venue information rather than documents containing the text of a keynote speech.

The quality of the result depends on the indexed content and query context.

### Generative AI Queries

When integrated with a generative AI application, Amazon Kendra can retrieve relevant information for more complex requests.

For example:

> Summarize the battery warranty policy for Zentrix devices.

Amazon Kendra retrieves relevant warranty policy documents and passages.

A Large Language Model (LLM) can then use the retrieved information to generate a summarized response.

Amazon Kendra performs retrieval. The LLM performs response generation.

## 7. Amazon Kendra Index

An Amazon Kendra index is a searchable collection of documents and associated metadata.

Documents from different enterprise data sources can be ingested into an index to provide a unified search experience.

### Index Components

| Component | Description |
|-----------|-------------|
| Documents | Enterprise content available for searching. |
| Document Metadata | Attributes such as title, author, department, and creation date. |
| Data Sources | Repositories from which documents are ingested. |
| Access Control Information | Permissions associated with indexed documents. |
| Search Configuration | Settings that influence search behavior and relevance. |

### Example – Enterprise Knowledge Index

```mermaid
flowchart TD
    A[Amazon S3 Documents] --> E[Amazon Kendra Index]
    B[SharePoint Documents] --> E
    C[Confluence Knowledge Base] --> E
    D[Internal Websites] --> E

    E --> F[Enterprise Search Application]

    F --> G[IT Operations]
    F --> H[Human Resources]
    F --> I[Customer Support]
```

A centralized index enables employees to search across multiple repositories without manually accessing each source.

## 8. Amazon Kendra Data Source Connectors

Amazon Kendra provides connectors for ingesting information from supported enterprise data sources.

### Examples of Supported Data Sources

| Data Source | Example Content |
|-------------|-----------------|
| Amazon S3 | PDF documents, reports, and text files. |
| Microsoft SharePoint | Enterprise documents and internal knowledge bases. |
| Microsoft OneDrive | Organizational documents. |
| Atlassian Confluence | Technical documentation and knowledge articles. |
| Salesforce | Supported business and customer information. |
| ServiceNow | Supported knowledge articles and service management content. |
| Web Crawler | Content from configured websites. |
| Custom Data Sources | Documents ingested through supported APIs. |

Connector availability and capabilities vary by index edition and configuration.

### Data Synchronization

Amazon Kendra supports synchronizing content from configured data sources.

Depending on the connector, synchronization can:

- Ingest newly created documents.
- Update modified documents.
- Remove deleted documents from the index.
- Update document metadata.
- Synchronize supported access control information.

Synchronization can be initiated manually or configured to run on a schedule.

Search results reflect the indexed content, which may not immediately reflect changes made to the original data source.

## 9. Supported Document Types

Amazon Kendra supports various document formats for enterprise search.

Examples include:

- PDF documents.
- Microsoft Word documents.
- Microsoft PowerPoint presentations.
- HTML documents.
- Plain text files.
- Markdown documents.
- Other supported document formats.

Document format support depends on the ingestion method and index edition.

Scanned image-only documents may require text extraction using a service such as Amazon Textract before they can be effectively indexed.

## 10. Amazon Kendra Editions

Amazon Kendra provides three index editions designed for different enterprise search requirements.

| Edition | Primary Purpose | Production Suitable |
|---------|-----------------|---------------------|
| GenAI Enterprise Edition | Enterprise information retrieval optimized for generative AI and RAG applications. | Yes |
| Basic Enterprise Edition | Production-ready enterprise semantic search. | Yes |
| Basic Developer Edition | Development, experimentation, and proof-of-concept workloads. | No |

### GenAI Enterprise Edition

GenAI Enterprise Edition is designed for high-quality enterprise information retrieval and generative AI workloads.

It is particularly suitable for:

- Retrieval-Augmented Generation applications.
- Enterprise AI assistants.
- Intelligent knowledge retrieval.
- Production generative AI applications.
- Context-aware enterprise search.

### Basic Enterprise Edition

Basic Enterprise Edition is designed for production enterprise search workloads.

It is suitable for:

- Internal enterprise search applications.
- Employee knowledge portals.
- Customer support knowledge bases.
- Production document retrieval.

### Basic Developer Edition

Basic Developer Edition is intended for development and testing.

It is suitable for:

- Learning Amazon Kendra.
- Application development.
- Proof-of-concept implementations.
- Evaluating enterprise search capabilities.

Basic Developer Edition is not recommended for production workloads.

Edition-specific capacity, availability, supported features, and pricing should be reviewed before deployment.

## 11. Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation is an architectural approach that enhances the responses generated by Large Language Models using relevant information retrieved from external knowledge sources.

LLMs may not have access to an organization's proprietary, private, or recently updated information.

RAG addresses this limitation by retrieving relevant enterprise content and supplying it to the LLM as context when generating a response.

### Traditional LLM vs RAG

| Feature | Traditional LLM | LLM with RAG |
|---------|-----------------|--------------|
| Knowledge Source | Information learned during model training | Model knowledge and retrieved external information |
| Enterprise Data Access | Not inherently available | Available through configured retrieval workflows |
| Updated Information | Limited by model knowledge and available tools | Can use recently indexed information |
| Source References | Not inherently grounded in enterprise documents | Can reference retrieved source documents |
| Model Retraining | May be required for some knowledge customization approaches | Not required simply to supply retrieved information |
| Response Accuracy | Depends on model knowledge | Can improve factual grounding through relevant context |

RAG can reduce unsupported or inaccurate responses, but it does not eliminate hallucinations.

### RAG Architecture Using Amazon Kendra

```mermaid
flowchart TD
    A[Enterprise Documents] --> B[Amazon Kendra Index]

    C[User Question] --> D[Generative AI Application]

    D -->|Retrieve Relevant Information| B
    B -->|Relevant Document Passages| D

    D -->|Question and Retrieved Context| E[Amazon Bedrock Foundation Model]

    E --> F[Generated Response]
    F --> D
    D --> G[User]
```

### Processing Workflow

1. Enterprise documents are ingested into Amazon Kendra.
2. A user submits a question to a generative AI application.
3. The application queries the Amazon Kendra index.
4. Amazon Kendra retrieves relevant documents and passages.
5. The application combines the original question with retrieved information.
6. The combined context is provided to an LLM.
7. The LLM generates a response grounded in the supplied information.
8. The application returns the response and, where implemented, source references.

### Important Distinction

RAG does not modify the underlying LLM's trained parameters.

It provides relevant external information at inference time.

This allows organizations to update their enterprise knowledge sources without retraining the foundation model whenever business information changes.

## 12. Integration with Amazon Bedrock

Amazon Bedrock is a fully managed service for building generative AI applications using foundation models.

Amazon Kendra can provide enterprise information retrieval capabilities for applications built using Amazon Bedrock.

### Service Responsibilities

| AWS Service | Responsibility |
|-------------|----------------|
| Amazon Kendra | Indexes enterprise content and retrieves relevant information. |
| Amazon Bedrock | Provides foundation model inference and generates responses. |
| Amazon S3 | Stores enterprise documents. |
| AWS Lambda | Optionally orchestrates retrieval and generation workflows. |
| Amazon API Gateway | Optionally exposes application APIs. |
| AWS IAM | Controls access to AWS services and resources. |

Amazon Bedrock Knowledge Bases also supports integration with eligible Amazon Kendra GenAI Enterprise Edition indexes.

Alternatively, developers can implement custom RAG workflows by calling Kendra retrieval APIs and passing the retrieved context to an Amazon Bedrock foundation model.

## 13. Integration with Amazon Q Business

Amazon Q Business is a generative AI-powered assistant designed to help employees access enterprise information and perform supported business tasks.

Amazon Q Business can use supported Amazon Kendra indexes as part of its enterprise retrieval architecture.

| Feature | Amazon Kendra | Amazon Q Business |
|---------|---------------|-------------------|
| Primary Purpose | Intelligent enterprise search and retrieval | Enterprise generative AI assistant |
| Search Capabilities | Semantic document retrieval | Conversational access to enterprise information |
| Response Generation | Primarily retrieves existing information | Generates conversational responses |
| Typical User | Application developers and enterprise search teams | Enterprise employees |
| Example | Retrieve a relevant HR policy document | Answer an employee's question about HR policies |

Amazon Kendra provides the retrieval layer, while Amazon Q Business provides a broader conversational enterprise assistant experience.

Integration requirements depend on supported index editions and configurations.

## 14. Real-World Example – Enterprise Cloud Operations Knowledge Assistant

Consider an enterprise Cloud Operations team that maintains technical information across multiple repositories.

The information includes:

- AWS architecture documentation.
- Application deployment procedures.
- Incident management runbooks.
- Dynatrace troubleshooting guides.
- Infrastructure automation documentation.
- Disaster recovery procedures.
- Historical incident reports.
- Security and operational policies.

Engineers may spend significant time searching across different systems during troubleshooting activities.

Amazon Kendra can provide a centralized intelligent search capability, while Amazon Bedrock can generate responses using retrieved operational documentation.

### Solution Architecture

```mermaid
flowchart TD
    A[Architecture Documents in S3] --> E[Amazon Kendra GenAI Index]
    B[Confluence Runbooks] --> E
    C[SharePoint Operational Policies] --> E
    D[ServiceNow Knowledge Articles] --> E

    F[Cloud Operations Engineer] --> G[Knowledge Assistant]
    G --> H[Amazon API Gateway]
    H --> I[AWS Lambda]

    I -->|Retrieve Relevant Passages| E
    E -->|Search Results| I

    I -->|Question and Retrieved Context| J[Amazon Bedrock]

    J -->|Generated Response| I
    I --> H
    H --> G
    G --> F
```

### Example Queries

| Engineer Query | Expected Information |
|----------------|----------------------|
| How do I investigate unhealthy ALB targets? | Relevant load balancer troubleshooting procedures. |
| What is the procedure for restarting a production application? | Approved operational runbook. |
| How do I troubleshoot high CPU utilization in EC2? | Infrastructure troubleshooting documentation. |
| What is the database failover procedure? | Disaster recovery documentation. |
| Summarize the deployment rollback process. | A generated summary grounded in approved deployment procedures. |

### Processing Workflow

1. Enterprise operational documentation is ingested into Amazon Kendra.
2. A Cloud Operations engineer submits a natural language question.
3. The application validates the user's identity and access permissions.
4. AWS Lambda queries Amazon Kendra for relevant authorized content.
5. Amazon Kendra returns relevant document passages.
6. Lambda provides the question and retrieved context to Amazon Bedrock.
7. The foundation model generates a response using the supplied context.
8. The application returns the response and relevant source references.

### Benefits

- Reduced time spent searching for operational information.
- Improved access to enterprise knowledge.
- Faster access to incident troubleshooting procedures.
- Improved onboarding for new engineers.
- Consistent access to approved operational documentation.
- Reduced dependency on individual subject matter experts.

The assistant provides information and recommendations. It does not automatically execute production operations or infrastructure changes.

## 15. Document Access Control

Enterprise search applications must ensure that users can only retrieve information they are authorized to access.

Amazon Kendra supports document-level access control and user-context filtering for applicable index editions and data sources.

### Example

| Document | Authorized Users |
|----------|------------------|
| General IT Troubleshooting Guide | All IT employees |
| Production Database Runbook | Database administrators |
| Employee Compensation Policy | Authorized HR employees |
| Security Incident Investigation | Security operations team |

A properly configured enterprise search application should prevent unauthorized users from retrieving restricted documents.

### Access Control Workflow

```mermaid
flowchart TD
    A[Authenticated User] --> B[Search Application]
    B --> C[User Identity and Group Context]
    C --> D[Amazon Kendra Search]

    D --> E[Document Access Filtering]
    E --> F[Authorized Search Results]
    F --> G[User]
```

### Security Considerations

- Configure supported document access control lists.
- Synchronize access permissions from supported data sources.
- Authenticate users before processing search requests.
- Supply appropriate user or group context during retrieval.
- Apply authorization before passing retrieved content to an LLM.
- Validate access controls using different user roles.

Document-level security requires correct configuration. Creating a Kendra index does not automatically guarantee that every source document's permissions are enforced.

## 16. Common Amazon Kendra APIs

| API Operation | Purpose |
|---------------|---------|
| `CreateIndex` | Creates an Amazon Kendra index. |
| `DescribeIndex` | Retrieves index configuration and status. |
| `CreateDataSource` | Configures a data source for an index. |
| `StartDataSourceSyncJob` | Starts data source synchronization. |
| `BatchPutDocument` | Adds or updates documents directly in an index. |
| `BatchDeleteDocument` | Removes documents from an index. |
| `Query` | Retrieves ranked search results from supported indexes. |
| `Retrieve` | Retrieves relevant document passages for information retrieval and RAG workflows. |
| `CreateFaq` | Creates an FAQ resource for supported indexes. |
| `DeleteIndex` | Deletes an Amazon Kendra index. |

### Query vs Retrieve API

| Feature | Query API | Retrieve API |
|---------|-----------|--------------|
| Primary Purpose | Enterprise search experience | Relevant passage retrieval |
| Output | Ranked search results and supported answer types | Relevant document passages |
| Typical Use Case | Enterprise search portal | Generative AI and RAG application |

API support depends on the selected index edition.

## 17. Amazon Kendra vs Other AWS Services

| AWS Service | Primary Purpose | Example Use Case |
|-------------|-----------------|------------------|
| Amazon Kendra | Intelligent enterprise search | Search internal company documentation. |
| Amazon OpenSearch Service | Managed search and analytics | Log analytics, full-text search, and vector search. |
| Amazon Q Business | Enterprise generative AI assistant | Answer employee questions using enterprise data. |
| Amazon Bedrock | Generative AI application development | Build AI assistants using foundation models. |
| Amazon Comprehend | Natural language processing | Extract entities and sentiment from text. |
| Amazon Textract | Document information extraction | Extract text and tables from scanned documents. |
| Amazon S3 | Object storage | Store enterprise documents. |

### Amazon Kendra vs Amazon OpenSearch Service

| Feature | Amazon Kendra | Amazon OpenSearch Service |
|---------|---------------|---------------------------|
| Primary Focus | Intelligent enterprise information retrieval | Search and analytics platform |
| Semantic Search | Built-in enterprise semantic search capabilities | Supports semantic and vector search through appropriate configuration |
| Enterprise Connectors | Built-in supported enterprise data connectors | Integration depends on the ingestion architecture |
| Search Customization | Managed search capabilities and supported relevance settings | Extensive search and indexing customization |
| Log Analytics | Not its primary purpose | Common use case |
| RAG Support | Enterprise document retrieval | Vector, hybrid, and other retrieval approaches |
| Typical Use Case | Employee knowledge portal | Application log analytics or custom search platform |

Both services can support intelligent search and RAG architectures.

Amazon Kendra is particularly suitable when the requirement is managed enterprise document retrieval with supported data source integrations.

Amazon OpenSearch Service is suitable when greater control over indexing, search queries, analytics, and retrieval architecture is required.

## 18. Security Considerations

Amazon Kendra may index sensitive enterprise documents, operational procedures, financial information, and confidential business policies.

### Recommended Security Controls

- Apply least-privilege IAM permissions.
- Encrypt indexed data and source documents.
- Use HTTPS for API communication.
- Configure appropriate data source IAM roles.
- Implement document-level access controls.
- Authenticate users before allowing search requests.
- Restrict access to sensitive indexes.
- Monitor data source synchronization failures.
- Prevent unauthorized information from being included in LLM prompts.
- Validate generated responses against retrieved source documents.
- Treat retrieved document content as untrusted input in generative AI workflows.

## 19. Pricing Considerations

Amazon Kendra pricing depends on the selected index edition, provisioned capacity, and applicable data source synchronization usage.

### Potential Cost Factors

| Component | Pricing Consideration |
|-----------|-----------------------|
| Index Edition | Pricing varies according to the selected edition. |
| Base Index Capacity | Charges associated with the provisioned index. |
| Additional Storage Capacity | Additional document indexing capacity where supported. |
| Additional Query Capacity | Additional search request capacity where supported. |
| Data Source Synchronization | Applicable connector synchronization usage. |
| Integrated Services | Amazon S3, Lambda, Bedrock, and other service charges. |

Amazon Kendra indexes can incur charges while provisioned, even when no search queries are being submitted.

### Cost Optimization Practices

- Select the appropriate index edition.
- Avoid provisioning unnecessary indexes.
- Index only relevant enterprise content.
- Configure appropriate synchronization schedules.
- Monitor document and query capacity requirements.
- Delete unused development and proof-of-concept indexes.
- Monitor AWS billing and associated service usage.

For learning purposes, review the current pricing before creating an Amazon Kendra index.

## Key Points for the AWS Certification Exam

- Amazon Kendra is a fully managed intelligent enterprise search service.
- It uses natural language processing and deep learning.
- Semantic search understands meaning and context rather than relying only on exact keyword matching.
- Amazon Kendra supports factoid, descriptive, keyword, and natural language queries.
- It indexes documents from multiple supported enterprise data sources.
- Data source connectors simplify enterprise document ingestion.
- Amazon Kendra supports document metadata and applicable access control filtering.
- GenAI Enterprise Edition is optimized for generative AI information retrieval.
- Basic Enterprise Edition supports production enterprise search.
- Basic Developer Edition is intended for development and proof-of-concept workloads.
- Amazon Kendra can serve as a retrieval layer in RAG architectures.
- RAG supplies relevant external information to an LLM at inference time.
- Amazon Kendra retrieves relevant information, while an LLM generates responses.
- Amazon Kendra can integrate with Amazon Bedrock and Amazon Q Business.
- Amazon Kendra is designed for enterprise knowledge retrieval.
- Amazon OpenSearch Service supports broader search, analytics, and customizable retrieval workloads.

## Best Practices

- Select the appropriate index edition for the workload.
- Use supported connectors for enterprise data ingestion.
- Maintain accurate and up-to-date source documentation.
- Configure appropriate synchronization schedules.
- Use document metadata to improve search relevance.
- Implement document-level access controls.
- Validate search results using representative business queries.
- Evaluate retrieval quality before integrating with generative AI applications.
- Include source references in generated responses where possible.
- Validate generated responses before relying on them for critical decisions.
- Monitor index capacity and synchronization activity.
- Delete unused indexes to avoid unnecessary charges.

## References

- [Amazon Kendra](https://aws.amazon.com/kendra/)
- [Amazon Kendra Developer Guide](https://docs.aws.amazon.com/kendra/latest/dg/what-is-kendra.html)
- [Amazon