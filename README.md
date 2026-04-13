# Cancelable and Privacy-Preserving Biometrics using Image Processing

A beginner-friendly Python project that demonstrates how to protect biometric data (face/iris image) using:
- Image preprocessing with OpenCV
- Cancelable transformation (XOR with key-derived matrix)
- One-way template protection using SHA-256 hashing

This project is designed to run in Google Colab through a Jupyter notebook.

## Project Goal

Given a biometric image, the notebook:
1. Preprocesses the image (grayscale + fixed resize)
2. Applies a cancelable transformation
3. Converts the transformed template to bytes
4. Creates a SHA-256 hash for secure storage/matching
5. Demonstrates matching and revocability logic

## Why This Project Is Important

- Privacy-preserving: Raw biometric image is not used as the stored template.
- Cancelable: If template is compromised, change the key and regenerate a new template.
- Beginner-friendly: No deep learning, only core image processing and hashing.

## Tech Stack

- Python 3
- OpenCV
- NumPy
- hashlib
- Matplotlib
- Google Colab file upload utility

## Repository Structure

project/
├── main.ipynb
├── README.md
├── Australian-actor-Chris-Hemsworth-2019.webp
├── GNLZZGG002293R9.jpg
└── images.jpeg

Note:
- You can use any of the included images for demo uploads in Colab.
- You can add more sample images if needed.

## How To Run (Google Colab)

1. Open Google Colab.
2. Upload main.ipynb from this repository.
3. Run cells in order from top to bottom.
4. In the first upload step, upload biometric image 1.
5. In matching demo step, upload biometric image 2.

## Notebook Flow

1. Intro and core concepts
2. Install and import libraries
3. Upload first image
4. Preprocessing (grayscale + resize)
5. Cancelable transformation
6. Visual summary (original, grayscale, transformed)
7. Hash generation (SHA-256)
8. Revocability demo (key=123 vs key=456)
9. Matching demo with interpretation
10. Conclusion (advantages, limitations, future scope)

## Key Demonstrations

### 1) Visual Results
The notebook displays:
- Original image
- Grayscale processed image
- Transformed image

### 2) Revocability (Core Requirement)
For the same image:
- Transform with key 123 -> hash A
- Transform with key 456 -> hash B
- hash A and hash B are different

This proves templates are cancelable and can be reissued.

### 3) Matching Logic
The notebook explains and prints:
- Same image + same key -> same hash
- Different image + same key -> different hash
- Same image + different key -> different hash

## Security Notes

- SHA-256 is one-way, so hashes are not directly reversible to original images.
- Security depends on protecting transformation key/token.
- This is a teaching demo, not a production biometric system.

## Limitations

- Exact hash matching is strict and sensitive to small image differences.
- Basic preprocessing only; no advanced alignment or illumination normalization.
- No deep feature extraction (intentionally avoided for simplicity).

## Future Scope

- Add stronger image normalization/alignment.
- Add robust feature extraction before hashing.
- Add error-tolerant similarity matching in transformed domain.

## How To Push To GitHub

Run these commands from the project folder:

```bash
git init
git add .
git commit -m "Add cancelable biometrics Colab project"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

If repository is already initialized, use:

```bash
git add .
git commit -m "Update notebook and README"
git push
```

## Submission Tip

When presenting to teacher/evaluator, highlight these three outputs first:
1. Visual pipeline (original -> grayscale -> transformed)
2. Revocability proof (same image, different key, different hash)
3. Matching interpretation (all three logic cases)
