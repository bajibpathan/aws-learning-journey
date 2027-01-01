# Amazon Transcribe

## 1. What is Amazon Transcribe?

Amazon Transcribe is a fully managed artificial intelligence service that converts speech into written text using machine learning.

It uses Automatic Speech Recognition (ASR) technology to analyze audio and generate text-based transcriptions.

Amazon Transcribe can be used as a standalone service or integrated into applications without requiring specialized machine learning expertise.

### Key Benefits

- Automatically converts speech into text.
- Supports real-time and batch transcription.
- Supports multiple languages.
- Improves transcription accuracy through customization.
- Identifies and redacts supported sensitive information.
- Distinguishes between multiple speakers.
- Improves accessibility and content searchability.

## 2. How Amazon Transcribe Works

```mermaid
flowchart LR
    A[Audio Input] --> B[Amazon Transcribe]
    B --> C[Automatic Speech Recognition]
    C --> D[Text Transcription]
    D --> E[Applications]
    D --> F[Subtitles]
    D --> G[Search and Analytics]
```

### Processing Workflow

1. An application provides recorded audio or a live audio stream.
2. Amazon Transcribe analyzes the audio using machine learning.
3. Automatic Speech Recognition converts spoken words into text.
4. Additional processing can identify speakers, languages, and sensitive information.
5. Transcription results are returned to the application or stored for further processing.

## 3. Key Features of Amazon Transcribe

| Feature | Description |
|---------|-------------|
| Automatic Speech Recognition | Converts spoken audio into written text. |
| Batch Transcription | Processes prerecorded audio and video files. |
| Streaming Transcription | Converts live audio streams into text in near real time. |
| Custom Vocabulary | Improves recognition of domain-specific words and terminology. |
| Custom Language Models | Improves transcription accuracy for specialized domains using training text. |
| Content Redaction | Identifies and redacts supported personally identifiable information. |
| Vocabulary Filtering | Masks, removes, or tags specified words. |
| Speaker Diarization | Distinguishes between speakers within an audio recording. |
| Channel Identification | Separately transcribes audio recorded across different channels. |
| Automatic Language Identification | Identifies supported languages spoken in audio. |
| Multi-Language Identification | Identifies multiple supported languages within the same audio. |
| Automatic Punctuation | Adds punctuation and formatting to transcription results. |
| Timestamp Generation | Provides timing information for transcribed words and segments. |

Feature availability depends on the selected language, transcription mode, and AWS Region.

## 4. Amazon Transcribe Processing Modes

Amazon Transcribe supports two primary transcription modes.

### Batch Transcription

Batch transcription processes prerecorded audio or video files, typically stored in Amazon S3.

```mermaid
flowchart LR
    A[Recorded Audio or Video] --> B[Amazon S3]
    B --> C[Transcription Job]
    C --> D[Amazon Transcribe]
    D --> E[Transcription Results]
    E --> F[Amazon S3]
```

### Processing Workflow

1. Upload an audio or video file to Amazon S3.
2. Create an Amazon Transcribe transcription job.
3. Specify the media location and transcription settings.
4. Amazon Transcribe processes the recording asynchronously.
5. Retrieve the completed transcription results.

### Common Use Cases

- Recorded customer support calls.
- Recorded meetings.
- Podcasts.
- Interviews.
- Training videos.
- Media archives.

### Streaming Transcription

Streaming transcription converts live audio into text in near real time.

```mermaid
flowchart LR
    A[Microphone or Live Audio] --> B[Application]
    B --> C[Amazon Transcribe Streaming]
    C --> D[Real-Time Transcription]
    D --> E[Live Captions or Application]
```

### Common Use Cases

- Live meeting captions.
- Live customer support conversations.
- Virtual conferences.
- Live broadcasting.
- Voice-enabled applications.

### Batch vs Streaming Transcription

| Feature | Batch Transcription | Streaming Transcription |
|---------|---------------------|-------------------------|
| Input | Prerecorded media | Live audio stream |
| Processing | Asynchronous | Near real time |
| Amazon S3 Input | Commonly required | Not required |
| Output | Completed transcription | Incremental transcription results |
| Typical Use Case | Recorded meetings | Live meeting captions |

## 5. Custom Vocabulary

Custom vocabulary enables organizations to improve transcription accuracy for specialized words and terminology.

Standard speech recognition models may not accurately recognize uncommon technical terms, product names, or organization-specific terminology.

