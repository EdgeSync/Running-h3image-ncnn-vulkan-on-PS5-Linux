# Running `h3image-ncnn-vulkan` on PS5 Linux

This document summarizes the steps needed to build and run `h3image-ncnn-vulkan` on Ubuntu running on a PS5, along with the main debugging steps that were needed to get it working reliably.

## Goal

Get H3 image generation working on PS5 Linux with Vulkan acceleration, using the `h3image-ncnn-vulkan` project.

## System

- PS5 running Ubuntu Linux
- AMD Oberon GPU
- Vulkan via RADV
- SSH access to the machine
- Plenty of free space on the main ext4 filesystem

## What we built

The project was cloned and built successfully:

```bash
git clone https://github.com/nihui/h3image-ncnn-vulkan
cd h3image-ncnn-vulkan
git submodule update --init --recursive
cmake -S src -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

The build produced the executable:

```bash
./build/h3image-ncnn-vulkan
```

## Model download

The model is very large. Install the Hugging Face CLI in a Python virtual environment first. Ubuntu blocks system-wide `pip3` installs, so the venv keeps it isolated:

```bash
sudo apt install python3-venv
python3 -m venv ~/hf-venv
source ~/hf-venv/bin/activate
pip3 install "huggingface_hub[cli]"
hf --version
```

Then download the model into `models/` inside the repo:

```bash
cd ~/h3image-ncnn-vulkan
hf download nihui-szyl/h3-image-ncnn --local-dir models \
  "h3image/processor/*" "h3image/text_encoder/*" \
  "h3image/vision/*" "h3image/vae/*" \
  "h3image/transformer/transformer-core.ncnn.*" \
  "h3image/transformer/fixed-modulations-bf16*.bin"
```

The prepared download is about 93.46 GB. The `h3image/transformer/fixed-build/*` producer (about 26.11 GB) is needed only for online conditioning. Keep the `.sha256` sidecars and verify the weights against them.

## First runtime problem

The app initially failed while loading the text encoder and repeatedly printed:

```text
reserve weight file failed
```

This turned out to be a temporary-file / backing-file issue during NCNN’s paged-weight loading path, not a Vulkan failure.

The relevant code path in NCNN is the Linux `TemporaryFile` implementation used by the weight allocator. It reserves a backing file and maps it into memory.

## What the actual failure was

The key discovery came from `strace`. The failure was:

```text
fallocate(...) = -1 EDQUOT (Disk quota exceeded)
```

That meant the program was hitting a size limit on the temporary filesystem, not running out of normal disk space.

## Why that happened

On this system, `/tmp` is a `tmpfs` mount of about 7.1 GB. That was too small for H3’s temporary backing file during model loading.

Checking the mounts showed:

```bash
df -h /tmp /var/tmp
```

`/tmp` was on `tmpfs`, while the main root filesystem was a large ext4 volume with plenty of space.

## Fix

The workaround was to point temp files at a disk-backed directory on the ext4 filesystem:

```bash
mkdir -p ~/h3tmp
TMPDIR=~/h3tmp ./build/h3image-ncnn-vulkan -p "test" -s 512,512
```

That moved the temporary backing file off `/tmp` and onto the roomy root filesystem.

## GPU validation

We verified that the AMD GPU on the PS5 was being used by the Vulkan backend.

### Device detection

Running:

```bash
./build/h3image-ncnn-vulkan --list-devices
```

showed the AMD Oberon device and the CPU fallback:

```text
Vulkan0	AMD Custom Zen 2 (Oberon) (RADV GFX1013)
CPU	AMD Custom Zen 2 (Oberon)
```

### Live GPU activity

During image generation, we also watched:

```bash
watch -n1 cat /sys/class/drm/card0/device/gpu_busy_percent
```

and saw the GPU busy percentage rise above zero while prompts were being processed and images were being generated.

This confirmed that the workload was running on the AMD Vulkan GPU path, not CPU-only rendering.

## Result

With `TMPDIR` set to `~/h3tmp`, the app completed successfully.

A successful run showed:

- text encoder initialization
- transformer initialization
- sampler steps 1/6 through 6/6
- VAE decoder initialization
- final output saved as `out.png`

The final summary from a successful run looked like this:

```text
saved out.png
text encoder: ...
vae encoder: ...
transformer: ...
vae decoder: ...
total: ...
```

## Important runtime behavior

This build is a CLI image generator, not a persistent server. Each run reloads the model and goes through the full initialization path again.

## Practical launch command

For future runs, the reliable command is:

```bash
TMPDIR=~/h3tmp ./build/h3image-ncnn-vulkan \
  -p "your prompt here" \
  -s 512,512 \
  -o output.png
```

## Notes on image quality

The pipeline works, but the model is not especially strong at exact object fidelity. For example, a text-only prompt for a PlayStation 5 may produce a console-like object that does not look exactly like a PS5. A reference image workflow would be better for precise product-like outputs.

## Summary

The main PS5 Linux issues were not Vulkan incompatibility and not a broken build. The real blocker was the default temporary filesystem:

- `reserve weight file failed`
- traced to `EDQUOT`
- caused by `/tmp` being too small
- fixed by setting `TMPDIR` to a directory on ext4

After that, H3 ran successfully on PS5 Linux with Vulkan.

## Test cases

| First Attempt | Second Attempt |
|---|---|
| ![First Attempt](images/out.png)<br><br>**prompt:** `"test"`<br>**Result:** Horrible blob of AI nightmare fuel. | ![Second Attempt](images/ps5_in_space.png)<br><br>**prompt:** `"a PlayStation 5 floating in space, cinematic lighting, highly detailed"`<br>**Result:** A very loose creation of a PS5 — more a cancerous tumour PS5. It is in space though! |

