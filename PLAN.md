# Native Android Development Plan

## Goal

Build a native Kotlin Android application that opens the front camera and provides:

- QR code scanning
- Picture capture
- Live streaming
- On-device object detection

The implementation will use CameraX, Kotlin coroutines/Flow, Jetpack Compose, and modular feature boundaries. The application will target modern Android devices and preserve the existing camera preview across lifecycle, permission, and configuration changes.

## Scope and Assumptions

- Primary target is the Android front-facing camera.
- QR scanning and object detection run on-device.
- Captured pictures are saved in the device photo library.
- Live streaming uses a configurable broadcast destination; the initial implementation will support an HLS/RTMP-compatible ingestion endpoint through an Android-compatible WebRTC or RTMP integration selected during implementation.
- The repository will not contain an enabled streaming destination, credentials, or API keys.
- Object detection is initially an offline, on-device model with confidence and label filtering.

## Technology Choices

| Area | Choice |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose |
| Camera | CameraX Preview, ImageCapture, ImageAnalysis |
| QR scanning | ML Kit Barcode Scanning |
| Object detection | ML Kit Object Detection and Tracking, or TensorFlow Lite if custom model support is required |
| Asynchronous work | Kotlin Coroutines and Flow |
| Dependency injection | Hilt |
| Navigation | Jetpack Navigation Compose |
| Persistence | DataStore for preferences; Room only if history/features require it |
| Media streaming | Pluggable streaming service, initially WebRTC or RTMP after confirming the destination protocol |
| Images | Coil, if previews/thumbnails are needed |
| Testing | JUnit 5/4, Turbine, CameraX test utilities, Robolectric, Compose UI testing |

## Project Structure

```text
app/
  src/main/
    AndroidManifest.xml
    kotlin/com/tarsislimadev/androidfrontcam/
      AndroidFrontCamApp.kt
      MainActivity.kt
      core/
        navigation/
        permission/
        result/
        storage/
      data/
        camera/
        detector/
        streaming/
      feature/
        camera/
          CameraScreen.kt
          CameraViewModel.kt
          components/
        scanner/
        capture/
        objectdetection/
        live/
      ui/theme/
build-logic/
  convention/
gradle/libs.versions.toml
settings.gradle.kts
build.gradle.kts
```

Use a convention-plugin module for shared Android, Compose, Kotlin, Hilt, and test configuration once project size justifies it.

## Milestones

### 1. Establish the Native Project

- Create an Android Studio project with Gradle Kotlin DSL.
- Set the application namespace and package to `com.tarsislimadev.androidfrontcam`.
- Configure a modern Android SDK baseline and a sensible minimum SDK after confirming supported device requirements.
- Add version catalog entries for CameraX, Compose, Hilt, ML Kit, Coroutines, Navigation, and testing dependencies.
- Create release, debug, and test resource/build variants as needed.
- Add an explicit front-camera orientation and lifecycle policy.
- Define baseline lint, build, and unit-test tasks.

**Exit criteria:** the app builds, launches, and shows a placeholder camera screen.

### 2. Implement Permissions and App Lifecycle

- Request `CAMERA` permission with rationale and recovery UI.
- Handle permanent denial and link to app settings.
- Declare the camera feature appropriately in the manifest.
- Implement lifecycle-safe bind/unbind behavior for camera use cases.
- Keep camera state in a `ViewModel`; never own camera resources in Compose.
- Rebind camera use cases when the permission, lifecycle, or selected camera changes.

**Exit criteria:** permission grant, denial, settings return, and lifecycle rotation behave correctly.

### 3. Add the Front Camera Preview

- Create a CameraX `ProcessCameraProvider`.
- Select the front camera when available, with a clear fallback/error state.
- Bind a `Preview` use case to a Compose `PreviewView`.
- Configure a suitable stabilization and rotation strategy.
- Expose preview state: initializing, ready, unavailable, and permission required.
- Add a controlled switch between front and rear cameras if rear-camera support is useful.

**Exit criteria:** the front camera preview is stable and remains usable across lifecycle transitions.

### 4. Implement Picture Capture

- Add an `ImageCapture` use case.
- Capture to a private staging file, then request MediaStore insertion.
- Use `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` on Android 10+ and scoped storage elsewhere.
- Preserve capture orientation and metadata.
- Show capture feedback and non-blocking success/failure states.
- Provide thumbnail or image preview after capture.
- Optionally support a controlled photo resolution setting.

**Exit criteria:** one tap saves a JPEG to the device photo library and reports success or failure.

