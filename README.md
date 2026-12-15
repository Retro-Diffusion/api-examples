<p align="center">
  <img src="resources/wordmark.png" style="display: block; margin-left: auto; margin-right: auto; max-width: 50%;" />
</p>

# Retro Diffusion API

Generate pixel art — images, animations, tilesets, and **low-poly 3D models** — over a simple HTTP API.

<table>
  <tr>
    <td><img src="images/showcase-pro-fantasy.png" width="250" alt="RD Pro fantasy dragon"></td>
    <td><img src="images/showcase-pro-scifi.png" width="250" alt="RD Pro cyberpunk alley"></td>
    <td><img src="images/showcase-pro-painterly.png" width="250" alt="RD Pro painterly waterfall"></td>
  </tr>
  <tr>
    <td><img src="images/showcase-isometric.png" width="250" alt="Isometric sky island"></td>
    <td><img src="images/anim-subtle-motion.gif" width="250" alt="Animated lakeside scene"></td>
    <td><img src="images/anim-vfx.gif" width="250" alt="Animated explosion effect"></td>
  </tr>
  <tr>
    <td><img src="images/lowpoly-corgi.gif" width="250" alt="Low-poly 3D corgi"></td>
    <td><img src="images/lowpoly-car.gif" width="250" alt="Low-poly 3D sports car"></td>
    <td><img src="images/lowpoly-swamp-hut.gif" width="250" alt="Low-poly 3D swamp hut"></td>
  </tr>
</table>

