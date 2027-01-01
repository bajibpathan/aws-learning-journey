# Amazon SageMaker AI

## 1. What is Amazon SageMaker AI?

Amazon SageMaker AI is a fully managed machine learning service that enables data scientists, machine learning engineers, and developers to build, train, evaluate, deploy, and monitor machine learning models at scale.

Unlike AWS AI services such as Amazon Rekognition, Amazon Comprehend, and Amazon Textract, which provide pre-trained models for specific use cases, Amazon SageMaker AI enables organizations to develop and customize machine learning models using their own datasets and business requirements.

AWS manages the underlying machine learning infrastructure, allowing organizations to focus on data preparation, model development, training, deployment, and optimization.

### Key Benefits

- Build custom machine learning models.
- Train models using organization-specific datasets.
- Use built-in machine learning algorithms.
- Bring custom algorithms and machine learning frameworks.
- Access pre-trained models through SageMaker JumpStart.
- Perform distributed model training.
- Deploy models for real-time and batch inference.
- Monitor model performance and data quality.
- Automate machine learning workflows.
- Scale machine learning infrastructure according to workload requirements.
- Reduce infrastructure management overhead.

## 2. Pre-Trained AI Services vs Amazon SageMaker AI

AWS provides several AI services designed to address specific business requirements without requiring organizations to train their own machine learning models.

Amazon SageMaker AI provides greater flexibility when organizations need customized machine learning solutions.

| Feature | AWS Pre-Trained AI Services | Amazon SageMaker AI |
|---------|-----------------------------|---------------------|
| Model Development | Pre-trained models provided by AWS | Custom or pre-trained models |
| Training Required | Generally not required for standard capabilities | Depends on the selected model and use case |
| Customization | Service-specific customization | Extensive customization |
| Training Data | Generally not required for standard capabilities | Organization-specific datasets where applicable |
| Infrastructure Management | Fully managed | Fully managed infrastructure |
| Machine Learning Expertise | Minimal for standard capabilities | Generally requires ML expertise |
| Model Evaluation | Primarily managed by AWS | Customer responsibility |
| Model Monitoring | Service-specific | Configurable model monitoring |
| Example | Detect objects using Rekognition | Train a custom product recommendation model |

Some pre-trained AWS AI services also support custom models. However, SageMaker AI provides a broader platform for developing and managing the complete machine learning lifecycle.

## 3. Machine Learning Lifecycle

Building a machine learning model involves several stages, from collecting raw data to deploying and continuously monitoring the trained model.

```mermaid
flowchart TD
    A[Define Business Problem] --> B[Collect Data]
    B --> C[Clean Data]
    C --> D[Prepare and Transform Data]
    D --> E[Train Model]
    E --> F[Evaluate Model]
    F --> G{Meets Requirements?}
    G -->|No| H[Improve Data or Model]
    H --> E
    G -->|Yes| I[Deploy Model]
    I --> J[Perform Inference]
    J --> K[Monitor Model Performance]
    K --> L{Retraining Required?}
    L -->|Yes| B
    L -->|No| J
```

### Machine Learning Lifecycle Stages

| Stage | Description |
|-------|-------------|
| Business Problem Definition | Identify the problem the model must solve. |
| Data Collection | Gather relevant historical and current data. |
| Data Cleaning | Remove errors, duplicates, and inconsistencies. |
| Data Preparation | Transform raw data into a suitable format for training. |
| Model Training | Enable the model to learn patterns from training data. |
| Model Evaluation | Measure model performance using appropriate metrics. |
| Model Deployment | Make the trained model available to applications. |
| Inference | Use the trained model to generate predictions. |
| Model Monitoring | Monitor data quality, model quality, and operational performance. |
| Model Retraining | Update the model when performance or business requirements change. |

Machine learning is an iterative process rather than a one-time deployment activity.

## 4. Key Components of Amazon SageMaker AI