### 5. Implement QR Code Scanning

- Add an ImageAnalysis use case with a bounded executor/dispatcher.
- Use ML Kit Barcode Scanner for QR format only.
- Throttle duplicate detections and de-duplicate by value and cooldown.
- Return recognized content and QR format through a typed result model.
- Provide a Compose result sheet with copy/open actions based on URI validation.
- Never open links or execute actions automatically without user confirmation.

**Exit criteria:** front-camera scans work continuously and do not produce duplicate prompts.

### 6. Implement On-Device Object Detection

- Add a separate ImageAnalysis pipeline to avoid contention with QR scanning.
- Select the detections to run when a user enables Object Detection mode.
- Use a bundled on-device model or an ML Kit model.
- Filter detections by a configurable confidence threshold.
- Render normalized bounding boxes over the preview.
- Track stable detections and smooth label confidence to reduce UI flickering.
- Support labels, confidence values, and minimum detection counts.

**Exit criteria:** the app identifies visible objects and overlays stable labels/bounding boxes.

### 7. Implement Live Streaming

- Add a streaming feature behind a `StreamingSession` interface.
- First confirm the delivery protocol and endpoint contract (RTMP or WebRTC).
- If RTMP is chosen, integrate a maintained encoder/streamer library and a destination configuration UI.
- If WebRTC is chosen, implement signaling and ICE/STUN/TURN configuration with a clear backend contract.
- Capture preview frames and audio through appropriate streaming use cases.
- Request `RECORD_AUDIO` permission only when a live stream includes microphone audio.
- Expose connecting, live, reconnecting, paused, stopped, and failed states.
- Protect the destination URL and credentials using runtime configuration, never source defaults or committed secrets.
- Add start/stop controls, elapsed time, network quality, and error recovery.

**Exit criteria:** an authorized test endpoint receives video and/or audio reliably, and stop reconnect semantics are verified.

### 8. Build the Primary Experience

- Create a single camera screen with mode tabs: QR, Photo, Live, and Objects.
- Keep only the use cases required by the active mode bound.
- Add flash controls only when the selected camera supports them.
- Add capture/scan/live status feedback and accessible labels.
- Support portrait and common camera rotations.
- Prevent simultaneous capture and stream starts from conflicting use cases.

**Exit criteria:** users can switch modes without rebinding the entire app or losing preview state.

### 9. Testing and Hardening

- Unit-test ViewModels, result parsers, permissions state, and confidence filters.
- Test lifecycle and provider behavior with Android instrumentation where possible.
- Add Compose UI tests for permission, mode switching, and error states.
- Verify front-camera behavior on physical devices with:
  - Android API 26 or the final minimum SDK
  - a recent Android release
  - a front-camera-only device or emulator
- Test in low light, landscape, interrupted app state, no storage, and denied permissions.
- Run Android Lint and fix or document findings.
- Configure CI to build debug and run unit tests.

**Exit criteria:** the repository has repeatable tests and CI, and critical camera flows pass on a physical device.

### 10. Release Preparation

- Add privacy disclosures for camera, microphone, photo storage, and streaming data.
- Generate and document signing configuration for a release build.
- Keep secrets out of source control and CI logs.
- Add runtime crash reporting/analytics only with a disclosed opt-in or compliant privacy policy.
- Create a signed APK/AAB build and document installation.

**Exit criteria:** a release artifact is reproducible and app permissions match the privacy disclosures.

## Implementation Order

1. Gradle project and app shell
2. Camera permission and lifecycle
3. Front-camera preview
4. Photo capture
5. QR scanning
6. Object detection
7. Live streaming integration
8. Camera mode UI
9. Tests, lint, and CI
10. Release preparation

## Open Decisions

- Confirm Android minimum SDK and target SDK policy.
- Confirm the live streaming protocol, destination provider, signaling API, and authentication model.
- Decide whether live streaming includes microphone audio in the first release.
- Decide whether the object detection model is bundled or downloaded on demand.
- Decide whether rear-camera support is required or the app should remain front-camera-only.

## Definition of Done

- A fresh clone builds successfully with the documented Gradle command.
- A user can grant camera permission and see the front-camera preview.
- QR, photo, live, and object-detection modes are implemented and testable.
- Live streaming operates against the agreed endpoint and protocol.
- Captures are stored in the system photo library.
- The app handles denied permissions and unavailable cameras without crashing.
- Unit, Compose UI, instrumentation, lint, and CI checks pass as applicable.
