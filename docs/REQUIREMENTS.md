# Requirements — Marine Wildlife Tracking

## 1. Problem Statement

Marine Wildlife Tracking aims to develop an AI-powered system that analyzes aerial imagery and drone footage to identify sea otters, track their movements, and recognize observable behavioral patterns.

The system is intended to assist researchers, government agencies, and wildlife conservation organizations in monitoring sea otter populations and understanding their behavior.

By converting raw image and video data into structured, understandable information, the system will help users study sea otter activity, social interactions, movement patterns, and habitat utilization.

The primary focus is sea otters. Detecting and classifying other marine wildlife is outside the current project scope.

## 2. Functional Requirements

### FR-1: Sea Otter Detection

The system must identify sea otters in aerial photographs and drone video footage.

- FR-1.1: The system must identify sea otters within individual images.
- FR-1.2: The system must identify sea otters across individual frames of video footage.
- FR-1.3: The system must provide bounding boxes around detected sea otters.
- FR-1.4: The system must provide a confidence score for each detection.
- FR-1.5: The system should distinguish sea otters from visually similar objects and animals.

**Acceptance criteria:** Given an annotated test dataset, the model must produce measurable detection results using precision, recall, and mean average precision (mAP). Provisional targets are listed in Section 5 and will be finalized after evaluating the initial model.

### FR-2: Individual Sea Otter Tracking

The system should track detected sea otters across consecutive video frames.

- FR-2.1: The system must assign tracking identifiers to detected sea otters.
- FR-2.2: The system should maintain consistent identifiers as sea otters move through video footage.
- FR-2.3: The system should record the movement and trajectory of tracked sea otters.
- FR-2.4: The system should handle temporary occlusion and reappearance of tracked sea otters.
- FR-2.5: The system should record the duration for which an individual sea otter is visible.

**Acceptance criteria:** Given a labeled video sequence, the system must produce tracking results that can be compared against ground-truth identities. Tracking performance will be evaluated using identity-related metrics, including IDF1 and ID switches.

### FR-3: Behavioral Pattern Recognition

The system should identify and analyze observable sea otter behavioral patterns.

Potential behaviors of interest include:

- FR-3.1: Resting and rafting patterns.
- FR-3.2: Foraging and feeding behavior.
- FR-3.3: Swimming and movement patterns.
- FR-3.4: Socialization and interactions between sea otters (intraspecies interactions).
- FR-3.5: Interactions between sea otters and other species (interspecies interactions).
- FR-3.6: Denning, habitat use, and other relevant resting or nesting-related behaviors.

**Acceptance criteria:** The system must classify supported behaviors using annotated evaluation data. Behavioral classifications must be evaluated against human-labeled observations, with accuracy and other appropriate classification metrics reported.

The system must distinguish between directly observed behavior and behavior inferred from visual patterns. Unsupported behavioral conclusions must not be presented as confirmed observations.

### FR-4: Movement and Activity Analysis

The system should convert tracking information into useful movement and activity data.

- FR-4.1: Record the movement trajectories of tracked sea otters.
- FR-4.2: Estimate movement speed and direction when video and spatial information support those measurements.
- FR-4.3: Identify frequently visited areas and recurring movement patterns.
- FR-4.4: Record the duration of observable activities.
- FR-4.5: Identify recurring activity patterns over time when sufficient footage is available.

**Acceptance criteria:** Given a video containing tracked sea otters, the system must generate structured movement information that can be compared against the tracking results.

### FR-5: Data Presentation and Reporting

The system must present analyzed information in a format understandable to its intended users.

- FR-5.1: Display detected sea otters and their bounding boxes.
- FR-5.2: Display tracking identifiers and movement trajectories.
- FR-5.3: Present recognized behavioral patterns and their associated confidence.
- FR-5.4: Summarize observable activity and movement patterns.
- FR-5.5: Provide visual representations of relevant data, such as movement paths, activity distributions, and behavioral summaries.
- FR-5.6: Allow users to review the original footage associated with generated observations.
- FR-5.7: Present relevant timestamps and observation metadata alongside analyzed results.

**Acceptance criteria:** A user must be able to review processed footage and access a structured summary of detections, tracking information, and supported behavioral observations without needing to interpret raw model output.

### FR-6: Annotation Comparison

The system must compare two sets of bounding-box annotations for the same images.

- FR-6.1: Load annotation files exported from Roboflow in COCO JSON format.
- FR-6.2: Count annotated boxes per class.
- FR-6.3: Convert COCO bounding boxes to YOLO format.
- FR-6.4: Measure agreement between annotation sets using intersection over union (IoU), precision, recall, and F1.