### Example – Cloud Engineering Vocabulary

A cloud engineering organization could create a custom vocabulary containing terms such as:

- Kubernetes
- Dynatrace
- Terraform
- CloudFormation
- Amazon DynamoDB
- Amazon SageMaker
- OpenTelemetry
- Infrastructure as Code

Adding these terms can help Amazon Transcribe recognize specialized terminology more accurately.

### Custom Vocabulary vs Custom Language Models

| Feature | Custom Vocabulary | Custom Language Model |
|---------|-------------------|-----------------------|
| Purpose | Improve recognition of specific words and phrases. | Improve recognition of specialized language and context. |
| Input | Domain-specific vocabulary. | Domain-specific training text. |
| Complexity | Relatively simple. | Requires additional preparation and training. |
| Example | Recognize technical product names. | Improve transcription of complex financial discussions. |

Custom vocabulary is useful when the primary requirement is improving recognition of specific terminology.

## 6. Personally Identifiable Information (PII) Redaction

Amazon Transcribe supports identifying and redacting certain types of personally identifiable information from transcription results.

PII refers to information that can identify or be associated with an individual.

### Examples of PII

- Personal names.
- Telephone numbers.
- Email addresses.
- Physical addresses.
- Credit card numbers.
- Social Security numbers.
- Other supported personal identifiers.

Supported PII categories depend on the transcription mode and language.

### Example – Original Transcription

```text
Hello, my name is John Smith.
You can contact me at 416-555-0100.
```

### Example – Redacted Transcription

```text
Hello, my name is [PII].
You can contact me at [PII].
```

The exact redaction markers depend on the transcription mode and configuration.

### PII Processing Architecture

```mermaid
flowchart LR
    A[Audio Recording] --> B[Amazon Transcribe]
    B --> C[PII Identification]
    C --> D[PII Redaction]
    D --> E[Redacted Transcription]
    E --> F[Analytics or Storage]
```

### PII Identification vs Redaction

| Feature | Description |
|---------|-------------|
| PII Identification | Identifies and labels supported sensitive information. |
| PII Redaction | Replaces supported sensitive information in transcription results with redaction markers. |

### Important Security Considerations

- PII detection is not guaranteed to identify every instance of sensitive information.
- Standard transcript redaction does not automatically remove sensitive information from the original audio recording.
- Original audio files must be protected separately.
- Redaction results should be validated before sharing sensitive transcripts.
- Additional security and governance controls may be required.

PII redaction can support regulatory compliance requirements such as GDPR and HIPAA, but enabling redaction alone does not guarantee compliance.

## 7. Vocabulary Filtering

Vocabulary filtering enables applications to identify and handle specific words within transcription results.

This is useful for filtering profanity, inappropriate language, or organization-defined words.

| Filtering Method | Description |
|------------------|-------------|
| Mask | Replaces matching words with asterisks. |
| Remove | Removes matching words from the transcription. |
| Tag | Identifies matching words without removing them. |

### Vocabulary Filtering vs PII Redaction

| Feature | Vocabulary Filtering | PII Redaction |
|---------|----------------------|---------------|
| Primary Purpose | Filter predefined words. | Protect supported sensitive personal information. |
| Detection Method | Customer-defined vocabulary filter. | Machine learning-based PII detection. |
| Example | Mask profanity. | Redact a telephone number. |

## 8. Speaker Diarization

Speaker diarization, also known as speaker partitioning, enables Amazon Transcribe to distinguish between different speakers within an audio recording.

It is useful when multiple people are speaking through a shared audio channel.

### Example – Meeting Transcription

```text
Speaker 0: How is the application performing?

Speaker 1: CPU utilization is within acceptable limits.

Speaker 0: Are there any database performance issues?

Speaker 2: We identified an increase in query response time.
```

Amazon Transcribe assigns speaker labels to different voices.

It does not automatically determine the actual names or identities of the speakers.

### Common Use Cases

- Meeting transcription.
- Interviews.
- Podcasts.
- Customer support conversations.
- Conference recordings.

## 9. Channel Identification

Channel identification enables Amazon Transcribe to separately process speech recorded across different audio channels.

For example, a customer support recording may contain the customer on one audio channel and the support agent on another.

```mermaid
flowchart TD
    A[Customer Voice] --> C[Audio Channel 0]
    B[Support Agent Voice] --> D[Audio Channel 1]

    C --> E[Amazon Transcribe]
    D --> E

    E --> F[Customer Transcription]
    E --> G[Agent Transcription]
```

