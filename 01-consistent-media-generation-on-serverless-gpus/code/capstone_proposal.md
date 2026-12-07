# Capstone Proposal: E-Commerce SKU Ad & Motion Pack

## Proposal

### 1. Problem and User

Small e-commerce sellers, online retailers and independent product brands need professional advertising images and short videos for their products. Many do not have in-house design or video teams.

Each run takes product photos, product details and brand guidelines. It produces one advertising image for each SKU, resized for different social media placements, plus short promotional videos for 10 selected products. This helps sellers create consistent campaign material without producing every asset manually.

### 2. Input Records (`CSV` or `JSONL`)

- **Dataset source:** `data/products_100.jsonl` (100 synthetic product records and original sample product photos created for this project.).
- **Schema:** `id`, `sku`, `product_name`, `category`, `description`, `key_features`, `brand_name`, `brand_colors`, `product_image_uri`, `product_cutout_uri`, `campaign_goal`, `target_audience`, `visual_style`, `cta`.
- **Target batch size:** 100 records for image generation, with a deterministic 10-record sample (`seed=42`) for video generation. Each record receives one main advertising image.

### 3. GPU Media Models

| Role | Exact Model ID & Revision | Modality | Target GPU & Preset | Licence Link |
|---|---|---|---|---|
| `image` | `Qwen/Qwen-Image-Edit-2511` (`9736056`) | Image-to-image editing (`1024x1024` PNG) | `gpu-h100-sxm` (`1gpu-16vcpu-200gb`, preemptible) | [Apache-2.0](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) |
| `video` | `Wan-AI/Wan2.2-I2V-A14B-Diffusers` (`58d0c26`) | Image-to-video (`832x480` MP4, 5 s) | `gpu-h100-sxm` (`1gpu-16vcpu-200gb`, preemptible) | [Apache-2.0](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B-Diffusers) |
| Optional Model 3 | — | — | — | — |

### 4. Pipeline & Quality Checks

1. **Brief → Planner (`LLM`):** The planner reads the product record and creates structured JSON with the advertising concept, `image_prompt`, `motion_prompt`, caption and call to action.

2. **Product preparation:** The system uses the original product photo and transparent product cut-out. It keeps the original product available for the final composition so the image model does not replace the real packaging with an invented version.

3. **Image generation (`image`):** Qwen-Image-Edit creates the advertising scene. The system places the original product cut-out into the approved composition and creates the required social media sizes.

4. **Video generation (`video`, asynchronous Job):** Wan2.2 uses the approved advertising image as its starting frame. The agent submits video Jobs, saves each Job ID and status, and checks for completed results. It resumes unfinished work without generating assets that have already passed.

5. **Storage and evaluation:** The system saves images, videos and metadata in S3-compatible object storage. It uses a 20-record golden set to test output quality and prevent regressions.

**Two acceptance criteria:**

1. **Product fidelity:** The final image must contain the original product cut-out without changes to its packaging or label. The product must also remain recognisable in sampled video frames.
2. **Output validity:** Images must meet the required dimensions. Videos must decode correctly and meet the target resolution and duration. The system rejects blank or incomplete files.

**Initial SLO target:** At least 95% of valid records should produce accepted assets, and each batch should finish within 90 minutes after its GPU workers are ready. I will review this target after the pilot run.

### 5. Initial Budget Estimate

**Planning rate:** I will use an estimated H100 preemptible GPU rate of `$1.30/h` in `eu-north1`. I have included an additional margin in this rate to allow for price variation.

`rate = $1.30 / 3600 = $0.0003611/s`

I have not benchmarked the selected models on the target GPU yet (I want to save credit for capstone and other homeworks). Therefore, the generation times below are purely assumptions for the initial budget (I asked gemini how long it would take the models I listed in said gpu to generate a single image and video. 600s for video is low for high quality). These are just assumptions for the sake for this proposal submission.

- **Image model:** I will initially budget for `t_gen = 60 s` per image.
  - `c_image = $0.0003611 × 60 ≈ $0.02167` per image.
  - 100 images + 20% retries = 120 generations.
  - Variable cost: `120 × $0.02167 ≈ $2.60`.

- **Video model:** I will initially budget for `t_gen = 600 s` per video.
  - `c_video = $0.0003611 × 600 ≈ $0.21667` per video.
  - 10 videos + 20% retries = 12 generations.
  - Variable cost: `12 × $0.21667 ≈ $2.60`.

- **Fixed startup and model-load overhead:** I will initially allow `t_start + t_ready = 900 s` per worker run.
  - `F = $0.0003611 × 900 ≈ $0.325` per run.
  - Two image shard Jobs and two video shard Jobs: `4 × $0.325 = $1.30`.

- **Estimated total GPU cost for the capstone batch:**
  - Fixed cost: `$1.30`
  - Image generation: `$2.60`
  - Video generation: `$2.60`
  - **Estimated total: approximately `$6.50` in GPU compute.**