| Component | Purpose |
|-----------|---------|
| SageMaker Studio | Integrated development environment for machine learning workflows. |
| SageMaker Processing | Runs data processing, transformation, and model evaluation jobs. |
| SageMaker Training | Provides managed infrastructure for model training. |
| SageMaker JumpStart | Provides access to pre-trained models and machine learning solutions. |
| SageMaker Automatic Model Tuning | Searches for suitable model hyperparameters. |
| SageMaker Feature Store | Stores, manages, and shares machine learning features. |
| SageMaker Model Registry | Catalogs model versions and manages model approval status. |
| SageMaker Endpoints | Hosts deployed models for supported inference workloads. |
| SageMaker Batch Transform | Performs offline inference against large datasets. |
| SageMaker Model Monitor | Monitors supported data and model quality characteristics. |
| SageMaker Clarify | Helps evaluate model bias and explain model predictions. |
| SageMaker Pipelines | Automates machine learning workflows. |

## 5. Data Collection

Data collection is the process of gathering information required to train a machine learning model.

The quality and relevance of the collected data directly influence model performance.

### Common Data Sources

- Application databases.
- Transaction history.
- Customer purchase history.
- Application logs.
- Customer feedback.
- Point-of-sale systems.
- IoT devices.
- Enterprise data warehouses.
- Historical business records.

### AWS Data Collection Architecture

```mermaid
flowchart LR
    A[Application Database] --> E[Amazon S3]
    B[Point-of-Sale System] --> E
    C[Transaction History] --> E
    D[Customer Feedback] --> E
    E --> F[SageMaker Processing]
    F --> G[Prepared Training Dataset]
```

Amazon S3 is commonly used as the storage layer for machine learning datasets and model artifacts.

Other AWS services, such as AWS Glue, Amazon Kinesis, and AWS Database Migration Service, can be used where appropriate to collect and transform data.

## 6. Data Cleaning

Data cleaning involves identifying and correcting inconsistencies, errors, and missing information within a dataset.

Poor-quality data can negatively affect the accuracy and reliability of machine learning models.

### Common Data Cleaning Activities

- Remove duplicate records.
- Handle missing values.
- Standardize naming conventions.
- Correct invalid values.
- Normalize date and time formats.
- Identify inconsistent records.
- Remove irrelevant information.
- Handle outliers appropriately.

### Example – Product Name Standardization

| Original Value | Standardized Value |
|----------------|--------------------|
| Latte | latte |
| LATTE | latte |
| latte | latte |
| Caramel Latte | caramel_latte |
| caramel latte | caramel_latte |
| Banana Bread | banana_bread |

Standardization prevents the model from unnecessarily treating equivalent product names as different products.

## 7. Data Preparation and Feature Engineering

Data preparation transforms raw data into a format suitable for machine learning.

Feature engineering is the process of selecting, creating, or transforming input variables that help a model learn relevant patterns.

A feature represents an individual measurable attribute used by a machine learning model.

### Example – Coffee Shop Recommendation Features

| Feature | Description |
|---------|-------------|
| Customer ID | Identifies a customer using an appropriate internal identifier. |
| Product ID | Identifies the purchased product. |
| Product Category | Coffee, tea, pastry, or food. |
| Drink Size | Small, medium, or large. |
| Purchase Frequency | Number of purchases within a defined period. |
| Time of Day | Morning, afternoon, or evening. |
| Day of Week | Day on which the purchase occurred. |
| Order Value | Total transaction amount. |
| Purchase History | Historical customer product preferences. |

### Data Transformation Examples

| Raw Data | Transformed Feature |
|----------|---------------------|
| 08:30 AM | Morning |
| 02:15 PM | Afternoon |
| Croissant | Pastry |
| Banana Bread | Bakery |
| Large Latte | Product: Latte, Size: Large |
| 15 historical purchases | Purchase frequency: 15 |

Feature engineering helps the model identify meaningful relationships between customer behavior and product preferences.

## 8. Training, Validation, and Test Datasets

Machine learning datasets are commonly divided into separate subsets.

| Dataset | Purpose |
|---------|---------|
| Training Dataset | Used by the algorithm to learn patterns. |
| Validation Dataset | Used to evaluate model configurations and tune hyperparameters. |
| Test Dataset | Used to measure final model performance against unseen data. |

### Illustrative Dataset Split

| Dataset | Percentage | Records |
|---------|------------|---------|
| Training | 70% | 70,000 |
| Validation | 15% | 15,000 |
| Testing | 15% | 15,000 |
| Total | 100% | 100,000 |

The appropriate dataset split depends on the machine learning problem and available data.

For recommendation systems based on historical transactions, a chronological split may be more appropriate than a random split because it helps evaluate predictions against future customer behavior.

