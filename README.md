# Real-Time Facial Age Estimation

![Mobile camera controls before starting a session](preview.webp)

## Camera controls and interpretation

Open the site over HTTPS or localhost and choose Start camera. Model loading and camera permission begin on request. Stop camera releases the video tracks and clears tracking history. Hidden tabs skip inference, but the camera can stay active until stopped.

The percentage reflects face detection confidence. It is unrelated to accuracy of the estimated age or gender. Each track can accept only one detection per frame. Check two people side by side and test stopping during an inference cycle. Never use the result for identity checks or age restrictions.

A browser-based computer-vision experiment that detects faces and estimates age and gender locally using face-api.js.

## Highlights

- Local browser processing
- SSD MobileNet face detection
- Age/gender estimation
- Temporal smoothing with median filtering and EMA
- Responsive webcam UI
- Camera lifecycle cleanup
- Graceful model and detection failure handling

## Important limitations

The estimates are **probabilistic**, not measurements of a person's actual age or identity. Results can vary substantially with lighting, pose, camera quality, occlusion, training-data limitations and model bias.

The project should be described as **facial age estimation**, not an accurate age calculator.

## Privacy

Camera frames are intended to remain in the browser. No account or server-side image processing is required.

See [SECURITY.md](SECURITY.md).

## Local development

```bash
git clone https://github.com/suryaprabhaz/live-age-calculator.git
cd live-age-calculator
python -m http.server 5500
```

Open `http://localhost:5500` and grant camera permission.

## Author

[@suryaprabhaz](https://github.com/suryaprabhaz)
