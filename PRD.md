# AirType — Gesture-Based Keyboard Input for iOS

## Product Requirements Document (PRD)

**Version:** 1.0
**Last Updated:** 2026-02-17
**Status:** Draft

---

## 1. Overview

AirType is an iOS utility that recognizes hand gestures to simulate keyboard typing. Users place their phone on a stand with the front-facing camera pointed at their hands, then type on a physical surface (or in the air). The app detects individual finger taps, maps them to keys on a virtual QWERTY layout, and produces text input — functioning as a hands-free, camera-based keyboard.

### 1.1 Vision

Replace or supplement the on-screen keyboard with a natural hand-tracking input method that works with any flat surface as a typing area. The user's hands become the keyboard.

### 1.2 Target Users

- Accessibility users who have difficulty with touchscreen keyboards
- Power users seeking alternative input methods
- Developers and hobbyists interested in gesture-based HCI
- Anyone who wants to type without touching a screen

---

## 2. Physical Setup

```
        ┌─────────────┐
        │   iPhone/    │  ← propped up on stand,
        │    iPad      │     front camera facing user
        │  (camera ●)  │
        └──────┬──────┘
               │ camera FOV
               ▼
    ┌─────────────────────┐
    │   flat surface      │  ← desk, table, or air
    │   (typing area)     │
    │                     │
    │  🖐️           🖐️   │  ← both hands in view
    └─────────────────────┘
```

- **Camera:** Front-facing (selfie) camera
- **Orientation:** Device propped upright on a stand or leaning surface
- **Hands:** Both hands visible to the camera, fingers pointing away from device
- **Surface:** User taps on a desk/table surface; air-typing is a secondary mode

---

## 3. Architecture

### 3.1 Why Not a Keyboard Extension?

iOS Custom Keyboard Extensions **cannot access the camera** — this is a hard platform restriction that even "Full Access" mode does not lift. Gboard and other third-party keyboards face the same constraint. Therefore, a native keyboard extension cannot perform real-time hand tracking.

### 3.2 Chosen Architecture: Standalone App (v1)

For v1, AirType is a **standalone app** that provides its own text editing surface. Users type via hand gestures, then share/copy the resulting text to other apps.

```
┌──────────────────────────────────────────────┐
│                 AirType App                  │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │         Camera Feed (live)           │    │
│  │    Hand landmarks overlay shown      │    │
│  └──────────────────────────────────────┘    │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │  Virtual Keyboard (read-only viz)    │    │
│  │  Shows which key is being pressed    │    │
│  └──────────────────────────────────────┘    │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │  Text Input Box                      │    │
│  │  "Hello worl|"                       │    │
│  │                      [Copy] [Share]  │    │
│  └──────────────────────────────────────┘    │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │  Word Predictions:  [world] [work]   │    │
│  └──────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
```

### 3.3 Stretch Goal: Keyboard Extension with IPC (v2)

A future version may add a keyboard extension that receives inferred keystrokes from the container app via IPC (App Groups + Darwin notifications). This is most viable on iPad with Split View, where both the container app (running the camera) and the target app can be visible simultaneously.

### 3.4 Component Diagram