Test data should not be used during model training or hyperparameter tuning.

## 9. Model Training

Model training is the process through which a machine learning algorithm learns patterns and relationships from training data.

Amazon SageMaker AI provides managed training infrastructure, eliminating the need to manually provision and maintain dedicated training servers.

### Supported Training Approaches

| Approach | Description |
|----------|-------------|
| Built-In Algorithms | Use machine learning algorithms provided by AWS. |
| Bring Your Own Algorithm | Develop and provide a custom machine learning algorithm. |
| Pre-Trained Models | Use an existing model for inference or further customization. |
| Fine-Tuning | Adapt a compatible pre-trained model using task-specific data. |
| Distributed Training | Distribute supported training workloads across multiple compute resources. |

### Common Machine Learning Frameworks

Amazon SageMaker AI supports popular machine learning frameworks, including:

- TensorFlow.
- PyTorch.
- Scikit-learn.
- XGBoost.
- Hugging Face frameworks.

Developers can also provide custom container images through Amazon Elastic Container Registry (ECR).

### Managed Training Workflow

```mermaid
flowchart TD
    A[Training Dataset in S3] --> D[SageMaker Training Job]
    B[ML Algorithm or Container Image] --> D
    C[Hyperparameters and Compute Configuration] --> D

    D --> E[Managed CPU or GPU Instances]
    E --> F[Model Training]
    F --> G[Trained Model Artifacts]
    G --> H[Amazon S3]

    D --> I[Amazon CloudWatch]
```

### Training Job Responsibilities

The customer defines:

- Training dataset.
- Machine learning algorithm.
- Hyperparameters.
- Compute instance type.
- Number of training instances.
- Output location.
- Training execution role.

Amazon SageMaker AI provisions and manages the configured training infrastructure, executes the training job, and stores the resulting model artifacts in the configured output location.

Training infrastructure is released after the training job finishes.

## 10. Built-In Machine Learning Algorithms

Amazon SageMaker AI provides built-in algorithms for various machine learning problems.

| Algorithm | Example Use Case |
|-----------|------------------|
| XGBoost | Classification and regression. |
| Linear Learner | Classification and numerical predictions. |
| K-Means | Grouping similar customers or products. |
| Factorization Machines | Recommendation systems and sparse data predictions. |
| Random Cut Forest | Anomaly detection. |
| Principal Component Analysis (PCA) | Dimensionality reduction. |
| DeepAR | Time-series forecasting. |

### Example Algorithm Selection

| Business Requirement | Potential Algorithm |
|----------------------|---------------------|
| Recommend products to customers | Factorization Machines or collaborative filtering |
| Predict future coffee sales | Time-series forecasting |
| Identify unusual transactions | Anomaly detection |
| Group customers by purchasing behavior | K-Means clustering |
| Predict customer churn | Classification algorithms |

Algorithm selection depends on the business problem, available data, performance requirements, and evaluation results.

## 11. SageMaker JumpStart

SageMaker JumpStart provides access to pre-trained machine learning models, foundation models, and machine learning solution templates.

It enables developers to accelerate machine learning development without necessarily training a model from scratch.

### Key Capabilities

- Discover available pre-trained models.
- Deploy supported models for inference.
- Fine-tune compatible models using custom datasets.
- Access machine learning solution examples.
- Experiment with different model architectures.
- Reduce initial model development effort.

### Training from Scratch vs Fine-Tuning

| Feature | Training from Scratch | Fine-Tuning |
|---------|-----------------------|-------------|
| Starting Point | Untrained model | Existing pre-trained model |
| Data Requirements | Often substantial | Often lower |
| Compute Requirements | Generally higher | Generally lower |
| Training Time | Typically longer | Typically shorter |
| Customization | Extensive | Adapts existing model capabilities |
| Cost | Potentially higher | Potentially lower |

A pre-trained model should be selected based on its suitability for the intended business problem.

Not every JumpStart model is designed for recommendation systems or supports fine-tuning.

## 12. Hyperparameter Tuning

Hyperparameters are configuration values that influence how a machine learning model is trained.

Unlike model parameters, which are learned during training, hyperparameters are configured before or during the training process.

### Examples

