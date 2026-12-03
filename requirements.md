# System Requirements Specification: Detection of AI-Generated or AI-Modified Visual Content

## 1. Project Purpose, Target Audience, and System Scope

### 1.1 Project Purpose

The purpose of this project is to develop a web-based system for detecting images and videos that were generated or modified using Artificial Intelligence (AI).

The system will allow users to upload images and videos for analysis and receive a percentage-based assessment of whether the content was generated or edited using AI. Detection will cover fully AI-generated images, locally edited images, and videos containing manipulations such as deepfakes.

The system will combine multiple detection models and present the analysis results clearly, while addressing limitations in accuracy and uncertainty.

### 1.2 Target Audience and Stakeholders

The primary target audience is internet users who wish to examine the origins of images and videos, especially content shared on social media.

Additional stakeholders include the development team, responsible for building the system and evaluating its performance, and the project supervisor, responsible for assessing whether the system meets its defined requirements and objectives.

### 1.3 Core User Journey

A user visits the website and uploads an image or video for analysis. The system validates the file, runs the appropriate detection mechanisms, and displays detection scores as percentages, together with an explanation of what the results mean.

When regions suspected of local manipulation are detected, the system will also indicate their locations within the image.

After receiving a result, the user can upload another file for analysis.

### 1.4 Project Scope

The project includes developing a website for detecting AI-generated or AI-modified images and videos, using existing models and developing an algorithm to combine their outputs.

The system's planned capabilities include:

- Detecting images generated entirely using AI.
- Detecting videos generated or modified using AI, including facial manipulations.
- Detecting and localizing edits within images.
- Displaying detection scores as percentages and explaining their limitations.
- Evaluating and comparing the performance of individual detection models and the model-combination algorithm.

## 2. Prioritized Functional Requirements

This section defines the actions the system must perform and the conditions for verifying them. Requirements are prioritized as **Must** for core capabilities, **Should** for supplementary capabilities, **Could** for optional enhancements and **Later** for extensions outside the basic system.

| ID | Requirement | Acceptance Criterion | Priority |
| --- | --- | --- | --- |
| FR-01 | File upload | The user can upload an image or video in a supported format and initiate an analysis through the website. | Must |
| FR-02 | File validation | The system accepts JPG and PNG images up to 10 MB. Empty, corrupted, oversized, or unsupported files are rejected with an error message. Validation checks the file contents, not just its extension. | Must |
| FR-03 | Image analysis | A valid image is passed to the detection models, and the system produces a score indicating whether it may have been generated using AI. | Must |
| FR-04 | Displaying detection results | After successful analysis, the system displays a detection score as a percentage (0%–100%), the suspected manipulation type when identifiable, and an explanation that the result is an assessment rather than proof. | Must |
| FR-05 | Error handling | If a detection model fails or the specified processing timeout is exceeded, the system displays an error message without an incorrect detection result or a success message. | Must |
| FR-06 | Additional analyses | After completing an analysis, the user can upload another file without refreshing the website or mixing results from separate analyses. | Must |
| FR-07 | Video analysis | The system accepts MP4 videos up to 30 seconds long and 50 MB in size, samples up to 16 frames at uniform time intervals, and combines their results into a detection score for the video. | Must |
| FR-08 | Local edit detection | The system analyzes an image and displays a heatmap highlighting regions suspected of manipulation, along with a regional confidence score when available. | Should |
| FR-09 | Content provenance verification | The system can verify signed information according to C2PA 2.4 and display the verification results separately from the detection scores. | Could |
| FR-10 | Browser extension | The user can initiate an image analysis from a webpage using a dedicated browser extension. | Later |
| FR-11 | Android floating button | The user can initiate content analysis from other applications, subject to the necessary permissions and user consent. | Later |

### 2.1 Rules for Displaying Results

Detection scores will be displayed as percentages representing the system's assessment of whether the content was generated or modified using AI.

Where supported by the models, the system will distinguish between suspected full content generation and suspected local editing. For local edits, the suspected image regions will also be displayed.

When media quality is poor, model outputs conflict, or confidence is low, the system will display an appropriate warning about the reliability of the result.

## 3. Acceptance Scenarios and Failure Cases

To verify the functional requirements, tests will define the initial conditions, the user's action, and the expected outcome. Tests will cover successful use cases, invalid inputs, and situations in which the detection mechanism cannot provide a reliable result.

### 3.1 Successful Image Analysis (FR-01, FR-03, FR-04)

- **Given:** The user has selected a valid PNG image, and the detection engine returns a controlled score of 0.87.
- **When:** The user uploads the image and starts the analysis.
- **Then:** The system displays a detection score of 87%, the suspected type (fully AI-generated), the processing time, and a notice clarifying that the result is an assessment rather than proof.

### 3.2 Successful Video Analysis (FR-01, FR-07)

- **Given:** The user has selected a valid MP4 video no longer than 30 seconds and no larger than 50 MB.
- **When:** The user uploads the video for analysis.
- **Then:** The system samples up to 16 frames at uniform time intervals, analyzes them, and displays a combined percentage-based detection score for the video.

### 3.3 Rejection of an Invalid File (FR-02, FR-07)