**New: [Low-Poly 3D models](#low-poly-3d-models)** — prompt or reference images in, an animated,
pixel-textured 3D model out, ready for Godot, Unity, Unreal, Blender, Blockbench or Minecraft.

**📖 Full reference:** **https://www.retrodiffusion.ai/app/guide/api** — every endpoint and
field, an interactive style explorer, live pricing, and MCP setup. This repo holds runnable
examples and a machine-readable summary; the hosted page is the source of truth.

- **Default base URL for new integrations:** `https://api.retrodiffusion.ai/v2` — see
  [`V2_MIGRATION.md`](V2_MIGRATION.md) and the generated
  [`contracts/`](contracts) artifacts.
- **V1 compatibility:** `https://api.retrodiffusion.ai/v1` remains supported with no
  retirement plan. Existing integrations do not need to migrate on a deadline.
- **Auth:** header `X-RD-Token: YOUR_API_KEY` on every request (keys start with `rdpk-`)
- **Create a key:** https://www.retrodiffusion.ai/app/devtools (max 5 per account)
- Usage spends your account's prepaid USD balance; charges are refunded automatically if a generation fails.

## Runnable examples

Everything in [`example-scripts/`](example-scripts) is a small, focused script. Set your key once
and run any of them:

```bash
export RD_API_KEY="rdpk-..."          # macOS / Linux  (setx on Windows)
export RD_API_VERSION="v1"            # optional rollback; examples default to v2
pip install -r example-scripts/requirements.txt
python example-scripts/01_generate_image.py
```

| Script | What it shows |
| --- | --- |
| [`01_generate_image.py`](example-scripts/01_generate_image.py) | The simplest text-to-image request |
| [`02_check_cost.py`](example-scripts/02_check_cost.py) | Free price check before generating |
| [`03_img2img.py`](example-scripts/03_img2img.py) | Transform an existing image with `input_image` + `strength` |
| [`04_reference_images.py`](example-scripts/04_reference_images.py) | Keep a character consistent with RD Pro reference images |
| [`15_rd_core_reference_images.py`](example-scripts/15_rd_core_reference_images.py) | Keep a character consistent with RD Core reference images ($0.10/image) |
| [`05_animation.py`](example-scripts/05_animation.py) | Animate a start frame (advanced animations → GIF) |
| [`06_tileset.py`](example-scripts/06_tileset.py) | Generate a wang-style tileset |
| [`07_async_batch.py`](example-scripts/07_async_batch.py) | Fan out many generations with async jobs |
| [`08_list_styles.py`](example-scripts/08_list_styles.py) | Discover every style your account can use |
| [`09_edit_tools.py`](example-scripts/09_edit_tools.py) | Discover, estimate, and run any canvas edit tool |
| [`10_pixel_fixer.py`](example-scripts/10_pixel_fixer.py) | Restore an enlarged or softened image to its native pixel grid |
| [`12_assistant_session.py`](example-scripts/12_assistant_session.py) | Talk to the assistant: describe a goal, approve its priced plan, collect results |
| [`13_lowpoly_model.py`](example-scripts/13_lowpoly_model.py) | Build a low-poly 3D model, animate it, and export it for Godot |
| [`14_lowpoly_from_references.py`](example-scripts/14_lowpoly_from_references.py) | Reference photos → blocky 3D model → revise → Blockbench + Minecraft exports |
| [`lowpoly_model.mjs`](example-scripts/lowpoly_model.mjs) | A 3D model, an animation, a `.glb` and an MP4 from Node.js (no dependencies) |
| [`generate_image.mjs`](example-scripts/generate_image.mjs) | The basic request from Node.js (no dependencies) |

**Building an agent or LLM integration?** Paste [`llms.txt`](llms.txt) into your agent's context —
it's a complete, verified plain-text summary of this API. Agents with MCP support can instead
connect to the hosted MCP server at `https://mcp.retrodiffusion.ai/mcp` (header
`Authorization: Bearer YOUR_API_KEY`) — 33 typed tools covering generation, Low-Poly 3D models, Pixel Fixer, free cost estimates,
async jobs for animations and batches, the canvas edit tools, custom styles, and service health.
Per-client setup guides live in the
[retro-diffusion-mcp repo](https://github.com/Retro-Diffusion/retro-diffusion-mcp).

## Quick start

Create a key, make sure you have balance, then send a request:

```python
import base64
import time
import uuid
import requests

url = "https://api.retrodiffusion.ai/v2/inferences"
idempotency_key = str(uuid.uuid4())  # persist before POST; reuse only with identical inputs
print("Save this admission key until task_id is received:", idempotency_key)
headers = {"X-RD-Token": "YOUR_API_KEY", "Idempotency-Key": idempotency_key}
payload = {
    "prompt": "A really cool corgi wearing sunglasses",  # describe the SUBJECT only
    "prompt_style": "rd_lite__default",                  # the style handles the pixel-art look
    "width": 256,
    "height": 256,
    "num_images": 1,
    "seed": 42,                                          # optional; omit for random
}

response = requests.post(url, headers=headers, json=payload)
response.raise_for_status()
accepted = response.json()

task_id = accepted["task_id"]
while True:
    response = requests.get(f"{url}/tasks/{task_id}", headers=headers)
    response.raise_for_status()
    task = response.json()
    if task["status"] in ("pending", "running"):
        time.sleep(2)
        continue
    if task["status"] == "failed":
        raise RuntimeError(task["error"])
    data = task["result"]
    break

for i, image in enumerate(data["base64_images"]):
    with open(f"output_{i}.png", "wb") as f:
        f.write(base64.b64decode(image))

print(f"Cost: ${data['balance_cost']}   Remaining: ${data['remaining_balance']}")
```

The POST returns an accepted task immediately:

```json
{"status": "accepted", "task_id": "8d24e990-...", "request_id": "8d24e990-...", "message": "Inference accepted. Poll GET /v2/inferences/tasks/{task_id} for status."}
```

When the task succeeds, its `result` has the generation response (null fields are omitted):

```json
{
  "created_at": 1783523045,
  "balance_cost": 0.058,
  "base64_images": ["iVBORw0KGgo..."],
  "model": "rd_plus",
  "remaining_balance": 100.75
}
```

`base64_images` entries are raw base64 — PNG normally, GIF for animation styles. Decode and
write them to disk. Set `"upload_outputs": true` to receive hosted URLs in `output_urls` instead.

## Low-Poly 3D models

Turn a prompt, up to 4 reference images, or both into a **real low-poly 3D model with
hand-painted pixel-art textures**. Every texture pixel is the same size on every face, so
it reads as pixel art from any angle. Revise it, animate it (rigging is automatic and
free), and export it for your engine or modeling tool.

<table>
  <tr>
    <td><img src="images/lowpoly-corgi.gif" width="250" alt="Low-poly corgi in sunglasses rocking out"></td>
    <td><img src="images/lowpoly-crow.gif" width="250" alt="Low-poly crow character dancing"></td>
    <td><img src="images/lowpoly-alien.gif" width="250" alt="Low-poly alien brute throwing a fireball"></td>
  </tr>
  <tr>
    <td><img src="images/lowpoly-car.gif" width="250" alt="Low-poly red sports car driving"></td>
    <td><img src="images/lowpoly-ruin.gif" width="250" alt="Low-poly stone ruin with a floating crystal"></td>
    <td><img src="images/lowpoly-swamp-hut.gif" width="250" alt="Low-poly swamp hut lifting its roof"></td>
  </tr>
</table>

Base URL `https://api.retrodiffusion.ai/v2/lowpoly`, same `X-RD-Token` header. Jobs take
a few minutes, so generate, revise and animate return a `task_id` to poll.

```python
import time
import uuid
import requests

API = "https://api.retrodiffusion.ai/v2/lowpoly"
HEADERS = {"X-RD-Token": "YOUR_API_KEY"}

def paid(path, body):
    # A fresh key per call; persist it and reuse it only to retry that same call (never charges twice).
    headers = {**HEADERS, "Idempotency-Key": str(uuid.uuid4())}
    response = requests.post(f"{API}{path}", headers=headers, json=body)
    response.raise_for_status()
    return response.json()

def wait(task_id):
    while True:  # jobs usually take 1-5 minutes (up to ~15 at size 256)
        task = requests.get(f"{API}/tasks/{task_id}", headers=HEADERS).json()
        if task["status"] == "succeeded":
            return task
        if task["status"] == "failed":
            raise RuntimeError(task["error"])  # failed jobs are refunded
        time.sleep(15)

# 1) Build a model. "auto" picks the size from the prompt (a coin is small, a castle is large).
job = paid("/generate", {"prompt": "a cute corgi wearing sunglasses", "size": "auto"})
model = wait(job["task_id"])["result"]
asset_id = model["asset_id"]
print(model["versions"][-1]["render_url"])  # a preview render; turntable_url has 4 views

# 2) Animate it. The first animation rigs the model, for free.
anim = wait(paid(f"/assets/{asset_id}/animate", {"prompt": "rocks out to music"})["task_id"])["animation"]

# 3) Export (free). The .glb carries every animation; mp4 is a 1024px video of one.
for body in ({"target": "godot"}, {"target": "mp4", "animation": anim}):
    file = requests.post(f"{API}/assets/{asset_id}/export", headers=HEADERS, json=body).json()
    print(file["filename"], file["url"])
```

The same first step with curl:

```bash
curl -X POST https://api.retrodiffusion.ai/v2/lowpoly/generate \
  -H "X-RD-Token: YOUR_API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"prompt": "a mossy stone well with a little wooden roof", "size": "auto"}'
# -> 202 {"task_id": "...", "asset_id": "...", "cost": 0.5, "size": 32, ...}

curl https://api.retrodiffusion.ai/v2/lowpoly/tasks/TASK_ID -H "X-RD-Token: YOUR_API_KEY"
# -> {"status": "running", ...} ... then {"status": "succeeded", "result": {"asset_id": ..., "versions": [...]}}
```

More things to send:

```python
# From reference images (several views of one object work best), in the blocky style:
# boxes only, tilted where needed - it maps 1:1 onto Blockbench and Minecraft.
paid("/generate", {"reference_images": [front_b64, side_b64], "style": "rd_lowpoly__blocky", "size": 64})

# Revise: saves a new version (the old ones stay; "version" picks which one to change).
paid(f"/assets/{asset_id}/revise", {"prompt": "make the roof red and add a chimney"})

# Change an existing animation instead of adding one: send its name. Same price, keeps the name.
paid(f"/assets/{asset_id}/animate", {"prompt": "slower, with a bigger jump", "animation": "hop"})

# Free price check before anything paid:
requests.post(f"{API}/estimate", headers=HEADERS, json={"operation": "generate", "prompt": "a castle", "size": "auto"})
# -> {"operation": "generate", "size": 128, "size_source": "auto", "cost": 1.2}
```

| Size (texels) | Typical subject | Generate | Revise | Animate |
| --- | --- | --- | --- | --- |
| 16 | coin, potion, key | $0.25 | $0.20 | $0.15 |
| 32 | sword, chair, chest | $0.50 | $0.35 | $0.25 |
| 64 | character, creature, vehicle | $0.85 | $0.65 | $0.35 |
| 128 | building, large vehicle | $1.20 | $0.90 | $0.50 |
| 256 | landmark or scene | $3.00 | $1.50 | $1.00 |

**Exports** (free, cached): Godot, Unity, Unreal, three.js and Blender (`.glb` with every
animation), Blockbench (`.bbmodel` with every animation), Minecraft Java (resource pack),
OBJ, the texture atlas, an 8-view turntable sheet, and any animation as a GIF, sprite sheet
or 1024px MP4.

Runnable clients: [`13_lowpoly_model.py`](example-scripts/13_lowpoly_model.py) (prompt → model →
animation → Godot), [`14_lowpoly_from_references.py`](example-scripts/14_lowpoly_from_references.py)
(reference photos → blocky model → Blockbench + Minecraft) and
[`lowpoly_model.mjs`](example-scripts/lowpoly_model.mjs) (Node.js). Full contract, response
shapes and errors: [`LOW_POLY.md`](LOW_POLY.md).

## Models

Pass a style id in `prompt_style`; the style also determines the model. Call
`GET /v2/styles/selector` (see [`08_list_styles.py`](example-scripts/08_list_styles.py)) for the
live catalog with each style's exact size limits, batch cap, and input requirements.

The same prompt and seed across all four models:

<table>
  <tr>
    <td align="center"><img src="images/model-rd-fast.png" width="180" alt="RD Fast output"><br><sub><b>RD Fast</b> · ~$0.03</sub></td>
    <td align="center"><img src="images/model-rd-plus.png" width="180" alt="RD Plus output"><br><sub><b>RD Plus</b> · ~$0.06</sub></td>
    <td align="center"><img src="images/model-rd-pro.png" width="180" alt="RD Pro output"><br><sub><b>RD Pro</b> · $0.18</sub></td>
    <td align="center"><img src="images/model-rd-mini.png" width="120" alt="RD Mini output"><br><sub><b>RD Mini</b> · ~$0.03</sub></td>
  </tr>
</table>

**RD Lite — recommended for most stills, our newest model.** The RD Core styles on a lighter model:
**$0.05/image flat at any size** in **about 6 seconds** (about 3x faster than RD Core, 10x faster than RD Pro),
**12 to 512px** per side in any aspect ratio, **one reference image**, up to **4 images per request**, no tiling.
Great for sprites, icons, items, quick drafts and lots of variations; it replaced RD Fast on the website with much
cleaner pixels and better prompt following. Same style names as RD Core: `rd_lite__default`, `rd_lite__painterly`,
`rd_lite__simple`, `rd_lite__fantasy`, `rd_lite__horror`, `rd_lite__scifi`, `rd_lite__isometric`,
`rd_lite__topdown`, `rd_lite__platformer`, `rd_lite__dungeon_map`, `rd_lite__spritesheet`,
`rd_lite__hexagonal_tiles`, `rd_lite__fps_weapon`, `rd_lite__typography`, `rd_lite__ui_panel`.

**RD Core — better for complex scenes.** Roughly 90% of RD Pro's quality at a little over
half the price: **$0.10/image flat at any size**, about **4x faster than RD Pro** (RD Pro averages
over a minute). Any size from **12 to 512px** per side and any aspect ratio (e.g. `480x270`), up to
**9 reference images** with fewer reference artifacts than RD Pro, strong perspective consistency for
isometric, platformer, and top-down art, and up to **4 images per request**. No tiling. It is the first
RD model that runs entirely on Retro Diffusion's own GPUs.
12–512px: `rd_core__default`, `rd_core__painterly`, `rd_core__simple`, `rd_core__fantasy`,
`rd_core__horror`, `rd_core__scifi`, `rd_core__isometric`, `rd_core__topdown`, `rd_core__platformer`.
128–512px: `rd_core__dungeon_map`, `rd_core__spritesheet`, `rd_core__hexagonal_tiles`,
`rd_core__inventory_items`. 64–512px: `rd_core__fps_weapon`, `rd_core__typography`.
256×256 only: `rd_core__ui_panel`. See [`15_rd_core_reference_images.py`](example-scripts/15_rd_core_reference_images.py).

**RD Pro — highest quality.** The professional-grade model: the cleanest pixel work, the most
detailed prompt following, and support for up to **9 reference images** to keep a character or
art style consistent. Best for hero assets, full scenes up to **512×512**, and matching an existing
look. `$0.18`/image up to `256px`; `$0.26`/image above `256px` (up to `512px`).
Down to **12×12px** and up to **512×512px** with **batch ≤ 16**: `rd_pro__default`,
`rd_pro__painterly`, `rd_pro__fantasy`, `rd_pro__horror`, `rd_pro__scifi`, `rd_pro__simple`,
`rd_pro__isometric`, `rd_pro__topdown`, `rd_pro__platformer` (12–512px).
64–512px, batch ≤ 4: `rd_pro__dungeon_map`, `rd_pro__spritesheet`, `rd_pro__fps_weapon`, `rd_pro__typography`.
256×256-only, batch ≤ 4: `rd_pro__hexagonal_tiles`, `rd_pro__ui_panel`, `rd_pro__inventory_items`.
Require an input image: `rd_pro__pixelate` (16–512px, batch ≤ 16), `rd_pro__edit` (64–512px, batch ≤ 4).

**RD Plus (API only)** — retired from the website, still fully available here at the same price. A quality all-rounder with the largest style library. 64–384px (low-res variants
smaller), batch ≤ 16: `rd_plus__default`, `rd_plus__retro`, `rd_plus__watercolor`,
`rd_plus__textured`, `rd_plus__cartoon`, `rd_plus__ui_element`, `rd_plus__item_sheet`,
`rd_plus__character_turnaround`, `rd_plus__environment`, `rd_plus__isometric`,
`rd_plus__isometric_asset`, `rd_plus__topdown_map`, `rd_plus__topdown_asset`, `rd_plus__classic`,
`rd_plus__skill_icon`, `rd_plus__low_res`, `rd_plus__mc_item`, `rd_plus__mc_texture`,
`rd_plus__topdown_item`.

**RD Fast (API only)** — replaced by RD Lite on the website, still fully available here at the same price;
use it for batches over 4 or its 1-bit and Minecraft styles. 64–384px (low-res smaller), batch ≤ 16:
`rd_fast__default`, `rd_fast__simple`, `rd_fast__detailed`, `rd_fast__retro`,
`rd_fast__game_asset`, `rd_fast__portrait`, `rd_fast__texture`, `rd_fast__ui`,
`rd_fast__item_sheet`, `rd_fast__character_turnaround`, `rd_fast__no_style`, `rd_fast__1_bit`,
`rd_fast__low_res`, `rd_fast__mc_item`, `rd_fast__mc_texture`.

**RD Mini — tiny, low-resolution art.** Aliases that route to Plus/Fast low-res styles (the
response `model` reflects the routed model): `rd_mini__mc_item`, `rd_mini__mc_texture`,
`rd_mini__low_res`, `rd_mini__classic`, `rd_mini__skill_icon`, `rd_mini__topdown_item`, and
`rd_mini__fast_mc_item` / `rd_mini__fast_mc_texture` / `rd_mini__fast_low_res`.

RD Pro spans everything from typography to first-person weapons to full inventory sheets:

<table>
  <tr>
    <td align="center"><img src="images/showcase-typography.png" width="240" alt="Typography"><br><sub><code>rd_pro__typography</code></sub></td>
    <td align="center"><img src="images/showcase-fps-weapon.png" width="240" alt="FPS weapon"><br><sub><code>rd_pro__fps_weapon</code></sub></td>
    <td align="center"><img src="images/api-inventory.png" width="200" alt="Inventory items"><br><sub><code>rd_pro__inventory_items</code></sub></td>
  </tr>
</table>

**Your own styles:** `user__<name>_<id>` — created in
[My Styles](https://www.retrodiffusion.ai/app/my-styles) or via the [styles API](#user-styles).

## Request fields

`POST /v2/inferences`

| Field | Type | Notes |
| --- | --- | --- |
| `prompt` | string | Defaults to empty. Required only when the selected style's `prompt_requirement` says so; image-driven styles may accept an empty prompt. |
| `prompt_style` | string | Style id (see above). Send it to select a style. |
| `width`, `height` | int | **Required.** 12–512 overall; RD Lite, RD Core, and RD Pro all reach 512×512 (fixed-size and legacy styles enforce tighter limits — check `GET /v2/styles/selector`). |
| `num_images` | int | **Required.** Batch size — up to 16 for most styles (including the 12px-capable RD Pro styles), 4 for other RD Pro styles, 1 for animations. Values outside 1 to the style's `max_number_of_images` are clamped into that range (and priced at the clamped count) rather than rejected. |
| `seed` | int | Optional. Same seed + settings ≈ same image. Omit for random. |
| `input_image` | base64 | Optional img2img source (raw base64, **no** `data:` prefix, RGB). |
| `strength` | float | 0–1, default `0.75`. How much `input_image` changes: low = subtle, high = loose. |
| `reference_images` | base64[] | RD Core and RD Pro styles: up to 9 style/content references; RD Lite styles: 1. |
| `input_palette` | base64 | Constrain output colors to a palette image. Add `return_pre_palette` to also get the un-quantized image. |
| `remove_bg` | bool | Transparent output. Add `return_non_bg_removed` to also get the original. |
| `tile_x`, `tile_y` | bool | Seamless tiling on either axis. |
| `frames_duration` | int | Animation styles: `4`, `6`, `8`, `10`, `12`, or `16`. Ignored by `rd_advanced_animation__rotate` (always 8 views). |
| `return_spritesheet` | bool | Animations: return a PNG spritesheet instead of a GIF (for `rd_advanced_animation__rotate`, the 3×3 direction sheet). |
| `upscale_output_factor` | int | `1` (default) = native pixel size; higher = nearest-neighbor upscaled PNGs. |
| `bypass_prompt_expansion` | bool | **Leave it off** (the default). It skips the prompt writer that turns your words into the captions each style was trained on, so results get clearly worse (off-style art, stray text in the image). Only for prompts already written in the style's own caption format. |
| `include_downloadable_data` | bool | Include structured extras (e.g. `rd_pro__inventory_items` returns an item-atlas JSON). |
| `check_cost` | bool | Free dry run — returns the price, generates nothing, charges nothing. |
| `async` | bool | Accepted for source compatibility. V2 generation is always queued and polled. |

> A `negative` field is accepted for forward compatibility but is a **placeholder — no current
> model uses it.** Describe what you *want* in `prompt` instead.

## Check cost before generating

`check_cost: true` runs a free dry run — the API returns the exact price and generates nothing.

```python
payload = {
    "prompt": "A really cool corgi",
    "prompt_style": "rd_pro__default",
    "width": 256,
    "height": 256,
    "num_images": 2,
    "check_cost": True,
}
# -> {"balance_cost": 0.36, "model": "check_cost", "base64_images": [], "remaining_balance": 100.75}
```

Check your balance any time: `GET /v2/inferences/credits` → `{"credits": 0, "balance": 100.75}`.

## Async jobs

V2 always accepts generation jobs immediately and requires polling. The optional `"async": true`
field is retained for source compatibility. See [`07_async_batch.py`](example-scripts/07_async_batch.py).
Persist a unique `Idempotency-Key` (1–256 visible ASCII characters) before every paid logical
submission. If the admission response is uncertain, retry identical inputs with that same key.
Once a task id is known, poll it instead of submitting again. Do not use this header for
`check_cost`, edit-tool, or Pixel Fixer requests.

```python
import time, uuid, requests
idempotency_key = str(uuid.uuid4())
print("Save this admission key until task_id is received:", idempotency_key)
headers = {
    "X-RD-Token": "YOUR_API_KEY",
    "Idempotency-Key": idempotency_key,
}

start = requests.post(
    "https://api.retrodiffusion.ai/v2/inferences",
    headers=headers,
    json={"prompt": "A really cool corgi", "prompt_style": "rd_pro__default",
          "width": 256, "height": 256, "num_images": 1, "async": True},
).json()
# -> {"status": "accepted", "task_id": "8d24...", "request_id": "8d24...", "message": "Inference accepted. Poll ..."}

task_id = start["task_id"]
while True:
    task = requests.get(
        f"https://api.retrodiffusion.ai/v2/inferences/tasks/{task_id}", headers=headers
    ).json()
    if task["status"] in ("pending", "running"):
        time.sleep(2)
        continue
    if task["status"] == "succeeded":
        result = task["result"]   # same shape as a synchronous response
    else:
        print("failed:", task["error"])
    break
```

### Recovering after a lost submission response

If the first response never reaches you (edge timeout, disconnect, crash), retry the exact same
request with its persisted `Idempotency-Key`; the API returns the original task without charging
again. Reusing the key with different inputs returns `409 idempotency_conflict`. If the original
key is unavailable, list recent jobs and resume polling instead:
`GET /v2/inferences/tasks?limit=20&status=running` returns your tasks newest first
(`status` is optional: `pending` / `running` / `succeeded` / `failed`). See
[`11_recover_async_tasks.py`](example-scripts/11_recover_async_tasks.py).

```python
tasks = requests.get(
    "https://api.retrodiffusion.ai/v2/inferences/tasks",
    headers=headers,
    params={"limit": 5},
).json()["tasks"]
# -> [{"task_id": "8d24...", "status": "running", "created_at": ..., "result": null, ...}, ...]
```

### API Activity: every call's result for 24 hours

Every API call appears in API Activity (Developer tools → API Activity on the site): generations,
edit tools (including edit tasks), Pixel Fixer, Low-Poly 3D, and assistant requests. Outputs stay
retrievable for 24 hours and request metadata for 30 days. Synchronous responses include an
`X-RD-Request-ID` header; pass it to `GET /v2/inferences/requests/{request_id}` for the call's
status, cost, and fresh 15-minute signed output URLs.

If your client timed out before reading a response, list recent calls instead:
`GET /v2/inferences/requests?limit=20&cursor=...&status=...` returns `{"items": [...],
"next_cursor": "..."}` for your account, newest first. `limit` is 1–100 (default 20), `status` is
optional (`queued` / `running` / `succeeded` / `failed`), and `next_cursor` goes back as `cursor`
for the next page. Each item has the same shape as the single-request response, including
`operation` (`inference`, `edit_tool`, `pixel_fixer.neural`, `lowpoly.generate`,
`assistant.message`, ...).

```python
page = requests.get(
    "https://api.retrodiffusion.ai/v2/inferences/requests",
    headers={"X-RD-Token": "YOUR_API_KEY"},
    params={"limit": 20, "status": "succeeded"},
).json()
# -> {"items": [{"request_id": "3f0c...", "operation": "edit_tool", "status": "succeeded",
#      "request": {"tool_id": "inpainting", ...}, "outputs": [{"url": "https://...", ...}], ...}],
#     "next_cursor": "..."}
```

## Images in: img2img, references, and palettes

All image inputs are **raw base64 with no `data:image/png;base64,` prefix**, RGB without
transparency, and palette images should stay well under 1 MB.

- **img2img** — `input_image` + `strength` (0–1): low = subtle restyle, high = loose inspiration.
  See [`03_img2img.py`](example-scripts/03_img2img.py).
- **Reference images** — RD Core and RD Pro styles accept up to 9 `reference_images`. They guide *style and
  content* without being redrawn — the way to keep a consistent character across images. Generate
  the character once, then pass that output back as a reference. See
  [`04_reference_images.py`](example-scripts/04_reference_images.py).
- **Palette** — `input_palette` constrains output colors to a palette image.

<table>
  <tr>
    <td align="center"><img src="images/ref-base.png" width="200" alt="Reference character"><br><sub>1. generate the character</sub></td>
    <td align="center"><img src="images/ref-variation.png" width="200" alt="Same character, new scene"><br><sub>2. reuse it as a <code>reference_image</code> in a new scene</sub></td>
  </tr>
</table>

## Animations

**Advanced animations are the most powerful workflow** — upload *any* pixel-art image as a start
frame and it comes to life. `input_image` is **required**, `width`/`height` match the frame
(32–256px), and `frames_duration` accepts 4, 6, 8, 10, 12, or 16. Output is a GIF (add
`return_spritesheet: true` for a PNG spritesheet). A neutral pose gives the best character
results. Actions: `walking`, `idle`, `jump`, `crouch`, `attack`, `destroy`, `custom_action`
(describe any motion), `subtle_motion` (ambient scene motion). See
[`05_animation.py`](example-scripts/05_animation.py).

**Rotate** (`rd_advanced_animation__rotate`) is the odd one out: instead of motion it generates
the other seven directional views of the uploaded subject. `input_image` is required
(32–256px, multiples of 8), the `prompt` is an *optional* short description of the subject,
`remove_bg` and `input_palette` work as usual, and `frames_duration` is ignored. The default
output is an 8-frame GIF that turns the subject a full circle; `return_spritesheet: true`
returns a 3×3 PNG sheet instead (each cell the input size, center cell empty, and every view
faces the center of the sheet: top = front view, bottom = back view, left/right = side views,
corners = diagonals). It is the same layout as `rd_animation__8_dir_rotation`, so both feed
the same per-direction workflows. Costs `0.10`. Rotate runs on a single animation provider,
so while that provider is overloaded a rotate task fails fast with `provider_busy` (refunded)
instead of falling back; wait a few minutes and retry.

Three field-tested rules that prevent most animation failures:

1. **Send the native-resolution frame.** A 96px sprite exported at 4× display scale is 384px
   and gets rejected by the 32–256 range. If your pipeline stores upscaled copies, downscale
   back to the true pixel grid first (nearest-neighbor is lossless for integer upscales).
2. **Give motion room.** A sprite whose opaque pixels touch the canvas edge animates badly —
   pad it onto a larger transparent canvas first (e.g. 48×48 content onto 64×64).
3. **Retry once on failure.** Animations fail/time out more often than stills; failed runs are
   auto-refunded, so submit async and retry a failure once with identical parameters
   (`provider_busy` means wait a few minutes first; see [Errors](#errors)). Use
   `frames_duration: 8` for loops (walking/idle), 6 for a snappy single action, 10–12 for
   flowing ambient motion. Transparency carries through: a transparent start frame yields a
   transparent GIF.

<table>
  <tr>
    <td align="center"><img src="images/anim-character.png" width="130" alt="Start frame"></td>
    <td align="center">→</td>
    <td align="center"><img src="images/anim-walking.gif" width="130" alt="Walking animation"><br><sub><code>rd_advanced_animation__walking</code></sub></td>
    <td align="center"><img src="images/anim-landscape.png" width="130" alt="Start frame"></td>
    <td align="center">→</td>
    <td align="center"><img src="images/anim-subtle-motion.gif" width="130" alt="Subtle motion animation"><br><sub><code>rd_advanced_animation__subtle_motion</code></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/anim-dragon.png" width="130" alt="Start frame"></td>
    <td align="center">→</td>
    <td align="center" colspan="4"><img src="images/anim-custom-action.gif" width="130" alt="Custom action animation"><br><sub><code>rd_advanced_animation__custom_action</code> — "flapping its wings and breathing fire"</sub></td>
  </tr>
</table>

```python
payload = {
    "prompt": "slow, heavy steps",
    "prompt_style": "rd_advanced_animation__walking",
    "width": 64,
    "height": 64,
    "num_images": 1,
    "frames_duration": 8,
    "input_image": start_frame_base64,   # required
}

# 8 directional views of a sprite you already have (prompt optional)
payload = {
    "prompt": "",
    "prompt_style": "rd_advanced_animation__rotate",
    "width": 64,
    "height": 64,
    "num_images": 1,
    "input_image": sprite_base64,        # required, 32-256px, multiples of 8
    "remove_bg": True,
    "return_spritesheet": True,          # 3x3 direction sheet; omit for the GIF
}
```

**Prompt-driven animations** (API only — the regular animation styles are retired from the website, still fully available here at the same prices) produce ready-made sprite formats from just a prompt (transparent
GIF output, batch = 1):

<table>
  <tr>
    <td align="center"><img src="images/anim-battle-sprites.gif" width="150" alt="Battle sprites"><br><sub><code>rd_animation__battle_sprites</code><br>idle · walk · jump · attack</sub></td>
    <td align="center"><img src="images/anim-rotation.gif" width="150" alt="8 direction rotation"><br><sub><code>rd_animation__8_dir_rotation</code></sub></td>
    <td align="center"><img src="images/anim-vfx.gif" width="150" alt="VFX explosion"><br><sub><code>rd_animation__vfx</code></sub></td>
  </tr>
</table>

More: `rd_animation__four_angle_walking` (48px), `rd_animation__four_angle_walking_idle` (48px),
`rd_animation__small_sprites` (32px, batch ≤ 16), `rd_animation__any_animation` (64px),
`rd_animation__big_animation` (128px).

```python
payload = {
    "prompt": "corgi wearing a party hat",
    "prompt_style": "rd_animation__four_angle_walking",  # 48x48 only
    "width": 48,
    "height": 48,
    "num_images": 1,
}
```

## Tilesets

`rd_tile__tileset` builds a full wang-style tileset from one prompt (tile size 16–32px). See
[`06_tileset.py`](example-scripts/06_tileset.py).

<table>
  <tr>
    <td align="center"><img src="images/api-tileset.png" width="180" alt="Tileset"><br><sub><code>rd_tile__tileset</code>, 16px tiles</sub></td>
    <td align="center"><img src="resources/single_tile.png" width="180" alt="Single tile"><br><sub><code>rd_tile__single_tile</code></sub></td>
  </tr>
</table>

`rd_tile__tileset_advanced` takes an inside and an outside texture via `prompt` / `extra_prompt`
(and optional `input_image` / `extra_input_image`). Also: `rd_tile__single_tile` (16–64px),
`rd_tile__tile_variation` (16–128px, input image required), `rd_tile__tile_object` (16–96px),
`rd_tile__scene_object` (64–384px).

## Pricing

Cost depends on style family and image count (image styles are flat per image at any size). `check_cost` is always authoritative
and free; these formulas are current at the time of writing:

- **`rd_lite`:** `0.05 * num_images` (flat at any size)
- **`rd_fast`** (and `rd_mini__fast_*`): `0.03 * num_images`
- **`rd_plus`** and **`rd_mini`:** `0.06 * num_images`
- **Tiles** (`rd_tile__single_tile`, `tile_variation`, `tile_object`, `scene_object`): `0.06 * num_images`
- **`rd_core`:** `0.10 * num_images` (flat at any size)
- **`rd_pro`:** `0.18 * num_images` up to `256px`, `0.26 * num_images` above `256px` (up to `512px`)
- **Advanced animations:** `0.14` (`custom_action` and `subtle_motion`: `0.25`; `rotate`: `0.10`)
- **Animations:** `0.07` (`any_animation`, `big_animation` and `8_dir_rotation`: `0.25`)
- **Tilesets** (`rd_tile__tileset` / `_advanced`): `0.10`
- **Low-Poly 3D models:** by size, generate `0.25`-`3.00`, revise `0.20`-`1.50`, animate `0.15`-`1.00`
  (table in [Low-Poly 3D models](#low-poly-3d-models); free estimate: `POST /v2/lowpoly/estimate`)

Credits cannot be purchased through the API. Keep long runs alive with auto-refill (Payment
Methods), or ask about monthly invoicing for teams/enterprise via
[Discord](https://discord.gg/retrodiffusion) or support@retrodiffusion.com.

## Edit tools

Edit tools post-process one image and return one edited image. Their canonical request and
response fields use `snake_case`, matching `/v2/inferences`. See the
[canvas edit tools guide](EDIT_TOOLS.md) and the runnable
[`09_edit_tools.py`](example-scripts/09_edit_tools.py) example.

- `GET /v2/edit/tools` — the authoritative list of currently available tools, their fields, and costs.
- `POST /v2/edit/tools/{tool_id}` — run a tool and wait for the result.
- `POST /v2/edit/tools/{tool_id}/tasks` — queue the same request and get a `task_id` back at once
  (`202`). Poll `GET /v2/edit/tasks/{task_id}` until `status` is `succeeded` or `failed`.
- `POST /v2/edit/tools/{tool_id}/estimate` — cost and time estimate without running.

`image_edit`, `inpainting`, `outpainting`, and `seam_tiling` run on RD Core (its default style) and usually take
5-30 seconds. Use the task endpoints
whenever your client, proxy, or gateway times out requests in under about 60 seconds. A
dropped synchronous request still runs and is charged; its result can then only be recovered from
[API Activity](#api-activity-every-calls-result-for-24-hours) within 24 hours. On the task
endpoint, `custom_id` is an idempotency key: resubmitting with the same `custom_id` returns the
original task without charging again. Task results arrive as a hosted URL in `output_urls`. See
[running a tool as a task](EDIT_TOOLS.md#run-a-tool-as-a-task-no-long-held-connection).

| Tool | Cost | Key inputs |
| --- | --- | --- |
| `image_edit` | $0.12 | `input_image` (≤256px), `prompt`, `seed?` |
| `inpainting` | $0.12 | `input_image`, `prompt`, `mask_image` |
| `outpainting` | $0.12 | `input_image`, `expand_left/right/top/bottom` |
| `seam_tiling` | $0.12 | `input_image`, `tile_x`, `tile_y`, `seam_width` |
| `background_remover` | $0.01 | `input_image`, `transparency_threshold?`, `force_solid_pixels?` |
| `color_style_transfer` | $0.01 | `input_image`, `extra_input_image` |
| `color_reducer` | $0.001 | `input_image`, `color_count?`, `dither_mode?`, `dither_strength?` |
| `palette_converter` | $0.001 | `input_image`, `input_palette`, `dither_mode?`, `dither_strength?` |
| `k_centroid_downscale` | $0.001 | `input_image`, `width`, `height` |
| `pixel_correction` | $0.001 | `input_image` |
| `rotate` | $0.001 | `input_image`, `rotation_degrees?` |

For inpainting, use a same-size RGBA PNG mask with transparent protected
pixels and opaque editable pixels. A true grayscale mask also works: black is
protected and values greater than `12` are editable. A fully opaque RGB/RGBA
mask selects the entire image. See [the mask format guide](EDIT_TOOLS.md#inpainting-mask-format)
for a complete example.

Every tool charges before running and refunds automatically on failure; animated inputs are charged
per frame. `GET /v2/edit/tools` and the estimate endpoint report the API price, and an account that
cannot cover a run gets `402 not_enough_balance`. Responses include
`base64_images`, `output_urls`, `balance_cost`, `charged`, and `remaining_balance`.

> **The result may be in either field.** `image_edit`, `inpainting`, and `outpainting` normally
> return an **empty** `base64_images` and deliver the image only as a hosted URL in
> `output_urls` — download it. The other tools return inline base64. Code that only reads
> `base64_images` silently loses those tools' results while still being charged; always check
> `base64_images` first, then fall back to fetching `output_urls[0]`.

## Pixel Fixer

Pixel Fixer restores enlarged, softened, AI-rendered, or compressed pixel art to its detected
native grid for $0.002 per call (standard) or $0.005 (neural) and returns only one raw base64 PNG:

```python
from rd_client import fix_pixel_art, image_to_base64, save_images

result = fix_pixel_art(input_image=image_to_base64("soft-sprite.png"), engine="standard")
save_images(result, "fixed-sprite")
```

- `POST /v2/pixel-fixer/standard` — native Rust detector and reconstructor.
- `POST /v2/pixel-fixer/neural` — neural reconstruction with optional positive target `width` and
  `height` values.
- Both accept exactly one PNG/JPEG source as raw base64, a data URI, or a public HTTPS
  `image_url`, charge before running (refunded automatically if the call fails), and share a
  per-token limit of 10 requests per minute (120 once the account has made a purchase).
- Decoded sources may contain up to 16 megapixels. Base64 requests are capped at 900,000
  serialized bytes; URL downloads are capped at 20 MB and bypass that request-body limit.

See [`PIXEL_FIXER.md`](PIXEL_FIXER.md) for the exact contract, limits, errors, and runnable example.

## User styles

Create, update, and delete custom styles built on the RD Pro reference-image template. Fields
outside the template are rejected.

```python
payload = {
    "name": "My RD Pro Style",                 # required
    "description": "A polished look for item art",
    "style_icon": "sparkles",
    "reference_images": ["<base64>"],          # 1 to 8 images of any size/aspect; required when creating
    "auto_analyze": True,                      # optional: auto-fills unset captions, prompt template & transparency
    "user_prompt_template": "Pixel art styled {prompt}, with 1px outlines.",  # must contain {prompt}
    "force_palette": False,
    "force_bg_removal": False,
    "min_width": 64,                           # optional range (64-512); omit max_* to force a fixed size
    "min_height": 64,
    "max_width": 512,
    "max_height": 512,
}
# POST /v2/styles -> {"prompt_style": "user__my_rd_pro_style_1a2b3c4d", ...}
# use that prompt_style in /v2/inferences.
```

Creation accepts **1 to 8** reference images of any size or aspect ratio and supports outputs up to
`512×512`. `PATCH /v2/styles/{style_id}` updates the same fields (all optional; omit or use null to
retain the current references); `DELETE /v2/styles/{style_id}` removes it.

## Assistant sessions (beta)

A conversational layer over the whole generation API: describe what you want
in plain language, and the assistant picks the model, style, size, and
settings, proposes a **plan with an exact price**, and generates once you
approve — including multi-step work like "make a fox sprite, then animate it
walking". Messages cost a flat $0.01 (auto-refunded if the turn fails),
decisions are free, and approved plans bill each generation at the standard
rates shown on the plan before you commit. Sessions idle out after 5 minutes
(there's a free keep-alive ping); results live on in your account history
with permanent URLs. An `auto_approve_budget_usd` setting lets unattended
automations skip the approval round-trip under a hard per-plan spending cap.
The assistant makes 2D pixel art by default and Low-Poly 3D models when the
message asks for 3D; it can then revise and animate those models (3D results
arrive as `asset3d` events).

```python
sid = post("/v1/assistant/sessions", {})["id"]
turn = post(f"/v1/assistant/sessions/{sid}/messages",
            {"message": "A 32x32 slime enemy with a bounce animation"})
# poll GET /v1/assistant/sessions/{sid}/turns/{turn_id} -> plan proposed
post(f"/v1/assistant/sessions/{sid}/decision", {"decision": "approve"})
# poll again -> image events with hosted URLs + an honest summary
```

See [`ASSISTANT.md`](ASSISTANT.md) for the full contract (events, plan
shape, refunds, concurrency) and
[`12_assistant_session.py`](example-scripts/12_assistant_session.py) for a
complete interactive client.

## Errors

V1 remains unchanged and may return string, list, or structured detail:

```json
{"detail": {"code": "inference_failed", "message": "Unable to run inference."}}
{"detail": [{"msg": "Not enough balance."}]}
{"detail": "Not Found"}
```

V2 always returns:

```json
{"error": {"code": "inference_failed", "message": "Unable to run inference.", "request_id": "..."}}
```

Validation may add safe `details.issues`. Preserve the matching
`X-Request-ID` and `Retry-After`; branch on `code`, never `message`. The Python
and JavaScript examples parse both versions. They never retry a paid failure
across versions.

| Status | Meaning |
| --- | --- |
| `400` | V1 invalid input or insufficient balance; v2 semantic invalid input. |
| `401` | Missing or invalid `X-RD-Token`. |
| `402` | V2 account cannot fund the request. |
| `403` | Valid token without permission. V1 retains legacy credits behavior. |
| `404` | Task, request, or style not found (or not owned by this key). |
| `409` | Idempotency key reused with different inputs or another resource conflict. |
| `422` | Request body failed validation (wrong types, missing required fields). |
| `429` | Rate limited — respect the `Retry-After` header. |
| `500` | Unexpected internal failure. |
| `502/503/504` | V2 provider failure, temporary unavailability, or timeout. Retry only when safe. |

Failed async tasks carry the same codes in `error` on `GET /v2/inferences/tasks/{task_id}`.
Failed generations are always refunded. The generation failures you are most likely to see:

| Code | Status | Meaning | Retry? |
| --- | --- | --- | --- |
| `inference_failed` | `502` | The generation failed. | Once, with identical parameters. |
| `provider_busy` | `503` | The animation provider is overloaded and the job was rejected before it started. `rd_advanced_animation__rotate` has no alternate provider, so it sees this most. | Yes, after a few minutes. |
| `provider_timeout` | `504` | The animation took too long and was cancelled. | Yes. |
| `request_timeout` | `504` | The generation exceeded its execution deadline. | Yes. |

Check `GET /v2/status` (no key required) before large batches.

## Help

- Full docs: https://www.retrodiffusion.ai/app/guide/api
- Discord: https://discord.gg/retrodiffusion