| Hyperparameter | Purpose |
|----------------|---------|
| Learning Rate | Controls the size of model parameter updates. |
| Batch Size | Defines how many training examples are processed together. |
| Epochs | Defines how many times the model processes the training dataset. |
| Maximum Tree Depth | Controls the complexity of applicable tree-based models. |
| Regularization | Helps control model complexity and reduce overfitting. |

SageMaker Automatic Model Tuning can run multiple training jobs with different hyperparameter combinations and identify configurations that optimize a selected evaluation metric.

```mermaid
flowchart TD
    A[Hyperparameter Tuning Job] --> B[Training Job 1]
    A --> C[Training Job 2]
    A --> D[Training Job 3]

    B --> E[Evaluation Metric]
    C --> E
    D --> E

    E --> F[Best Observed Model Configuration]
```

Automatic model tuning can improve model performance but also increases training resource consumption and associated costs.

## 13. Model Evaluation

Model evaluation measures how effectively a trained machine learning model performs against defined requirements.

The model should be evaluated using data that was not used to train it.

### Common Evaluation Metrics

| Metric | Purpose |
|--------|---------|
| Accuracy | Percentage of correct predictions in classification problems. |
| Precision | Proportion of predicted positive results that are correct. |
| Recall | Proportion of actual positive results correctly identified. |
| F1 Score | Harmonic mean of precision and recall. |
| Mean Absolute Error (MAE) | Average absolute prediction error. |
| Root Mean Squared Error (RMSE) | Measures prediction error with greater emphasis on larger errors. |
| Precision@K | Proportion of the top K recommendations that are relevant. |
| Recall@K | Proportion of relevant items retrieved within the top K recommendations. |
| NDCG@K | Measures recommendation ranking quality. |

### Recommendation Model Evaluation

For a product recommendation system, the evaluation should focus on whether the model recommends relevant products and ranks them appropriately.

Business performance can also be evaluated after deployment using metrics such as:

- Recommendation click-through rate.
- Recommendation conversion rate.
- Average order value.
- Customer satisfaction.
- Revenue generated through recommendations.

Technical model quality and business outcomes are related but should be measured separately.

## 14. Model Deployment and Inference

After a model has been trained and evaluated, it can be deployed to make predictions against new input data.

### What is Inference?

Inference is the process of using a trained machine learning model to generate predictions or recommendations from new input data.

| Training | Inference |
|----------|-----------|
| Learns patterns from historical data. | Applies learned patterns to new data. |
| Updates model parameters. | Normally uses existing model parameters. |
| Produces trained model artifacts. | Produces predictions or recommendations. |
| Often requires substantial compute resources. | Resource requirements depend on the model and workload. |

### SageMaker Model Deployment Workflow

```mermaid
flowchart LR
    A[Trained Model Artifacts in S3] --> B[SageMaker Model]
    C[Inference Container] --> B
    B --> D[Endpoint Configuration]
    D --> E[SageMaker Endpoint]
    F[Application] -->|Inference Request| E
    E -->|Prediction| F
```

### Deployment Components

| Component | Description |
|-----------|-------------|
| Model Artifacts | Files containing the trained model. |
| Inference Container | Runtime environment used to load and execute the model. |
| SageMaker Model | Defines model artifacts, container configuration, and execution role. |
| Endpoint Configuration | Defines supported inference infrastructure and deployment settings. |
| SageMaker Endpoint | Hosts the deployed model for inference requests. |

Applications can invoke the endpoint using the SageMaker Runtime API.

## 15. SageMaker Inference Options

Amazon SageMaker AI supports different inference options depending on latency, traffic patterns, payload size, and processing requirements.

| Inference Option | Description | Suitable Use Case |
|------------------|-------------|-------------------|
| Real-Time Inference | Provides persistent endpoints for low-latency predictions. | Live product recommendations and fraud detection. |
| Serverless Inference | Automatically provisions inference compute resources for supported workloads. | Intermittent or unpredictable traffic. |
| Asynchronous Inference | Queues inference requests for processing without requiring an immediate response. | Large payloads and long-running inference requests. |
| Batch Transform | Processes datasets offline without maintaining a persistent inference endpoint. | Overnight predictions and bulk recommendations. |

### Real-Time Inference

Suitable for applications that require immediate predictions.

Examples:

- Product recommendations during checkout.
- Real-time fraud detection.
- Interactive application predictions.