### Speaker Diarization vs Channel Identification

| Feature | Speaker Diarization | Channel Identification |
|---------|---------------------|------------------------|
| Purpose | Distinguish between different speakers. | Distinguish between separate audio channels. |
| Input | Multiple speakers sharing an audio channel. | Audio containing separate channels. |
| Output | Speaker-labeled transcription. | Channel-labeled transcription. |
| Example | Meeting recorded using one microphone. | Customer and agent recorded on separate channels. |

These features address different audio recording configurations.

## 10. Automatic Language Identification

Amazon Transcribe supports automatic identification of supported languages spoken in audio recordings and streams.

### Language Configuration Options

| Option | Description |
|--------|-------------|
| Specify Language | Explicitly configure the expected language. |
| Automatic Language Identification | Identify the predominant supported language. |
| Multi-Language Identification | Identify multiple supported languages within the same audio. |

### Example – Multilingual Meeting

Consider a meeting where participants communicate using both English and Hindi.

```mermaid
flowchart LR
    A[English and Hindi Audio] --> B[Amazon Transcribe]
    B --> C[Multi-Language Identification]
    C --> D[English Transcription]
    C --> E[Hindi Transcription]
```

Amazon Transcribe can identify supported languages and generate corresponding transcription segments.

It does not automatically translate the transcription into another language.

Multi-language identification availability depends on supported languages, transcription modes, and feature compatibility.

## 11. Amazon Transcribe Medical

Amazon Transcribe Medical is a specialized speech recognition capability designed for medical conversations and clinical dictation.

It is designed to recognize medical terminology more effectively than general-purpose transcription models.

### Common Use Cases

- Physician-patient conversations.
- Clinical documentation.
- Medical dictation.
- Healthcare consultation recordings.
- Medical notes generation workflows.

### Amazon Transcribe vs Amazon Transcribe Medical

| Feature | Amazon Transcribe | Amazon Transcribe Medical |
|---------|-------------------|---------------------------|
| Primary Purpose | General-purpose speech recognition. | Medical speech recognition. |
| Vocabulary | General and customizable terminology. | Specialized medical terminology. |
| Typical Use Case | Meeting transcription. | Clinical consultation transcription. |
| Target Audience | General application developers. | Healthcare organizations and developers. |

Amazon Transcribe Medical is a HIPAA-eligible capability.

Healthcare organizations must still implement appropriate security controls, data protection practices, and applicable AWS Business Associate Agreement requirements when processing protected health information.

## 12. Amazon Transcribe Call Analytics

Amazon Transcribe Call Analytics provides specialized transcription and conversational insights for contact center applications.

It supports capabilities such as:

- Call transcription.
- Sentiment analysis.
- Conversation characteristics.
- Interruption detection.
- Non-talk time analysis.
- Call categorization.
- Supported sensitive information redaction.

Available capabilities vary between real-time and post-call analytics.

### Example – Customer Support Call Analytics

```mermaid
flowchart LR
    A[Customer Support Call] --> B[Amazon Transcribe Call Analytics]
    B --> C[Call Transcription]
    B --> D[Sentiment Analysis]
    B --> E[Conversation Insights]

    C --> F[Contact Center Dashboard]
    D --> F
    E --> F
```

Organizations can use these insights to improve customer experience, investigate recurring customer issues, and evaluate contact center performance.

## 13. Common Use Cases

| Use Case | Description |
|----------|-------------|
| Meeting Transcription | Convert meeting conversations into searchable text. |
| Customer Support | Transcribe recorded and live customer support calls. |
| Closed Captioning | Generate text captions for spoken audio. |
| Subtitles | Generate subtitle files for video content. |
| Media Search | Index transcribed content for improved searchability. |
| Healthcare | Transcribe medical conversations and clinical dictation. |
| Accessibility | Provide written alternatives to spoken content. |
| E-Learning | Convert recorded lectures into written transcripts. |
| Content Analytics | Analyze transcribed conversations using downstream services. |

Amazon Transcribe supports subtitle output formats such as SRT and WebVTT for applicable batch transcription jobs.

## 14. Real-World Example – Automated Customer Support Call Analysis

Consider an organization that wants to automatically transcribe recorded customer support calls, redact sensitive information, and analyze customer sentiment.