**Acceptance criteria:** `tests/test_annotations.py` and `tests/test_metrics.py` pass in CI.

## 3. Non-Functional Requirements

### NFR-1: Reliability

The system should execute its processing pipeline without unexpected crashes or loss of analysis results.

### NFR-2: Performance

The system should process aerial imagery and video within reasonable execution times for its intended research use. Processing speed and resource consumption should be measured during development.

### NFR-3: Scalability

The system should support larger datasets and longer video recordings as computational resources become available.

### NFR-4: Reproducibility

The system should allow researchers to reproduce experiments using documented model configurations, dependencies, datasets, and processing procedures.

### NFR-5: Usability

Generated results should be understandable to researchers and government organizations without requiring specialized knowledge of machine learning.

### NFR-6: Maintainability

The software should use modular components so that detection, tracking, behavioral analysis, and reporting can be updated independently.

## 4. Constraints

### C-1: Image Detail and Visibility

A sea otter may occupy only a few pixels in an aerial image. Glare or partial occlusion can leave enough detail to locate the animal but too little to identify its behavior. This limits what the system can report under FR-1, FR-3, and FR-5.

**Acceptance criteria:** Given a clip in which a sea otter is detected but its behavior cannot be determined from the visible frames, the report must retain the detection and mark the behavior as undetermined.

### C-2: Ground-Truth Annotations

The annotations available for a test dataset determine which results can be evaluated. Detection under FR-1 requires reference bounding boxes. Tracking under FR-2 requires identities linked across frames. Behavior classification under FR-3 requires human-labeled examples of the behaviors being evaluated.

**Acceptance criteria:** Given a test dataset labeled only with sea otter bounding boxes, the evaluation report must include detection metrics and mark tracking and behavior classification as unevaluated on that dataset.

### C-3: Private Partner Data

The drone images and annotations belong to PNNL and are private. They cannot be stored in this repository, used in public CI, or shown in public demos unless PNNL approves that specific use (see `docs/RISK.md` R-7).

**Acceptance criteria:** No partner image, annotation file, or model weights file is committed to the repository; CI runs only on synthetic or approved sample data.

## 5. Success Metrics

Detection targets are provisional. They will be finalized after the first baseline model and confirmed with PNNL.

| Metric | Target | How it is measured |
|---|---|---|
| Detection recall (sea otter) | ≥ 0.80 | Held-out flight never used in training, IoU ≥ 0.5, at the chosen confidence threshold |
| Detection precision (sea otter) | ≥ 0.80 | Same test set, IoU, and threshold as recall (matches the `docs/RISK.md` R-4 trigger) |
| mAP50 (sea otter) | Reported for every run | Same held-out flight; used to compare the tiling and rescaling pipelines |
| Human annotation agreement | Measured, no target | Two teammates label the same ~20 images; F1 between them from `marine_tracking/metrics.py`. Used as a realistic ceiling for model targets |
| Inference reproducibility | Identical detections | Re-running the released weights on the same images with the same settings |
| Training reproducibility | mAP50 within 2 percentage points | Retraining from the recorded config, seed, and Roboflow dataset version |
| Pipeline usability | Runs end to end from `README.md` alone | Someone outside the team runs the notebook on sample data without help |

Tracking (FR-2) and behavior (FR-3) metrics will be added if those requirements are confirmed in scope (see Open Questions).

## 6. Non-Goals

- Detecting, counting, or classifying species other than sea otters. Seals, birds, and watercraft may be labeled only to reduce false positives.
- Identifying the same individual otter across different flights or days.
- Population or density estimates. The system reports detections and counts per image; statistical survey analysis is left to researchers.
- Real-time detection or running the model on the drone.
- A hosted web application. Results are delivered as notebook outputs and files.
- Collecting new drone footage. The project uses imagery provided by PNNL.

## 7. Open Questions

- Which of FR-2 through FR-5 (tracking, behavior, movement analysis, reporting) are in scope for the final release? To confirm with PNNL.
- Should `poss otter` (possible otter) boxes count as sea otters during evaluation, be ignored, or be reviewed separately?
- Is IoU ≥ 0.5 the right matching rule for otters only a few pixels wide, or should evaluation use a lower IoU or a center-distance rule?
- Which flight will be held out as the test set, and does it represent the conditions PNNL cares about (glare, kelp, altitude)?
- Is video footage with otter identities linked across frames available? Tracking cannot be evaluated without it (C-2).
- Which images can be used in public CI, demos, or reports (C-3, R-7)?
- Does synthetic imagery from Unreal Engine improve detection on real images enough to keep it in the plan?