### Serverless Inference

Suitable for supported models and applications with intermittent or unpredictable traffic.

Compute resources can scale down when there are no requests, although cold starts may introduce additional latency.

### Asynchronous Inference

Suitable for inference requests that require longer processing times or larger payloads.

Requests are queued and processed asynchronously, with results stored in Amazon S3.

### Batch Transform

Suitable for generating predictions against large datasets when immediate responses are not required.

For example, a retailer could generate personalized product recommendations for all customers overnight.

Batch Transform does not require a persistent real-time inference endpoint.

## 16. Model Monitoring and Retraining

Machine learning models may become less effective over time as customer behavior, business conditions, and input data change.

SageMaker Model Monitor provides monitoring capabilities for supported model deployments.

### Monitoring Categories

| Monitoring Category | Purpose |
|---------------------|---------|
| Data Quality | Detects changes in input data characteristics. |
| Model Quality | Evaluates prediction quality against available ground-truth data. |
| Bias Drift | Detects changes in supported model bias measurements. |
| Feature Attribution Drift | Detects changes in the influence of model input features. |
| Operational Performance | Monitors endpoint latency, errors, and resource utilization through operational metrics. |

### Data Drift vs Concept Drift

| Drift Type | Description | Example |
|------------|-------------|---------|
| Data Drift | Changes in the statistical characteristics of input data. | Customers increasingly purchase iced coffee instead of hot coffee. |
| Concept Drift | Changes in the relationship between input data and expected predictions. | Historical product pairings no longer reflect current customer preferences. |

### Model Retraining Workflow

```mermaid
flowchart TD
    A[Deployed Model] --> B[Collect Inference Data]
    B --> C[Monitor Model and Data Quality]
    C --> D{Performance Degradation?}

    D -->|No| A
    D -->|Yes| E[Collect Updated Training Data]

    E --> F[Retrain Model]
    F --> G[Evaluate New Model]
    G --> H{Approved?}

    H -->|Yes| I[Deploy Updated Model]
    H -->|No| J[Investigate and Improve Model]

    J --> F
    I --> A
```

Model Monitor can help detect issues, but retraining and redeployment require separately configured workflows.

Ground-truth information is required for many model quality evaluations.

## 17. SageMaker Pipelines and MLOps

Machine Learning Operations (MLOps) combines machine learning, software engineering, and operational practices to manage machine learning systems reliably throughout their lifecycle.

SageMaker Pipelines enables organizations to automate machine learning workflows.

### Example ML Pipeline

```mermaid
flowchart LR
    A[Data Processing] --> B[Model Training]
    B --> C[Model Evaluation]
    C --> D{Quality Threshold Met?}
    D -->|Yes| E[Model Registry]
    D -->|No| F[Reject Model]
    E --> G[Model Approval]
    G --> H[Deployment Workflow]
    H --> I[Production Endpoint]
```

### SageMaker Model Registry

SageMaker Model Registry enables organizations to:

- Catalog trained models.
- Maintain model versions.
- Record model evaluation information.
- Manage model approval status.
- Track model lineage and associated metadata.
- Integrate model approval with deployment workflows.

Registering or approving a model does not automatically deploy it unless an appropriate deployment workflow is configured.

### Benefits of MLOps

- Repeatable model training.
- Consistent model evaluation.
- Automated machine learning workflows.
- Improved model governance.
- Controlled production deployments.
- Simplified model version management.
- Continuous monitoring and improvement.

## 18. Real-World Example – Ritual Roast Personalized Recommendation System

Ritual Roast operates a chain of physical coffee shops and an online ordering application.

The organization wants to increase sales and improve customer satisfaction by recommending personalized drinks, food items, and product pairings.

Amazon SageMaker AI can be used to develop a custom machine learning recommendation system based on historical customer purchasing behavior.

### Business Requirements

- Recommend products based on customer purchase history.
- Recommend complementary food and drink combinations.
- Provide personalized recommendations through the mobile application.
- Support recommendations through physical point-of-sale systems.
- Generate recommendations in real time.
- Continuously improve recommendations using new transaction data.

### Solution Architecture

