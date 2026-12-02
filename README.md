# Live Face Recognition (single photo)

Real-time face recognition that runs entirely in your browser. Upload **one photo** of yourself, enter a name, start the webcam, and the app draws a box around your face and labels it live.

Everything happens on your device. No photo, video frame or embedding is uploaded anywhere.

## Features

- Enroll one person from a single photo, with a custom name
- Live webcam recognition with a box, name label and match distance (`d`) per face
- Handles several faces in the frame at once; anyone who isn't the enrolled person shows as **Unknown**
- Adjustable strictness slider (τ)
- Works offline once loaded (models are bundled), no backend and no build step

> **Note:** the enrolled face is kept in memory only. Reloading the page clears it, so you re-enroll each session.

## Run locally

The camera only works on `localhost` or HTTPS, so don't open `index.html` by double-clicking it. Start a small local server instead:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in Chrome, Edge or Firefox.

1. Type a name.
2. Upload one clear, front-facing photo and click **Enroll face**.
3. Click **Start camera** and allow camera access.

## Deploy

It's a static site, so any static host works:

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root
- **Netlify:** drag the project folder onto <https://app.netlify.com/drop>
- **Cloudflare Pages / Vercel:** upload or import the repo

Hosts provide HTTPS automatically, which the camera requires.

## How it works

```
frame ──► Tiny Face Detector ──► 68-point landmarks (alignment)
      ──► ResNet-style CNN ──► 128-D embedding f(x)
      ──► d = ‖f(live) − f(enrolled)‖₂  ──► match if d < τ
```

| Stage | Input → Output |
|---|---|
| Detect | video frame → face boxes |
| Align | box → aligned crop `[3, 150, 150]` |
| Embed | crop → vector `[128]` |
| Match | Euclidean distance to the enrolled vector |

Faces of the same person land close together in embedding space, so recognition reduces to a distance check.

- **τ (strictness):** default `0.55`. Lower = fewer false matches but more misses. Higher = the opposite. `0.6` is the common library default.
- **Single photo trick:** the photo is embedded twice, as-is and mirrored, and the closer of the two is used. This makes one photo a bit more robust to head angle.

## Tips and limitations

- Use a bright, front-facing photo with one person in it. Lighting and pose changes raise the distance.
- One reference photo is a weak gallery. Expect occasional "Unknown" results, especially with glasses, hats or strong side lighting.
- There is **no liveness check**, so a printed photo or a screen can fool it. Don't use this to protect anything sensitive.
- Accuracy varies across demographic groups in most face recognition models. Test before relying on it.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Camera unavailable" | Allow camera access in the address bar and close other apps using the webcam |
| "No face found" when enrolling | Use a brighter, front-facing, single-person photo |
| You show as Unknown | Move the slider right, improve lighting, or re-enroll with a better photo |
| Someone else matches | Move the slider left (lower τ) |
| Page stuck on "Loading models…" | Serve it over `http://localhost` (not `file://`) and check the `models/` and `vendor/` folders are present |

## Python version (optional)

`face_recognition_live.py` is an OpenCV + PyTorch version that reads the local webcam, using [facenet-pytorch](https://github.com/timesler/facenet-pytorch).

```bash
pip install facenet-pytorch opencv-python pillow
python face_recognition_live.py --photo me.jpg --name "Alex"
```

Keys: `q` quit, `[` stricter, `]` looser. Default threshold is `0.9` on L2-normalized 512-D embeddings.

## Privacy

Face embeddings are biometric data. Get consent before enrolling anyone, and don't use this to identify people who haven't agreed to it.

## Credits

- Browser version: [@vladmandic/face-api](https://github.com/vladmandic/face-api) (MIT)
- Python version: [facenet-pytorch](https://github.com/timesler/facenet-pytorch) with VGGFace2 weights. Check the license terms before any commercial use.
