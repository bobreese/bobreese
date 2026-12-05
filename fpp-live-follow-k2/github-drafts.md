# Drafts for pgianotto/fpp-live-follow (not posted yet)

Two issues: (1) the camera-lag bug, which affects every setup, and (2) the body-camera / torso / glide-home feature request.

---

## Issue 1: bug

**Title:** Tracking reacts to a picture 1.5–2 s old: `_cam_loop` processes the oldest buffered frame

### Summary

`_cam_loop()` reads one frame, runs the tracker on it, then reads the next. The camera delivers 30 fps but mediapipe only manages a few detections per second on a Pi 4. So each `read()` returns the oldest frame in the V4L2 driver queue rather than the newest, and the servos steer toward where the person was well over a second ago. The servos overshoot and swing back and forth around the person instead of settling.

### Environment

- Raspberry Pi 4, FPP `10.x-master-3444-gce243a092`, K2-Pi-Servo cape
- fpp-live-follow `486706b` (core library `bcf0bbba`)
- EMEET SmartCam C960, 640×480

### Evidence

Logging `/api/status` at about 3 Hz while standing still in front of the animatronic, the subject's x position correlated with the servo angle best (r = 0.98) when shifted by **1.75 s** (r = −0.22 with no shift). The servo swung between about 67° and 169°, losing only about half its swing over 15 s.

### Fix (working locally)

- A grabber thread calls `read()` continuously and keeps only the newest frame plus the time it was grabbed. `_cam_loop` waits for a new frame and processes that one.
- `CAP_PROP_BUFFERSIZE` is set to 1, best effort, since not every backend honours it.
- A generation counter stops old threads after `reload_config()` or camera release/restore, so two threads never read the same capture.

After the change, the same walk-past test locks on in about 2 s with no overshoot. CPU goes up slightly because frames are decoded at the camera's full rate, but temperature stayed at 64 °C with `get_throttled=0x0`.

---

## Issue 2: feature

**Title:** Tracking drives the head to its limits when the camera isn't on the head; add camera-mount mode and optional torso servo

### Summary

`LiveTrackingMode._step()` is a closed loop on the head: it keeps turning pan/tilt until the subject is centered in the frame. That only works when the camera turns with the head. If the camera is fixed to the body (or the scene), turning the head never changes the picture. The error never shrinks, so pan and tilt run to their min/max and stay there. Tilt is especially bad, because the subject is rarely vertically centered within the deadzone.

### Environment

- Raspberry Pi 4, FPP `10.x-master-3378-g4ec27d33a`, K2-Pi-Servo cape
- fpp-live-follow `486706b` (core library `bcf0bbba`)
- EMEET SmartCam C960 mounted on the animatronic's chest (it turns with the torso, not the head)
- Head pan/tilt servos plus a separate torso rotation servo

### Steps to reproduce

1. Mount the camera on the body rather than the head.
2. Start tracking (`fpp_overlay`, Always On) and stand to one side, slightly above or below camera center.
3. The head turns toward you and keeps going until it hits its limit, even after it's pointing at you. Tilt does the same.

### Proposed change (working locally)

A `camera_mount` setting (`head` = current behavior, the default; `body` = camera fixed to the torso or scene) and a `BodyCamTrackingMode(LiveTrackingMode)` that overrides `_step()`:

- **Torso (optional third servo, `channel_torso`):** this is the axis that actually moves the camera. Each new detection sets a torso *position*: the torso angle when that frame was captured, plus `(x − 0.5) × camera_hfov × 0.8`. The servo then moves there at up to `servo_torso_speed` °/s. Steering at a rate from the last error instead keeps turning between detections (about 5/s), and the torso overshoots. A `camera_hfov` setting (default 70) converts frame position to degrees. On this build the right value was 140, because the torso turns less than the servo angle suggests.
- **Head pan/tilt:** open loop, aimed from the subject's position in the frame: `center + head_aim × 2 × (pos − 0.5)`, rate-limited by each servo's speed. As the torso catches up, the subject drifts to the middle of the frame and the head eases back to center ("head leads, body follows").
- The pan/tilt invert settings apply to the head only. `LiveTrackingMode.update()` flips `sx` for pan invert, so the torso loop undoes that flip. Without that, ticking Pan Invert also reversed the torso and sent it to its end stop.
- `stop_tracking()` and `_handle_overlay_release()` delete the torso overlay along with pan and tilt.
- `/api/status` also reports `torso` and `subject_x`, which made tuning much easier.

For a head-mounted camera with a torso servo, the torso simply follows a share (`torso_follow`) of the head's pan offset.

UI: a Camera Mount select, a Camera FOV input, a Return Speed input, Head Aim pan/tilt inputs, a Torso column in the servo table, and a Torso Channel select with a None option.

### Also: glide back to center when the person leaves

Today the overlays are deleted as soon as the subject is lost, so a servo whose Zero Behavior is "Center" snaps home at full speed. With a `return_speed` setting (°/s, default 20), after `follow_release_timeout` the head and torso glide to center at that rate and the overlays are released only once they arrive. Each step uses the real elapsed time, because the overlay writes make a 30 Hz pass take longer than its sleep. Stop Tracking glides the same way unless a sequence is playing. `/api/status` reports `gliding_home`.

Happy to open a PR with all of this, or a separate one for the camera-lag fix in Issue 1.