```mermaid
flowchart TD
    A[Physical Coffee Shop POS] --> C[Data Ingestion]
    B[Online Ordering Application] --> C

    C --> D[Amazon S3 Raw Data]
    D --> E[SageMaker Processing]
    E --> F[Amazon S3 Prepared Dataset]

    F --> G[SageMaker Training Job]
    G --> H[Model Evaluation]
    H --> I[SageMaker Model Registry]
    I --> J[Model Approval and Deployment]
    J --> K[SageMaker Real-Time Endpoint]

    L[Mobile Application] --> M[Amazon API Gateway]
    N[Point-of-Sale Application] --> M

    M --> O[AWS Lambda]
    O --> K
    K --> O
    O --> M

    K --> P[SageMaker Model Monitor]
    K --> Q[Amazon CloudWatch]

    P --> R[Retraining Workflow]
    R --> E
```

### AWS Services Used

| AWS Service | Responsibility |
|-------------|----------------|
| Amazon S3 | Stores historical datasets, prepared data, and model artifacts. |
| SageMaker Processing | Cleans and transforms transaction data. |
| SageMaker Training | Trains the recommendation model. |
| SageMaker Model Registry | Manages trained model versions and approval status. |
| SageMaker Endpoint | Provides real-time recommendations. |
| Amazon API Gateway | Exposes the recommendation API. |
| AWS Lambda | Validates requests and invokes the model endpoint. |
| SageMaker Model Monitor | Monitors supported model and data quality characteristics. |
| SageMaker Pipelines | Automates configured machine learning workflows. |
| Amazon CloudWatch | Monitors operational metrics and application logs. |
| AWS IAM | Controls access to AWS resources. |

## 19. Ritual Roast – Machine Learning Implementation Workflow

### Stage 1 – Collect Historical Data

Collect transaction information from:

- Physical coffee shop point-of-sale systems.
- Mobile ordering application.
- Online ordering application.
- Customer loyalty program.
- Historical purchase records.

Store the collected data in Amazon S3.

### Illustrative Raw Dataset

| Customer ID | Product | Category | Time | Quantity |
|-------------|---------|----------|------|----------|
| C001 | Latte | Coffee | 08:30 | 1 |
| C001 | Croissant | Food | 08:30 | 1 |
| C002 | Flat White | Coffee | 10:15 | 1 |
| C002 | Banana Bread | Food | 10:15 | 1 |
| C003 | Caramel Latte | Coffee | 14:30 | 1 |
| C003 | Chocolate Muffin | Food | 14:30 | 1 |

### Stage 2 – Clean the Data

- Standardize product names.
- Remove duplicate transaction records.
- Handle missing customer identifiers appropriately.
- Validate product categories.
- Correct invalid transaction values.
- Standardize date and time formats.

### Stage 3 – Prepare the Data

Create relevant machine learning features, including:

- Customer purchase frequency.
- Frequently purchased products.
- Preferred drink sizes.
- Preferred time of purchase.
- Common product combinations.
- Historical customer preferences.

Store the prepared dataset in Amazon S3.

### Stage 4 – Train the Model

Select an appropriate recommendation algorithm, such as:

- Matrix factorization.
- Factorization Machines.
- Collaborative filtering.
- Content-based recommendation.
- Hybrid recommendation approaches.

Configure a SageMaker training job with the selected algorithm, training dataset, hyperparameters, and compute resources.

The model learns relationships between customers, products, and historical purchasing patterns.

### Stage 5 – Evaluate the Model

Evaluate the trained model using unseen transaction data.

Potential evaluation criteria include:

- Recommendation relevance.
- Precision@K.
- Recall@K.
- Ranking quality.
- Recommendation coverage.

Compare model performance against a baseline recommendation approach, such as recommending the most popular products.

Register and approve the model only if it satisfies the defined requirements.

### Stage 6 – Deploy the Model

Deploy the approved model to a SageMaker real-time inference endpoint.

The endpoint enables the mobile application and point-of-sale system to retrieve recommendations through an authenticated backend API.

### Stage 7 – Generate Recommendations

When a customer opens the mobile application or selects a product, the application submits relevant information to the deployed model.

### Illustrative Inference Request

```json
{
    "customer_id": "C001",
    "selected_product": "flat_white",
    "time_of_day": "afternoon"
}
```

### Illustrative Inference Response