```
┌─────────────────────────────────────────────────────┐
│                    AirType App                      │
│                                                     │
│  ┌─────────────┐    ┌──────────────────────────┐    │
│  │   Camera     │───▶│   Hand Pose Detection    │    │
│  │   Manager    │    │   (VNDetectHumanHand-    │    │
│  │ (AVCapture)  │    │    PoseRequest or        │    │
│  └─────────────┘    │    MediaPipe / ASL Model) │    │
│                      └───────────┬──────────────┘    │
│                                  │                   │
│                                  ▼                   │
│                      ┌──────────────────────────┐    │
│                      │   Gesture Classifier     │    │
│                      │   - Tap detection        │    │
│                      │   - Finger identification│    │
│                      │   - Key mapping          │    │
│                      └───────────┬──────────────┘    │
│                                  │                   │
│                                  ▼                   │
│                      ┌──────────────────────────┐    │
│                      │   Text Engine            │    │
│                      │   - Character insertion  │    │
│                      │   - Word prediction      │    │
│                      │   - Autocorrect          │    │
│                      └───────────┬──────────────┘    │
│                                  │                   │
│                                  ▼                   │
│                      ┌──────────────────────────┐    │
│                      │   UI Layer               │    │
│                      │   - Camera preview       │    │
│                      │   - Virtual keyboard viz │    │
│                      │   - Text input display   │    │
│                      │   - Word suggestions     │    │
│                      └──────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

---

## 4. Hand Tracking & Gesture Detection

### 4.1 Model Strategy (Layered Approach)

The system uses a layered model approach, prioritizing accuracy for surface-tap detection:

| Layer | Purpose | Model Options | Notes |
|-------|---------|---------------|-------|
| **Hand Pose Estimation** | Detect 21 joint landmarks per hand | Apple Vision (`VNDetectHumanHandPoseRequest`), Google MediaPipe, or pre-trained ASL hand pose model via CoreML | ASL-pretrained models preferred for fine-grained finger pose accuracy |
| **Tap Gesture Detection** | Classify when a finger "taps" the surface | Custom classifier on top of pose data (finger-tip y-velocity, distance-to-surface heuristics) | Trained or rule-based |
| **Key Mapping** | Map tap location to QWERTY key | Spatial mapping of finger positions relative to a calibrated hand layout | Calibration-dependent |

### 4.2 ASL-Pretrained Models

Pre-trained ASL (American Sign Language) recognition models are strong candidates for the hand pose estimation layer because:

- They are trained on large datasets of fine-grained hand poses
- They excel at distinguishing individual finger positions and flexion states
- Open-source options exist (e.g., models on Hugging Face, TensorFlow Hub) that can be converted to CoreML
- They provide higher accuracy for per-finger state classification than general-purpose hand pose models

The ASL model would be used **for pose estimation only** — not for letter recognition via sign language. The detected poses feed into the tap detection and key mapping layers.

### 4.3 Candidate Open-Source Models

| Model | Source | License | Conversion Path |
|-------|--------|---------|-----------------|
| Google MediaPipe Hands | Google | Apache 2.0 | Native iOS SDK available |
| ASL Fingerspelling (Kaggle/TF) | Kaggle competitions | Various open | TFLite → CoreML via coremltools |
| SignLanguageNet variants | GitHub / academic | MIT / Apache | PyTorch → ONNX → CoreML |
| Hand pose models on Hugging Face | Community | Various | Export to CoreML |

**Fallback:** Apple's `VNDetectHumanHandPoseRequest` can serve as the baseline if no open-source model meets accuracy requirements. It is not open-source but is free, on-device, and private.

### 4.4 Tap Detection Logic

Surface-tap detection is the core interaction model. A "tap" is detected when:

1. A fingertip's **y-position** (relative to camera frame) moves downward past a threshold velocity
2. The fingertip **decelerates sharply** (indicating contact with a surface)
3. The finger was previously in a **raised state** (to prevent repeated triggers)
4. A **debounce window** (~80ms) prevents double-registration

```
Finger state machine:
   IDLE ──(finger rises)──▶ RAISED ──(downward velocity)──▶ TAPPING ──(deceleration)──▶ TAP_REGISTERED ──(debounce)──▶ IDLE
```

### 4.5 QWERTY Key Mapping

After calibration (see Section 6), each finger is assigned a home-row key position. Key mapping uses the spatial relationship between fingers:

```
Left Hand:                    Right Hand:
┌─────┬─────┬─────┬─────┐    ┌─────┬─────┬─────┬─────┐
│  Q  │  W  │  E  │  R  │    │  U  │  I  │  O  │  P  │
├─────┼─────┼─────┼─────┤    ├─────┼─────┼─────┼─────┤
│  A  │  S  │  D  │  F  │    │  J  │  K  │  L  │  ;  │
├─────┼─────┼─────┼─────┤    ├─────┼─────┼─────┼─────┤
│  Z  │  X  │  C  │  V  │    │  M  │  ,  │  .  │  /  │
└─────┴─────┴─────┴─────┘    └─────┴─────┴─────┴─────┘
 pinky  ring  mid  index      index  mid  ring  pinky

