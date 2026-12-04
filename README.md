# VideoMind

VideoMind is an experimental collection of vision-language model (VLM) demos for image and video understanding. It brings together model-specific Jupyter/Colab notebooks and two small Gradio apps, with examples covering visual question answering, OCR, and image captioning. The repository focuses on running pretrained models for inference and experimentation; it does not provide a model-training pipeline.

## Features

- Explore notebooks for Aya Vision, Florence-2, Gemma 3 Vision, MiMo-VL, Qwen2-VL, Qwen2.5-VL, olmOCR, RolmOCR, and Typhoon OCR.
- Run video-understanding notebooks that sample frames from a video and pass them to a selected VLM with a text prompt.
- Try the `Imgscope-OCR-2B-0527` and `Inkscope-Captions-2B-0526` Gradio apps for image questions, OCR/caption generation, and streaming text output.
- Convert generated text to plain text and export app results with the input image to PDF or DOCX.

## Project layout

- **Model folders** contain individual notebooks for trying a particular model or model size.
- **Video-understanding notebooks** are included alongside the model demos; they extract a limited set of frames from a clip and query the model about those frames.
- **`Imgscope-OCR-2B-0527/`** and **`Inkscope-Captions-2B-0526/`** each contain a Gradio app, a requirements file, and related notebooks.

## Tech stack

Python, Jupyter/Google Colab, PyTorch, Hugging Face Transformers, OpenCV, `qwen-vl-utils`, Gradio, and CUDA. The apps also use Pillow, ReportLab, and `python-docx` for image handling and document export; dependencies are listed per app in its `requirements.txt`.

## Architecture

The project is organized as independent, model-specific demos rather than one shared service. Results and supported inputs can differ by model and notebook:

1. **Notebook flow:** load a video, sample and prepare frames (OpenCV in many notebooks), format the prompt and frames for that model's processor, then run inference and display its text response.
2. **Gradio app flow:** accept an image and question, prepare model inputs with Transformers and `qwen-vl-utils`, run generation on CUDA, stream the response, and optionally package the image and result as a PDF or DOCX.
3. **Model loading:** each demo selects its own model and processor; model weights are downloaded from Hugging Face when needed. Notebook setup and supported models vary.

## Example workflow

For example, ask a video notebook, “What is happening in this clip?” The notebook samples frames, sends them with the question to the selected VLM, and displays its answer. The Gradio apps follow the image path shown below and can optionally export the result.

```mermaid
flowchart TD
    A[Choose a model demo] --> B{Input workflow}
    B -->|Video notebook| C[Load video and enter a question]
    C --> D[OpenCV samples frames]
    D --> E[Prepare frames and prompt with model processor]
    B -->|Image Gradio app| F[Upload image and enter a question]
    F --> E
    E --> G[Load selected model from Hugging Face]
    G --> H[Run PyTorch inference on CUDA]
    H --> I[Stream or display generated response]
    I --> J{Export image-app result?}
    J -->|Yes| K[Download PDF or DOCX]
    J -->|No| L[Read response]
```

## Getting started

For either Gradio app, use its folder-specific dependencies and start the app from the repository root:

```bash
cd Imgscope-OCR-2B-0527
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

For the other app, use `Inkscope-Captions-2B-0526` instead. The current apps load their models onto CUDA, so they require a compatible NVIDIA GPU with sufficient memory. For notebook demos, open the relevant `.ipynb` in Jupyter or Colab and follow its model-specific setup instructions.

## Future plans

- **SmolVLM2:** explore implementing the project with **SmolVLM2-2.2B-Instruct-GGUF**. Its smaller footprint could make local inference a good fit for Ubuntu.
- Build one interface for choosing a model and switching between image and video tasks.
- Improve frame sampling and add timestamped video summaries and question answering.
- Add evaluation examples, clearer hardware guidance, and better support for CPU/local inference.