```json
{
    "customer_id": "C001",
    "recommendations": [
        {
            "product": "banana_bread",
            "recommendation_score": 0.94
        },
        {
            "product": "croissant",
            "recommendation_score": 0.87
        },
        {
            "product": "chocolate_muffin",
            "recommendation_score": 0.79
        }
    ]
}
```

The application can convert the recommendation into a customer-friendly message:

> Customers who enjoy flat whites often enjoy banana bread.

The request and response formats depend on the model implementation. Recommendation scores in this example are illustrative ranking scores, not verified probabilities.

### Stage 8 – Monitor and Improve the Model

Collect information about:

- Recommended products.
- Customer interactions with recommendations.
- Products purchased after recommendations.
- Changes in customer preferences.
- Endpoint latency and errors.
- Model performance against updated data.

Retrain and evaluate the model when necessary.

Deploy a new model version only after appropriate validation and approval.

## 20. Amazon SageMaker AI – Infrastructure and Scalability

Amazon SageMaker AI provides managed infrastructure for machine learning workloads.

### Training Infrastructure

- CPU-based instances for suitable machine learning algorithms.
- GPU-based instances for compute-intensive workloads.
- Multiple instances for supported distributed training.
- Managed Spot Training for eligible interruption-tolerant workloads.

### Inference Infrastructure

- Persistent real-time inference endpoints.
- Application Auto Scaling for supported endpoint configurations.
- Serverless inference for suitable workloads.
- Asynchronous inference.
- Offline batch inference.

### Training vs Inference Infrastructure

| Feature | Training Infrastructure | Inference Infrastructure |
|---------|-------------------------|--------------------------|
| Primary Purpose | Build and optimize models. | Generate predictions. |
| Workload Pattern | Job-based execution. | Continuous, intermittent, or batch execution. |
| Compute Selection | Based on model training requirements. | Based on prediction latency and throughput. |
| Resource Lifecycle | Typically released after training completes. | Depends on selected inference option. |
| Scaling | Configured distributed training where supported. | Supported automatic scaling configurations. |

## 21. Amazon SageMaker AI vs Amazon Bedrock

Amazon SageMaker AI and Amazon Bedrock both support AI and machine learning applications but address different development requirements.

| Feature | Amazon SageMaker AI | Amazon Bedrock |
|---------|---------------------|----------------|
| Primary Purpose | Build, train, deploy, and monitor machine learning models. | Build generative AI applications using foundation models. |
| Custom Model Training | Extensive support | Supported foundation model customization approaches |
| Traditional Machine Learning | Supported | Not its primary purpose |
| Foundation Models | Supported through applicable model development and hosting options | Core capability |
| Infrastructure Control | Greater control over training and hosting resources | Managed foundation model inference and supported customization |
| Model Deployment | Configurable inference infrastructure | Managed inference APIs and supported deployment options |
| Typical Users | Data scientists and ML engineers | AI application developers |
| Example | Custom customer recommendation model | Generative AI customer support assistant |

### When to Use Amazon SageMaker AI

- Train a custom machine learning model.
- Bring your own machine learning algorithm.
- Perform distributed model training.
- Build traditional classification or regression models.
- Develop custom recommendation systems.
- Manage the complete machine learning lifecycle.
- Control model training and hosting configurations.

### When to Use Amazon Bedrock

- Build generative AI applications using foundation models.
- Generate text, images, or other supported content.
- Build foundation model-powered conversational assistants.
- Implement Retrieval-Augmented Generation.
- Use managed generative AI inference APIs.
- Customize supported foundation models without managing the underlying model-serving infrastructure.

The services can also be used together within enterprise AI architectures.

## 22. Security Considerations

Machine learning workloads may process sensitive customer information, proprietary business data, and confidential model artifacts.

### Recommended Security Controls

- Apply least-privilege IAM execution roles.
- Encrypt training datasets stored in Amazon S3.
- Use AWS KMS for supported encryption requirements.
- Restrict access to trained model artifacts.
- Configure private networking and VPC endpoints where appropriate.
- Protect inference endpoints through authenticated application access.
- Avoid unnecessary collection of personally identifiable information.
- Use anonymization or pseudonymization where appropriate.
- Monitor supported API activity using AWS CloudTrail.
- Restrict access to training and inference logs.
- Review third-party model licenses and data handling requirements.
- Validate model bias, quality, and security before production deployment.

AWS manages the underlying infrastructure, while customers remain responsible for their data, model behavior, access permissions, and application security.

