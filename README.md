# Cracker

An Android app that measures a wall crack from one photo and rates how risky it is.

![Three Cracker screens: the home menu, a crack outlined in red beside its scale marker, and a Moderate risk result with measurements](screenshots/cover.jpg)

Cracker is the app from our capstone project, *Beyond the Crack: Predictive Structural Risk Detection Through Image Processing*. A homeowner or inspector takes a photo of a crack, and about 7 seconds later the app shows its width, length, type, risk level and what to do next.

> This repository is an overview of the project. The source code is not published here.

## How it works

1. **Place the marker.** Print the ArUco scale marker with its black square exactly 48 mm wide, and stick it flat on the wall beside the crack.
2. **Take the photo.** Hold the phone straight on, about 40 to 60 cm from the wall, with the crack and the whole marker in the frame.
3. **Detect.** A MobileNetV2 model, trained on 40,000 concrete images, finds the crack on the phone using TensorFlow Lite.
4. **Measure.** OpenCV uses the marker's known size to turn pixels into millimetres.
5. **Rate the risk.** A rule-based engine turns the measurements into a risk level, possible causes and recommended actions.

Assessments are saved, so you can photograph the same crack again later and see whether it is growing.

## Screenshots

| Capture a crack | See the risk level |
| --- | --- |
| ![Photo of a wall crack beside the scale marker, with a location field and Capture and Upload buttons](screenshots/capture.jpg) | ![The crack outlined in red with a Moderate risk level of 40 out of 100](screenshots/result.jpg) |
| **Get causes and next steps** | **Track changes over time** |
| ![Possible causes, recommended actions and a written assessment report](screenshots/actions.jpg) | ![Crack progression chart comparing two inspections of the same location](screenshots/progress.jpg) |

## Results

- 99.87% crack detection accuracy
- Crack width measured to within 0.25 mm
- Risk engine validated by three licensed civil engineers
- Rated "Excellent" under the ISO/IEC 25010 software quality standard by IT specialists and civil engineers

## Built with

| Part | Tools |
| --- | --- |
| Android app | Flutter |
| Crack detection | MobileNetV2, TensorFlow Lite |
| Measurement | Python, OpenCV, ArUco markers |
| Analysis API | Flask |
| Database | Firestore |

## Limits

- The width and length depend on the marker, so it has to be printed at the right size and stuck flat on the wall.
- Blurry photos are rejected.
- A close-up shows only a small part of the wall, so it cannot describe the condition of the whole wall.
- Cracker helps you decide when to call a professional. It does not replace an inspection by a licensed engineer.

## Team

A capstone project by a team of five, February to December 2026.

I'm Mike John Migore, a developer on the team and a BS Information Technology student at Pampanga State University, Candaba Campus. See more of my work in [my portfolio](https://mikey171717.github.io/portfolio/).