### Solution Architecture

```mermaid
flowchart TD
    A[Recorded Customer Support Calls] --> B[Amazon S3]

    B -->|Object Created Event| C[AWS Lambda]
    C --> D[Amazon Transcribe]

    D --> E[Transcription and PII Redaction]
    E --> F[Amazon S3 - Transcription Results]

    F -->|Object Created Event| G[AWS Lambda]
    G --> H[Amazon Comprehend]

    H --> I[Sentiment and Language Insights]
    I --> J[Amazon DynamoDB]
    J --> K[Customer Support Dashboard]
```

### AWS Services Used

| AWS Service | Responsibility |
|-------------|----------------|
| Amazon S3 | Stores original audio recordings and transcription results. |
| AWS Lambda | Initiates transcription jobs and processes completed results. |
| Amazon Transcribe | Converts recorded conversations into text and performs configured PII redaction. |
| Amazon Comprehend | Performs natural language processing and sentiment analysis. |
| Amazon DynamoDB | Stores structured analysis results. |

### Processing Workflow

1. Customer support calls are recorded.
2. Audio recordings are uploaded to Amazon S3.
3. An S3 event notification invokes a Lambda function.
4. Lambda initiates an Amazon Transcribe batch transcription job.
5. Amazon Transcribe generates the configured transcription output.
6. Transcription results are stored in Amazon S3.
7. A separate processing workflow invokes Amazon Comprehend.
8. Amazon Comprehend analyzes the transcription.
9. Structured analysis results are stored in DynamoDB.
10. A dashboard presents relevant customer support insights.

Separate input and output buckets or appropriately configured event filters should be used to prevent recursive Lambda invocations.

For contact center-specific requirements, Amazon Transcribe Call Analytics may provide several of these analytical capabilities directly.

## 15. Amazon Transcribe Console Walkthrough

The AWS Management Console allows developers to explore transcription capabilities without writing application code.

### Exercise 1 – Real-Time Transcription

1. Sign in to the AWS Management Console.
2. Search for **Amazon Transcribe**.
3. Navigate to the real-time transcription section.
4. Select a supported language.
5. Allow microphone access when prompted.
6. Select **Start streaming**.
7. Speak into the microphone.
8. Observe the generated transcription.
9. Stop the streaming session.

### Exercise 2 – PII Identification and Redaction

1. Navigate to the real-time transcription configuration.
2. Select a supported language.
3. Enable content identification and redaction.
4. Select the required PII categories.
5. Start the streaming session.
6. Speak a sample sentence containing fictional personal information.
7. Observe whether the sensitive information is redacted.
8. Stop the streaming session.

### Exercise 3 – Multi-Language Identification

1. Navigate to the language configuration settings.
2. Select automatic multi-language identification.
3. Select supported candidate languages, such as English and Hindi.
4. Disable incompatible transcription features if necessary.
5. Start the streaming session.
6. Speak sentences in both languages.
7. Observe the generated transcription and language identification results.
8. Stop the streaming session.

### Expected Results

| Exercise | Expected Result |
|----------|-----------------|
| Real-Time Transcription | Spoken words are converted into text. |
| PII Redaction | Supported sensitive information is replaced with redaction markers. |
| Multi-Language Identification | Supported spoken languages are identified and transcribed. |

The lecture demonstrates real-time transcription and PII redaction. The supplied lecture transcript ends before the multi-language identification results are demonstrated.

## 16. Common Amazon Transcribe APIs

| API Operation | Purpose |
|---------------|---------|
| `StartTranscriptionJob` | Initiates a batch transcription job. |
| `GetTranscriptionJob` | Retrieves transcription job status and results information. |
| `ListTranscriptionJobs` | Lists transcription jobs. |
| `DeleteTranscriptionJob` | Deletes a transcription job record. |
| `StartStreamTranscription` | Initiates a streaming transcription session. |
| `CreateVocabulary` | Creates a custom vocabulary. |
| `CreateVocabularyFilter` | Creates a vocabulary filter. |
| `StartMedicalTranscriptionJob` | Initiates a medical transcription job. |
| `StartCallAnalyticsJob` | Initiates a post-call analytics job. |

## 17. Amazon Transcribe vs Other AWS AI Services

