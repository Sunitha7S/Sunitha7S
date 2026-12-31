# Hi, I'm Sunitha

I build practical software with Python, mostly around document search,
computer vision, and small tools that save people repetitive work. I finished
my B.Tech in Computer Science in 2026, after a diploma in Electronics and
Communication Engineering, so I tend to care as much about how a system runs
as about the model inside it.

## Things I've built

**[rag-compliance-assistant](https://github.com/Sunitha7S/rag-compliance-assistant)**
A question-answering service over GDPR and EU AI Act documents. It compares
keyword, vector and hybrid retrieval on a bilingual evaluation set, answers
only from the documents it retrieved, and shows its sources — or abstains
when the corpus cannot support an answer. A regression check in CI guards
retrieval quality when I change something. German questions retrieve the
right article with the multilingual embedder; answering them in German needs
the optional LLM backend, and the README says so plainly.

**[deepfake-platform](https://github.com/Sunitha7S/deepfake-platform)**
An image and video analysis service built with FastAPI. Uploads go through a
job queue, results come back with the model version and settings recorded,
and the inference layer can run ONNX weights with a checksum check before it
starts. I wrote a small baseline classifier too, mainly as a floor to compare
against.

**[YOLO-PPE](https://github.com/Sunitha7S/YOLO-PPE)**
Safety-gear detection for construction sites — helmets and safety vests,
including the missing-gear cases — using YOLO with a Django dashboard that
logs detections as they happen. It is based on an MIT-licensed project by
ApyCoder, whose weights came with it. The training folder has my dataset
preparation, training and evaluation scripts, including the precision/recall
and mAP calculation.

**[Multimodal-Deepfake-detector](https://github.com/Sunitha7S/Multimodal-Deepfake-detector)**
DeepTrust, a media-checking interface built with React and TypeScript. A
vision model inspects an uploaded image and returns a trust score with
findings and flagged regions, shown next to the score instead of as one
bare number. There is no trained deepfake model in it yet, and some panels
are interface visualisations rather than independent measurements — the
README is explicit about which.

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
