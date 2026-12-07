## Hair Classifier (ONNX)

- This is a homework to satisfy the ML Zoomcamp course by DataTalks.Club, cohort 2026 (Homework 9, serverless deep learning).
- In this homework, we were given a hair classifier model and a handler that works with AWS Lambda. We put them in a Lambda container and ran it locally. I did not deploy it to AWS, because that part is optional.
- The model and the sample image are frozen with SHA-256 checksums, so everyone gets the same results.
- A hair classifier ONNX is a machine learning model that looks at a picture and decides if the hair is straight or curly. It was exported into the ONNX (Open Neural Network Exchange) format, so it can run in many places.
- The model takes an image URL and returns `straight_probability` and a true/false `straight` answer.

## How to run it

1. Download `hair_classifier_v1.onnx`, `hair_classifier_v1.onnx.data` and `sample.jpeg` with the commands from the homework. Check them against `asset_manifest.json`. The model files are not in this repo.
2. Build the container and run it:
   `docker build -t mlzoomcamp-2026-serverless .`
   `docker run --rm -p 9000:8080 mlzoomcamp-2026-serverless`
3. In another terminal, send a request with `python invoke.py`.

## What I learned

- Test the container on my own computer first, so I know the model and handler work before putting anything on AWS.
- On Windows, some commands from the homework need changes. For example, `curl` in PowerShell is different, so I used Git Bash or Python.
- Small typos can break things, so make sure to check the name first.