Thumbs: Space (either), Backspace (left), Enter (right)
T, G, B = left index reach     Y, H, N = right index reach
```

The key assigned to a tap is determined by:
1. **Which finger** tapped (identified by joint chain from hand pose)
2. **Relative position** of the fingertip vs. its home-row calibrated position (above = top row, home = middle row, below = bottom row)
3. **Lateral offset** for reach keys (T/G/B, Y/H/N)

---

## 5. MVP Feature Set (v1)

### 5.1 In Scope

| Feature | Details |
|---------|---------|
| **Alphabetic input** | Keys a-z via surface tap detection |
| **Space** | Either thumb tap |
| **Backspace** | Left thumb tap (or dedicated gesture TBD) |
| **Enter/Return** | Right thumb tap (or dedicated gesture TBD) |
| **Both hands** | Simultaneous tracking of left and right hand |
| **Visual keyboard** | On-screen QWERTY visualization showing detected keypress highlights |
| **Text input display** | Text box showing typed characters with cursor |
| **Word prediction** | Top-3 word suggestions displayed above text input |
| **Copy/Share** | Copy typed text to clipboard or share via iOS share sheet |
| **Calibration** | Guided calibration flow at first launch and on-demand from settings |
| **Camera preview** | Live camera feed with hand landmark overlay |
| **Haptic feedback** | Subtle haptic tap on keypress detection |

### 5.2 Out of Scope (v1)

| Feature | Rationale |
|---------|-----------|
| Numbers and symbols | Deferred to v2; adds complexity to key mapping |
| Shift / Caps Lock | Deferred to v2; requires gesture design for mode switching |
| Keyboard extension | Camera access restriction; deferred to v2 with IPC architecture |
| Rear camera mode | Deferred; front camera is primary for v1 |
| Custom keyboard layouts (Dvorak, etc.) | Deferred to v2 |
| Multi-language support | Deferred; English only for v1 |
| Air-typing (no surface) | Secondary mode; may work with v1 tap detection but not optimized |

---

## 6. Calibration

### 6.1 Calibration Flow

Calibration maps the user's hand geometry to the virtual keyboard layout. It runs at first launch and can be re-triggered from settings.

**Steps:**

1. **Hand detection** — User places both hands in camera view; app confirms both hands are detected
2. **Home row positioning** — User places fingers on their typing surface in home-row position (ASDF / JKL;); app records the spatial positions of all 8 finger tips + 2 thumbs
3. **Reach test** — User taps each row (top, middle, bottom) with each finger so the system learns their reach range
4. **Thumb zones** — User taps each thumb to calibrate space/backspace/enter zones
5. **Confirmation** — App displays the inferred key layout overlaid on the camera feed; user confirms or re-calibrates

### 6.2 Calibration Data

Stored locally on device:

```swift
struct CalibrationProfile: Codable {
    let handSpan: Float              // distance between pinky and index (per hand)
    let fingerRestPositions: [Finger: CGPoint]  // home row positions
    let rowOffsets: [Row: Float]     // vertical offsets for top/middle/bottom rows
    let thumbZones: [Thumb: CGRect] // tap zones for space/backspace/enter
    let timestamp: Date
}
```

### 6.3 Adaptive Calibration

After initial calibration, the system continuously adjusts key boundaries based on:
- Typing patterns (if the user consistently hits slightly left of 'D', shift the boundary)
- Hand drift over time (hands may shift position during a session)

---

## 7. Word Prediction & Autocorrect

### 7.1 On-Device Language Model

A lightweight n-gram or small transformer-based language model runs on-device to provide:

- **Next-word prediction**: Top-3 suggestions displayed in a bar above the text input
- **Autocorrect**: If a typed sequence doesn't match any dictionary word, suggest the closest match
- **Disambiguation**: When the gesture classifier is uncertain between two keys (e.g., 'R' vs 'T'), use language model probability to resolve

### 7.2 Model Options

| Model | Size | Approach |
|-------|------|----------|
| **N-gram (trigram/4-gram)** | ~5-15 MB | Fast, low memory, good for next-word prediction |
| **Compressed GPT-2 / DistilGPT-2** | ~80-200 MB | Better context understanding, higher memory cost |
| **Apple NLLanguageRecognizer** | Built-in | Limited but free; can augment custom model |

**Recommendation for v1:** Start with an n-gram model for speed and memory efficiency. The prediction bar is a usability feature, not a core differentiator — it should not compromise the <100ms latency target.

### 7.3 Dictionary

- Bundle an English word frequency dictionary (~50K words, ~2 MB)
- User-added words persist locally
- No cloud dictionary sync in v1

---

## 8. Performance Requirements

| Metric | Target | Measurement |
|--------|--------|-------------|
| **End-to-end latency** | < 100ms | Time from physical tap to character appearing in text box |
| **Keystroke accuracy** | ≥ 95% | Correct key identified / total taps, measured during testing |
| **Hand tracking FPS** | ≥ 15 fps | Frames processed per second for hand pose estimation |
| **Tap detection precision** | ≥ 97% | True taps detected / (true taps + false positives) |
| **Tap detection recall** | ≥ 93% | True taps detected / (true taps + missed taps) |
| **App launch to ready** | < 3s | Time from app open to camera feed active and tracking |
| **Memory usage** | < 200 MB | Total app memory footprint during active tracking |
| **Battery impact** | < 15% / hour | Battery drain during continuous use |

### 8.1 Latency Budget

```
Camera frame capture:       ~8ms  (120fps capable, process at 30fps)
Hand pose inference:       ~30ms  (Vision framework on A14+ Neural Engine)
Tap detection logic:        ~5ms  (state machine on pose data)
Key mapping + prediction:  ~10ms  (spatial lookup + n-gram query)
UI update:                 ~16ms  (next frame at 60fps)
─────────────────────────────────
Total:                     ~69ms  (within 100ms budget)
```

---

## 9. Privacy & Data

| Principle | Implementation |
|-----------|----------------|
| **100% on-device processing** | All camera frames, hand pose data, and ML inference stay on device. No network calls for core functionality. |
| **No cloud telemetry** | No analytics or usage data sent externally in v1. |
| **Camera frames never persisted** | Frames are processed in memory and discarded. No images are saved to disk. |
| **Calibration data is local** | Stored in app sandbox, not synced to iCloud. |
| **User dictionary is local** | Custom words stored in app sandbox only. |
| **Camera permission** | Requested contextually on first use with clear purpose string. |

`NSCameraUsageDescription`: *"AirType uses the camera to track your hand movements for gesture-based typing. Camera images are processed on-device and never stored or transmitted."*

---

## 10. Supported Devices

| Device | Chip | Support Level |
|--------|------|---------------|
| iPhone 12+ | A14+ | Full support |
| iPhone 11 | A13 | Best-effort (may not meet latency target) |
| iPad Air (4th gen+) | A14+ | Full support |
| iPad Pro (2020+) | A12Z / M1+ | Full support (ideal with Split View for v2) |
| iPad (9th gen+) | A13+ | Best-effort |

**Minimum:** iOS 16.0 (for stable `VNDetectHumanHandPoseRequest` API and modern Swift concurrency)
**Recommended:** iOS 17.0+ (improved depth estimation, better Neural Engine scheduling)

---

## 11. Tech Stack

| Component | Technology |
|-----------|------------|
| **Language** | Swift (100%) |
| **UI Framework** | SwiftUI (primary) + UIKit (camera preview layer) |
| **Camera** | AVFoundation (`AVCaptureSession`, `AVCaptureVideoDataOutput`) |
| **Hand Tracking** | Apple Vision framework + optional CoreML model (ASL-pretrained or MediaPipe) |
| **ML Inference** | CoreML (for custom models), Vision framework (for Apple's hand pose) |
| **Word Prediction** | Custom n-gram model loaded into memory; CoreML if using a neural LM |
| **Persistence** | `UserDefaults` for settings, `Codable` + JSON files for calibration profiles |
| **Haptics** | `UIImpactFeedbackGenerator` |
| **Concurrency** | Swift async/await, `AsyncStream` for camera frame pipeline |
| **Min deployment** | iOS 16.0 |

---

## 12. Project Structure

```
AirType/
├── App/
│   ├── AirTypeApp.swift              # App entry point
│   └── AppState.swift                # Global app state
├── Camera/
│   ├── CameraManager.swift           # AVCaptureSession setup and frame delivery
│   └── CameraPreviewView.swift       # UIViewRepresentable for camera preview
├── HandTracking/
│   ├── HandPoseDetector.swift        # Vision framework hand pose detection
│   ├── HandLandmark.swift            # Data model for 21 hand joints
│   └── ASLModelBridge.swift          # CoreML bridge for ASL-pretrained model (optional)
├── GestureEngine/
│   ├── TapDetector.swift             # Finger tap state machine
│   ├── FingerIdentifier.swift        # Map joints to specific fingers
│   └── KeyMapper.swift              # Map finger + position to QWERTY key
├── TextEngine/
│   ├── TextBuffer.swift              # Manages typed text, cursor, edits
│   ├── WordPredictor.swift           # N-gram word prediction
│   ├── AutoCorrect.swift             # Spell correction
│   └── Dictionary.swift             # Word frequency dictionary
├── Calibration/
│   ├── CalibrationView.swift         # Guided calibration UI
│   ├── CalibrationManager.swift      # Calibration logic and storage
│   └── CalibrationProfile.swift      # Codable calibration data model
├── UI/
│   ├── MainView.swift                # Primary app screen
│   ├── VirtualKeyboardView.swift     # QWERTY keyboard visualization
│   ├── TextInputView.swift           # Text display + copy/share
│   ├── PredictionBarView.swift       # Word prediction suggestions
│   └── SettingsView.swift            # App settings
├── Utilities/
│   ├── HapticManager.swift           # Haptic feedback
│   └── FrameRateLimiter.swift        # Throttle inference to target FPS
└── Resources/
    ├── ngram_model.bin               # N-gram language model data
    ├── word_frequency.json           # English word frequency dictionary
    └── asl_hand_pose.mlmodel         # Optional: ASL-pretrained CoreML model