## 23. Pricing Considerations

Amazon SageMaker AI pricing depends on the machine learning capabilities and infrastructure resources used.

### Potential Cost Factors

| Component | Pricing Consideration |
|-----------|-----------------------|
| SageMaker Studio | Applicable compute and storage resources. |
| Processing Jobs | Compute resources and processing duration. |
| Training Jobs | Training instance types, quantities, and execution duration. |
| Hyperparameter Tuning | Resources consumed by multiple training jobs. |
| Real-Time Endpoints | Provisioned inference infrastructure. |
| Serverless Inference | Applicable compute duration, memory, and data processing usage. |
| Asynchronous Inference | Applicable inference infrastructure usage. |
| Batch Transform | Compute resources and processing duration. |
| Model Monitoring | Monitoring jobs and associated resources. |
| Amazon S3 | Dataset and model artifact storage. |
| Amazon CloudWatch | Applicable monitoring and logging usage. |

### Cost Optimization Practices

- Select appropriate CPU or GPU instance types.
- Use pre-trained models where suitable.
- Use Managed Spot Training for eligible workloads.
- Optimize training duration and dataset processing.
- Avoid unnecessary hyperparameter tuning jobs.
- Configure inference auto scaling where supported.
- Use serverless inference for suitable intermittent workloads.
- Use Batch Transform when real-time predictions are unnecessary.
- Shut down unused development compute resources.
- Delete unused persistent inference endpoints.
- Configure AWS Budgets and billing alerts.

Persistent real-time endpoints can incur charges even when no inference requests are being processed.

## Key Points for the AWS Certification Exam

- Amazon SageMaker AI is a fully managed machine learning platform.
- It supports building, training, evaluating, deploying, and monitoring custom ML models.
- Organizations can train models using their own datasets.
- SageMaker AI supports built-in algorithms and custom algorithms.
- Amazon S3 is commonly used to store training data and model artifacts.
- SageMaker Processing supports data preparation and evaluation workloads.
- SageMaker Training provides managed model training infrastructure.
- SageMaker JumpStart provides access to pre-trained models and ML solutions.
- Automatic Model Tuning searches for suitable hyperparameter configurations.
- SageMaker Feature Store stores and manages machine learning features.
- SageMaker Model Registry manages model versions and approval status.
- SageMaker endpoints provide supported online inference capabilities.
- Real-time inference is suitable for low-latency predictions.
- Serverless inference is suitable for supported intermittent workloads.
- Asynchronous inference is suitable for long-running inference requests.
- Batch Transform is suitable for offline bulk predictions.
- SageMaker Model Monitor helps identify supported data and model quality issues.
- SageMaker Pipelines automates machine learning workflows.
- Managed Spot Training can reduce eligible model training costs.
- Training and inference are different stages of the machine learning lifecycle.
- Amazon SageMaker AI provides broader custom ML development capabilities than task-specific AWS AI services.

## Best Practices

- Define clear business objectives before developing a model.
- Collect relevant and representative training data.
- Clean and standardize datasets before training.
- Prevent data leakage between training and evaluation datasets.
- Select algorithms appropriate for the business problem.
- Establish measurable model evaluation criteria.
- Compare custom models against baseline approaches.
- Use pre-trained models where appropriate.
- Maintain model versions and approval workflows.
- Validate models before production deployment.
- Monitor model quality and operational performance.
- Retrain models when justified by monitoring results.
- Automate repeatable machine learning workflows.
- Protect sensitive training data and model artifacts.
- Monitor infrastructure utilization and associated costs.
- Remove unused training, development, and inference resources.

## References

- [Amazon SageMaker AI](https://aws.amazon.com/sagemaker/ai/)
- [Amazon SageMaker AI Developer Guide](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)
- [Amazon SageMaker Built-In Algorithms](https://docs.aws.amazon.com/sagemaker/latest/dg/algos.html)
- [SageMaker JumpStart](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-jumpstart.html)
- [SageMaker Model Training](https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-training.html)
- [SageMaker Model Deployment](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html)
- [SageMaker Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)
- [SageMaker Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html)
- [SageMaker Pipelines](https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html)
- [Amazon SageMaker AI Pricing](https://aws.amazon.com/sagemaker/ai/pricing/)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/)
