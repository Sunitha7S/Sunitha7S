# Hi, I'm Sunitha

I build practical software with Python, mostly around document search,
computer vision, and small tools that save people repetitive work. I finished
my B.Tech in Computer Science in 2026, after a diploma in Electronics and
Communication Engineering, so I tend to care as much about how a system runs
as about the model inside it.

## Things I've built

**[rag-compliance-assistant](https://github.com/Sunitha7S/rag-compliance-assistant)**
A question-answering service over GDPR and EU AI Act documents, in English
and German. It combines keyword and vector search, answers only from the
documents it retrieved, and shows its sources. There's an evaluation set and
a regression check in CI so retrieval quality doesn't quietly slip when I
change something.

**[deepfake-platform](https://github.com/Sunitha7S/deepfake-platform)**
An image and video analysis service built with FastAPI. Uploads go through a
job queue, results come back with the model version and settings recorded,
and the inference layer can run ONNX weights with a checksum check before it
starts. I wrote a small baseline classifier too, mainly as a floor to compare
against.

**[YOLO-PPE](https://github.com/Sunitha7S/YOLO-PPE)**
Safety-gear detection for construction sites — helmets, vests, gloves and
masks — using YOLO with a Django dashboard that logs violations as they
happen. The training folder has my dataset preparation, training and
evaluation scripts, including the precision/recall and mAP calculation.

**[Multimodal-Deepfake-detector](https://github.com/Sunitha7S/Multimodal-Deepfake-detector)**
DeepTrust, a media-checking interface that looks at more than one signal at
a time — the image itself, facial structure, video frames and audio — and
explains where the signals agree or disagree instead of giving one bare
score. Built with React and TypeScript.

**[excel-word-jd-generator](https://github.com/Sunitha7S/excel-word-jd-generator)**
A tool that turns rows in an Excel sheet into formatted Word documents. It
started as a fix for a very repetitive manual task and grew proper structure:
separate modules for reading the sheet and writing the document, plus tests
and a CSV checker so bad input gets caught before generation.

## What I work with

Python, FastAPI, PyTorch, OpenCV, scikit-learn, SQL, Docker, Git, React and
TypeScript. I like readable code, honest READMEs, and tests that actually
run.

## Currently

Learning in public, mostly by finishing things properly — better evaluation,
better error handling, and documentation that says what a project does and
doesn't do.