- **Given:** The user has selected a file in an unsupported format, an empty file, a corrupted image, a file whose extension does not match its contents, or an image larger than 10 MB.
- **When:** The user attempts to upload the file.
- **Then:** The system rejects the file before invoking the detection engine, displays an appropriate error message, and allows the user to select another file.

### 3.4 Ambiguous Results (FR-04)

- **Given:** The detection engines return conflicting scores, or the image quality does not allow a sufficiently confident assessment.
- **When:** The system completes the content analysis.
- **Then:** The system displays the calculated detection score as a percentage, together with a warning indicating uncertainty. The system does not present the score as a verified probability or a definitive conclusion.

### 3.5 Detection Engine Failure (FR-05)

- **Given:** The user has uploaded a valid file, but the detection engine is unavailable or exceeds the 30-second processing timeout.
- **When:** The system attempts to perform the analysis.
- **Then:** A clear error message is displayed without a detection score. The user can retry the analysis.

### 3.6 Performing Additional Analyses (FR-06)

- **Given:** The user has completed an analysis of an image or video.
- **When:** The user uploads another file for analysis.
- **Then:** The system performs a new analysis and displays the result for the new file, without requiring a page refresh or mixing it with the previous result.

### 3.7 Test Evidence

To verify that the system meets its requirements, we will perform manual and automated tests for the defined use cases and failure scenarios.

For each test, we will compare the actual result with the expected result.

This documentation will make it possible to identify which requirements have been met and which require correction.

## 4. Quality Requirements and System Constraints

### 4.1 Measurable Quality Requirements

| ID | Requirement | Acceptance Criterion |
| --- | --- | --- |
| QR-01 | Detection accuracy | The system will achieve a Macro-F1 score of at least 0.80 on a separate, balanced test set containing at least 300 real images and 300 AI-generated images from GenImage. Testing will include generators not used during calibration and images subjected to compression and resolution changes. |
| QR-02 | False positive rate | The proportion of real images incorrectly identified as AI-generated will not exceed 20% (False Positive Rate), measured on the real-image subset of the test set, including compressed images. |
| QR-03 | Response time | At least 95% of image analyses, at resolutions up to 1920×1080, will complete within 15 seconds. Measurements will be performed with one user at a time on a documented local hardware environment. |
| QR-04 | Stability and reliability | The system will not crash or display a false success message during a series of 20 tests involving invalid inputs, exceptional cases, and simulated detection-engine failures. |

### 4.2 Evaluation of Detection Performance

System performance will be evaluated using labeled datasets containing real images and videos, AI-generated content, and locally edited images. To ensure a reliable evaluation, training, calibration, and test data will be kept separate.

The evaluation will focus on the following areas:

- **Detection accuracy:** We will measure performance using metrics such as Precision, Recall, F1, and ROC-AUC. We will compare individual models, simple combination methods, and our proposed model-combination algorithm to assess its contribution.
- **Robustness and generalization:** We will test detection performance on content generated by models not included in training or calibration, as well as files subjected to compression, blurring, or resolution changes.
- **Score reliability:** We will evaluate the calibration of the percentage-based detection scores to determine how closely they reflect the likelihood that the content was generated or modified using AI.
- **Local edit detection:** We will evaluate the system's ability to detect and localize edited regions by comparing outputs against ground-truth masks using metrics such as IoU and pixel-level F1.
- **Video detection:** We will examine how frame-sampling methods and the number of sampled frames affect detection accuracy and processing time, comparing approaches under consistent conditions.

The experimental results will be documented and used to assess compliance with the quality requirements and identify potential improvements to the detection algorithm.

### 4.3 Technical and Operational Constraints

- **Computational resources:** The system will primarily use open models that can be run independently. The number of models that can run concurrently and the analysis time will be limited by the available hardware resources.
- **Model and data availability:** The selection of models and datasets will depend on their availability, licensing terms, and feasibility of running them within the project's resources.
- **Data privacy:** Uploaded files will be used only for analysis. File storage and deletion policies will be defined before implementation.

## 5. Justified Design Choices

- **Use of open models:** The system will rely on existing models that can be run independently to enable reproducible experiments and avoid dependence on commercial services.
- **Development of a model-combination algorithm:** We will develop a method for combining outputs from multiple models and evaluate whether it improves detection reliability compared with a single model or simple combination methods.
- **Separation of detection mechanisms:** We will use separate mechanisms for identifying fully AI-generated images and locating local edits, since these tasks require different methods.
- **Frame-based video detection:** We will analyze sampled video frames using existing image models and assess the need for dedicated video models.
- **Percentage-based scores:** The system will display detection scores alongside an explanation of their uncertainty and limitations, without presenting them as definitive proof.
- **Website as the initial interface:** We will first develop a website that supports image and video uploads, and later consider extensions such as a browser add-on or an Android floating button.

The final model selection, score-combination method, and number of frames used for video analysis will be determined based on experimental results.

## 6. Exit Check

To demonstrate that the system requirements can be verified, we will examine **FR-02 – File Validation**.

- **Requirement:** The system will accept valid JPG or PNG images up to 10 MB and reject files that do not meet these conditions.
- **Acceptance criterion:** An invalid file will be rejected with an appropriate error message, without invoking the detection engine.
- **Test evidence:** We will upload valid and invalid files, inspect the system's response, and verify that the detection engine was invoked only for valid files.

The requirement will be considered satisfied if all tests produce the expected outcomes.

