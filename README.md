# VR-VLA

This repository owns the VR/HMD preprocessing pipeline and keeps OmniVLA vendored as a submodule.

## Layout

- `src/vr_vla/...`: first-party VR/HMD preprocessing code
- `third_party/omnivla/...`: OmniVLA training-side integration

## Install

```powershell
pip install -e .
pip install -e third_party/omnivla
```

## Preprocess Unity HMD data

```powershell
vr-vla-preprocess-hmd --input-root "D:\path\to\trajectory_captures" --output-root "D:\path\to\processed_vr_hmd"
```