| AWS Service | Primary Purpose | Input | Output |
|-------------|-----------------|-------|--------|
| Amazon Transcribe | Speech recognition | Audio | Text |
| Amazon Polly | Speech synthesis | Text | Audio |
| Amazon Translate | Language translation | Source-language text | Target-language text |
| Amazon Comprehend | Natural language processing | Text | Language insights |
| Amazon Lex | Conversational interfaces | Text or speech | Intent-based responses |
| Amazon Rekognition | Image and video analysis | Images or videos | Visual analysis results |
| Amazon Textract | Document understanding | Documents | Extracted text and structured data |

### Multilingual Audio Processing Example

An application needs to convert an English audio recording into spoken Hindi.

```mermaid
flowchart LR
    A[English Audio] --> B[Amazon Transcribe]
    B --> C[English Text]
    C --> D[Amazon Translate]
    D --> E[Hindi Text]
    E --> F[Amazon Polly]
    F --> G[Hindi Audio]
```

Each AWS AI service performs a specific responsibility.

- Amazon Transcribe converts speech into text.
- Amazon Translate translates text between languages.
- Amazon Polly converts text into speech.

## 18. Security and Compliance Considerations

Audio recordings and transcriptions may contain sensitive personal, financial, medical, or business information.

### Recommended Security Controls

- Apply least-privilege IAM permissions.
- Encrypt audio recordings and transcription results at rest.
- Use encrypted connections for data transmission.
- Restrict public access to S3 buckets.
- Enable supported PII redaction where appropriate.
- Configure appropriate data retention policies.
- Obtain necessary consent for recording conversations.
- Restrict access to original audio recordings.
- Validate transcription and redaction accuracy.
- Comply with applicable privacy and regulatory requirements.

## 19. Pricing Considerations

Amazon Transcribe pricing is primarily based on the duration of audio processed and the transcription capabilities used.

Potential cost factors include:

- Batch transcription duration.
- Streaming transcription duration.
- Medical transcription usage.
- Call Analytics usage.
- Applicable advanced transcription features.
- Amazon S3 storage and requests.
- AWS Lambda execution.
- Downstream analytics services.

Organizations should avoid unnecessary duplicate transcription jobs and apply appropriate retention policies to stored audio and transcription results.

## Key Points for the AWS Certification Exam

- Amazon Transcribe is a fully managed speech-to-text service.
- It uses Automatic Speech Recognition (ASR).
- Batch transcription processes prerecorded audio and video files.
- Streaming transcription processes live audio in near real time.
- Custom vocabulary improves recognition of domain-specific terminology.
- Custom language models improve recognition of specialized language and context.
- PII redaction identifies and masks supported sensitive information.
- Vocabulary filtering handles predefined words.
- Speaker diarization distinguishes between speakers.
- Channel identification distinguishes between separate audio channels.
- Automatic language identification identifies supported spoken languages.
- Multi-language identification supports multiple languages within applicable audio inputs.
- Amazon Transcribe Medical specializes in medical speech recognition.
- Amazon Transcribe Call Analytics provides contact center conversation insights.
- Amazon Transcribe does not translate languages.
- Amazon Polly converts text into speech.
- Amazon Translate translates text between languages.
- Amazon Comprehend analyzes text for language insights.

## Best Practices

- Use high-quality audio recordings to improve transcription accuracy.
- Select the appropriate language and transcription mode.
- Use custom vocabulary for specialized terminology.
- Use speaker diarization for conversations recorded on a shared audio channel.
- Use channel identification when speakers are recorded on separate channels.
- Enable PII redaction for supported sensitive-data requirements.
- Validate transcription results before using them for critical business decisions.
- Protect both original audio and generated transcripts.
- Use asynchronous processing for prerecorded media.
- Monitor transcription usage and associated costs.
- Avoid retaining sensitive recordings longer than necessary.

## References

- [Amazon Transcribe](https://aws.amazon.com/transcribe/)
- [Amazon Transcribe Developer Guide](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html)
- [Amazon Transcribe API Reference](https://docs.aws.amazon.com/transcribe/latest/APIReference/Welcome.html)
- [Custom Vocabulary](https://docs.aws.amazon.com/transcribe/latest/dg/custom-vocabulary.html)
- [Amazon Transcribe Medical](https://aws.amazon.com/transcribe/medical/)
- [Amazon Transcribe Call Analytics](https://aws.amazon.com/transcribe/call-analytics/)
- [Amazon Transcribe Pricing](https://aws.amazon.com/transcribe/pricing/)
- [AWS HIPAA Eligible Services](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)
