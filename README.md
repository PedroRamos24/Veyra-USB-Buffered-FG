# Veyra – USB Compatibility Edition

> [!IMPORTANT]
> This is an unofficial modification of Veyra 2.2.1.
> This project is not affiliated with or endorsed by the original developers.
>
> **Original project:** [Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo)
>
> **Official downloads:** [Veyra Releases](https://github.com/Likely7/Veyra-NRVideo/releases)
>
> All credit for the original application goes to its respective developers.

<div align="center">

<img src="assets/veyra-wordmark-sun.gif" alt="Veyra" width="480">

### USB Compatibility Edition

**Enhanced Frame Generation for Generic USB Capture Cards**

Based on Veyra 2.2.1

[Download Modified Version](https://github.com/PedroRamos24/Veyra-USB-Buffered-FG/releases/latest) · [Original Project](https://github.com/Likely7/Veyra-NRVideo) · [Official User Guide](https://github.com/Likely7/Veyra-NRVideo/wiki)

</div>

---

## About this modification

Veyra – USB Compatibility Edition is an unofficial modification
of Veyra designed to improve frame generation compatibility with
capture cards and video sources that experience irregular frame
pacing, regardless of their brand or price range.

This project is not intended to replace the original Veyra
application, but rather to make its video enhancement capabilities
more accessible to users who:

- Cannot currently afford a high-end capture card.
- Are satisfied with the performance of a generic or budget-friendly
  capture card.
- Experience occasional or persistent frame pacing issues with
  their existing capture card, regardless of its quality or price.
- Want to experience frame generation and resolution upscaling
  before deciding whether to invest in better capture hardware.

A capture card capable of delivering 1080p at 30 FPS with reasonably
low latency may already be sufficient to enjoy gameplay upscaled
to 1440p with frame generation targeting 60 FPS.

However, a high-quality capture card may provide more consistent
frame pacing, lower capture latency and better overall image quality.

If your capture card delivers stable frame pacing, using the
original Veyra application is recommended.

This modification does not repair hardware defects or eliminate
capture device limitations. Instead, it provides greater tolerance
to irregular frame delivery.

The goal of this project is to provide an accessible and flexible
alternative for users experiencing unstable video input.

**Original project:**
[Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo)

## Test Environment & Capture Configuration

This modification was tested under the following conditions:

- **GPU:** NVIDIA GeForce RTX 5070 Ti
- **Video source:** Nintendo Switch 2
- **Capture device:** Generic USB 2.0 capture card
- **Video input device:** USB2 Video
- **Input resolution:** 1920 × 1080 (1080p)
- **Input frame rate:** 30 FPS
- **Pixel format:** MJPEG Progressive
- **Target output resolution:** 2560 × 1440 (1440p)
- **Target output frame rate:** 60 FPS

<div align="center">
  <img src="assets/comparison/capture1.png" alt="Generic USB capture card configuration" width="650">
</div>

### Target experience

The goal is to achieve a 1440p 60 FPS gaming experience
from a 1080p 30 FPS capture source.

- **Resolution upscaling (1080p → 1440p):** Uses Veyra's
  original Super Resolution capabilities, which remain unmodified.
- **Frame generation (30 FPS → 60 FPS):** Modified to improve
  tolerance to irregular frame arrival intervals.

Although Veyra marks the selected pixel format as "not
recommended", this modification allows frame generation
to continue despite irregular input warnings under the
tested conditions.

Results may vary depending on the capture device,
frame generation backend and input stability.

## Before & After Comparison

Both versions were tested using the same generic USB capture card, hardware and frame generation settings.

### Original Veyra 2.2.1

❌ **Frame generation suspended**

Irregular input prevents frame generation from operating.

https://github.com/user-attachments/assets/99841624-03c5-4aa3-9a5a-18ddbfd4da47

---

### Veyra – USB Compatibility Edition

✅ **Frame generation active**

Frame generation continues despite the irregular input warning.

https://github.com/user-attachments/assets/6a2a9170-9cde-4462-bb7a-3db56c48f92f

> The irregular input warning remains visible in the modified version. However, frame generation continues to operate despite inconsistent frame arrival intervals under the tested conditions.

## Should you upgrade your capture card?

A generic capture card combined with this modification may be
sufficient for casual gaming, single-player games and users
who are comfortable with some additional latency.

However, upgrading to a higher-quality capture card is recommended
if you are looking for:

- Lower capture latency.
- More consistent frame delivery.
- Better image quality.
- Higher native capture resolutions and frame rates.
- Better frame generation stability.

This modification cannot remove the physical limitations of
your capture hardware.
