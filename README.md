<div align="center">

# 🌊 OpenNoMark — Local AI Watermark Remover & Media Editor

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://billalabarri9-cmd.github.io/opennomark-watermark-remover/)

[![users](https://img.shields.io/badge/USERS-246K-a855f7?style=flat&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-RELEASED-2ea44f?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-7%2B-9333ea?style=flat&labelColor=0d1117)]()

</div>

---

OpenNoMark treats watermark removal as a visual editing workflow: first it pinpoints the overlay on the canvas, then it rebuilds only that small region so the surrounding image stays untouched. Calibrated fast paths cover Gemini, Doubao, Qwen, Jimeng, Kling, Tencent Yuanbao, Baidu, and similar generators, while a conservative generic path handles compact visible text marks elsewhere. The entire pipeline, from localization through LaMa reconstruction and final verification, runs on your own machine, giving you a privately accessible, inspection-friendly toolset. Whether you work through the Web workbench, the command line, or the Python API, every step stays reviewable, so you can compare before and after and trust what changed.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Local-first by design.** Every detection and reconstruction pass runs on your own hardware. Images never leave your machine, so sensitive work stays private from start to finish.

- **Calibrated multi-generator intelligence.** Purpose-built fast paths for Gemini, Doubao, Qwen, Jimeng, Kling, Tencent Yuanbao, Baidu, and similar generators — each tuned against real corpus samples rather than one-size-fits-all guessing.

- **Gemini reverse-alpha recovery.** The sparkle overlay is reconstructed mathematically from its known alpha signature, restoring the underlying pixels with surgical precision instead of smearing them away.

- **LaMa-powered reconstruction.** Content-aware inpainting rebuilds masked regions from surrounding texture, grain, and structure — so cleaned areas blend into the scene rather than blurring over it.

- **Conservative generic fallback.** Compact visible text marks, edge URLs, and handles away from corners get a careful OCR-assisted path that recognizes strong watermark phrases and tightens masks around them.

- **A workbench built for real batches.** Queue a single image or an entire set, watch per-file progress, compare before-and-after side by side, retry individual failures, and export completed results together — on desktop and mobile alike.

- **Fully inspectable edits.** Metadata reports both the detected watermark box and the exact feathered mask bounds, so you can verify that changes stayed inside the claimed area.

- **One core, every workflow.** The same processing engine powers the Web UI, the command-line interface, the Python API, and a cross-agent Skill — start visually, automate later, and keep identical result semantics throughout.

## How it works

OpenNoMark draws a clean line between **finding the mark** and **rebuilding what's underneath it**. Localization hands off a precise region; reconstruction takes it from there. That seam is what lets the same repair engine serve every supported generator while each detector keeps its own tuned instincts.

- **A single region contract.** Every detector — whether a calibrated platform specialist or the generic fallback — returns the same shape: a bounding box, a confidence score, its origin, and the method used. The pipeline reasons about regions, never about filenames or provider folders, so support for a new generator means adding a detector, not forking the stack.
- **Layered localization.** Gemini gets a lightweight spatial specialist calibrated against real positives and deliberately difficult negatives. Open-vocabulary detection runs established corner prompts and generic watermark prompts in separate passes, so fresh vocabulary can't muddy the calibrated platform signal. A lazy OCR tier steps in for strong visible phrases and edge-bound handles, tightening the recognized polygon into a snug mask.
- **Conservative fusion.** Sharp platform masks outrank overlapping generic guesses. Independent regions must earn their place with strong semantic or matching OCR evidence, and only a handful of compact regions survive. When candidates look tiled, sprawling, or ambiguous, the pipeline fails closed rather than nibbling at real content.
- **Repair, then verify.** Inpainting runs against a tight, feathered mask, and the same visual expert inspects the repaired patch afterward. A lingering trace triggers exactly one mask-only retry; anything still unresolved is reported honestly as partial, never dressed up as a clean pass.
- **Edits you can audit.** Output metadata records both the detected box and the exact mask bounds used for reconstruction, so you can tell genuine blending apart from edits that wandered outside the claimed area.
- **Built for overlays, not erasure.** The pipeline targets small-to-medium, high-confidence visible marks. It is not a general object remover, and broad or dense candidates are explicitly turned away.

### Device behavior at a glance

| Environment | Detection | Inpainting |
| --- | --- | --- |
| NVIDIA CUDA | CUDA | CUDA |
| Apple Silicon | MPS when available | CPU fallback |
| CPU-only | CPU | CPU |

The model is deserialized on CPU before moving to a supported target; on Apple Silicon, inpainting stays on CPU because part of its graph isn't reliably supported by MPS. The workbench runs a bounded number of images at once rather than loading a model per worker — up to two on Apple Silicon so detection and repair can overlap, one elsewhere — and you can override that ceiling before launching the API if your machine has room to spare.

## Workflow

Drop in your image and watch the mark dissolve. OpenNoMark keeps every step visible — you always see exactly where the watermark sits, how the mask is shaped, and what LaMa reconstructs underneath.

### From overlay to clean frame

1. **Localize.** A tiered detector scans calibrated corner zones for known generator signatures (Gemini's sparkle, Doubao's icon-and-text, Qwen's badge, and the rest), then runs a generic pass for compact text marks near edges. Each candidate arrives with a score, a source, and a method, so the pipeline never guesses by filename.
2. **Shape the mask.** The winning region becomes a tight, feathered mask. For Gemini output, reverse-alpha recovery reconstructs the underlying pixels from the overlay's own transparency. Everything else gets a compact bounded region — no broad swathes, no accidental erasure.
3. **Reconstruct.** LaMa inpaints only inside that mask, pulling texture and structure from the surrounding pixels rather than smearing a blur across the area.
4. **Verify.** The same visual expert re-checks the repaired patch. A lingering residual triggers one mask-only retry; if evidence survives, the result is flagged as partial instead of silently passed as clean.
5. **Review.** Open the before/after comparison, confirm the edit at full resolution, and export when you're satisfied.

### Batch without losing the thread

Queue a single file or a whole folder. Each image carries its own queued, uploading, processing, completed, or failed state, and finishes stream in while the rest keep working. Retry one failure, download a single result, or export everything completed as a ZIP — then add more images without reprocessing what's already done. Finished items stay available until you clear them.

### Local from the first pixel

Detection and reconstruction run on your own machine. The Web workbench, CLI, Python API, and cross-agent Skill all share the same processing core, so a result you inspect visually matches what a script or agent produces later. Start in the workbench, automate when you're ready, and keep identical semantics across every entry point.

### Inspectable by design

Processing metadata reports both the detected watermark box and the exact feathered mask bounds used for reconstruction. That separation lets you tell legitimate blending apart from edits that drift outside the claimed region — and lets the verification harness keep itself honest.

## FAQ

**Is this really no-cost to use?**
Completely. OpenNoMark is an open-source project with no paywalls, subscriptions, or credit systems. Every feature—localization, reverse-alpha recovery, inpainting, the Web workbench, the CLI, the Python API, and the cross-agent Skill—is available to everyone. There are no account gates and no usage meters quietly counting behind the scenes.

**Does my image ever leave my computer?**
No. Detection and reconstruction both run on your own hardware, so the pixels you drop into the workbench never travel to a hosted inference endpoint. The only network activity happens on the very first processing run, when the model weights are pulled down and cached locally. After that, the whole pipeline is a closed loop on your machine.

**Which generator watermarks are calibrated out of the box?**
Gemini, Doubao, Qwen, Jimeng, Kling, Tencent Yuanbao, and Baidu each have their own tuned localization path. Beyond those, a conservative generic route handles compact visible text marks like edge URLs, handles, and phrases such as `SAMPLE` or `PREVIEW`. Think of the calibrated paths as express lanes and the generic route as a careful secondary check.

**What does the before/after view actually show me?**
A side-by-side comparison at full resolution: the source on the left, the reconstructed output on the right. You can zoom in, toggle between them, and inspect the exact feathered mask bounds the pipeline used. If a repair leaves a residual, the item is flagged as `partial` rather than quietly declared clean—so you always know what the tool believes it accomplished.

**Why does the mark sometimes survive a pass?**
Inpainting is generative reconstruction, not magic erasure. Low-contrast marks, vertical or diagonal signatures, logo-only overlays, and watermarks sitting on fine text, faces, or repetitive patterns are genuinely hard. The pipeline is intentionally conservative: it would rather leave a faint trace than carve into real content. When in doubt, the comparison view tells the truth.

**Can I run it on a laptop without a beefy GPU?**
Yes. CUDA and Apple Silicon get accelerated paths, but a CPU-only machine is fully supported. LaMa loads through a CPU-compatible deserialization step before moving to a supported device, and requests on MPS gracefully fall back to CPU. Batch concurrency adapts to your hardware—two images at a time on Apple Silicon, one elsewhere—unless you override it with an environment variable.

**Is there a path for automation, or is this GUI-only?**
Four paths, one processing core. Start visually in the Web workbench for inspection and batches, then graduate to the command-line interface for folders and globs, the Python API for embedding into your own application, or the cross-agent Skill for use inside coding agents. Because they all share the same versioned pipeline, a result means the same thing no matter where you triggered it.

**What is explicitly out of scope?**
OpenNoMark targets small-to-medium, high-confidence visible overlays. It is not a general object-removal studio, and it deliberately blocks full-frame or dense tiled candidates with a safety budget rather than partially cleaning an ambiguous overlay. Invisible provenance metadata and content credentials are untouched—this tool addresses what you can see, nothing more.

**Anything I should keep in mind before publishing a cleaned image?**
Review important results at full resolution first, especially around detailed foregrounds and hard tonal edges. Then make sure you have the right to modify the image and that your use aligns with the source platform's terms and applicable law. Responsible editing is part of the workflow, not an afterthought.

## License

OpenNoMark Watermark Remover is shared under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license. In plain terms: you're welcome to study it, remix it, and fold it into your own creative pipeline, so long as the result credits this project and carries the same license forward. Commercial redistribution sits outside the current terms — if your workflow is headed that direction, read the full license text before integrating the code into anything you plan to sell or bundle.

Think of the license as the frame around the canvas: it protects the shared work while keeping the door open for makers, tinkerers, and researchers to keep experimenting with watermark localization and inpainting on their own machines.