```

---

## 13. Milestones

### Phase 1: Foundation (Weeks 1-3)
- [ ] Xcode project setup with SwiftUI + AVFoundation
- [ ] Camera manager: front camera capture, frame delivery via `AsyncStream`
- [ ] Hand pose detection using `VNDetectHumanHandPoseRequest`
- [ ] Hand landmark overlay on camera preview
- [ ] Basic UI layout (camera view + text box)

### Phase 2: Gesture Engine (Weeks 4-6)
- [ ] Finger identification from joint data
- [ ] Tap detection state machine
- [ ] Calibration flow (home row + row offsets)
- [ ] QWERTY key mapping from calibrated finger positions
- [ ] Virtual keyboard visualization with highlight on tap

### Phase 3: Text & Polish (Weeks 7-9)
- [ ] Text buffer with cursor, backspace, enter
- [ ] N-gram word predictor integration
- [ ] Autocorrect / disambiguation layer
- [ ] Prediction bar UI
- [ ] Haptic feedback on keypress
- [ ] Copy / share sheet integration

### Phase 4: Accuracy & Performance (Weeks 10-12)
- [ ] Evaluate and integrate ASL-pretrained CoreML model
- [ ] Adaptive calibration (drift correction)
- [ ] Performance profiling and optimization (latency, memory, battery)
- [ ] Accuracy testing against 95% target
- [ ] iPad layout adaptation
- [ ] Beta testing

---

## 14. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| **95% accuracy not achievable with pose-only detection** | High | Medium | Layer in word prediction / autocorrect to boost effective accuracy; consider MediaPipe or ASL model for better pose estimation |
| **Surface-tap detection unreliable on different surfaces** | High | Medium | Calibration step includes surface test; adaptive thresholds per user; fall back to velocity-only detection |
| **<100ms latency not achievable with heavy model** | Medium | Low | Budget allocates 69ms; can reduce hand tracking to 15fps; n-gram model is fast |
| **Camera FOV too narrow for both hands** | Medium | Medium | Recommend device placement distance during calibration; iPad's wider camera helps |
| **User hand drift during session** | Medium | High | Adaptive recalibration runs continuously in background |
| **App Store rejection for camera usage** | Low | Low | Camera is the core feature of the app (not a keyboard extension); clear privacy description |
| **Battery drain during continuous use** | Medium | Medium | Throttle inference FPS; use Neural Engine (not GPU); display dimming option |

---

## 15. Success Metrics

| Metric | Target (v1 launch) |
|--------|---------------------|
| Keystroke accuracy (raw, before autocorrect) | ≥ 95% |
| Keystroke accuracy (after autocorrect) | ≥ 98% |
| Words per minute (experienced user after calibration) | ≥ 15 WPM |
| Calibration completion rate | ≥ 90% of first-time users |
| Session length (median) | ≥ 5 minutes |
| App crash rate | < 1% of sessions |

---

## 16. Open Questions

1. **Thumb gesture disambiguation**: How to reliably distinguish left thumb (backspace) from right thumb (enter) when hands are close together?
2. **ASL model licensing**: Which specific open-source ASL model best balances accuracy, size, and license compatibility?
3. **Air-typing mode**: Should v1 attempt to support typing without a surface, using only finger velocity for tap detection? (Lower accuracy expected)
4. **Accessibility**: Should the app itself be fully accessible (VoiceOver compatible), given its target audience may include accessibility users?
5. **Onboarding**: How much tutorial/practice typing should the onboarding flow include before real use?
