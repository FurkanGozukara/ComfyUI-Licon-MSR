<!-- SECOURSES:START -->
<div align="center">

# Licon MSR for ComfyUI: LTX 2.3 Multi Subject References

**A ComfyUI node that turns up to four subject images and a background into the reference video needed by the LTX 2.3 Licon MSR LoRA.**

<a href="https://www.patreon.com/posts/105023709"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ComfyUI Auto Installer: 1-Click Windows, Linux &amp; Cloud With Presets"></a>
<a href="https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=SkXrYezeEDc"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [liconstudio/ComfyUI-Licon-MSR](https://github.com/liconstudio/ComfyUI-Licon-MSR)

The Licon MSR node by Licon Studio prepares references for LTX 2.3. It fits every subject image on a white canvas, crops the background to the full frame and lines the frames up with the way LTX compresses video, so several people or objects can appear in one new clip.

The SECourses ComfyUI installer adds this node at a tested version. It belongs to the preset "LTX2.3 Licon MSR V2 Multi Subject Reference", and SwarmUI has a matching preset.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=SkXrYezeEDc"><img src="https://img.youtube.com/vi/SkXrYezeEDc/maxresdefault.jpg" width="100%" alt="Audio to Video With LTX 2: Make One Image Sing Any Song in ComfyUI (45-Second Demo)"></a><br><a href="https://www.youtube.com/watch?v=SkXrYezeEDc"><b>Audio to Video With LTX 2: Make One Image Sing Any Song in ComfyUI (45-Second Demo)</b></a><br><a href="https://furkangozukara.com/videos/make-any-image-sing-or-talk-45-second-lip-sync-videos-with-ltx-2/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/): ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models.
- [LTX-2.5 in ComfyUI: Setup, VRAM, Speed, Audio and Low-VRAM Runs](https://furkangozukara.com/guides/ltx-2-5-comfyui-local-video-guide/): LTX-2.5 in ComfyUI: files, setup, enhancer trap, audio to video. RTX 5090: 5 s 1280x704 clip in 40 to 56 s, 23 to 24 s with a new seed; low-VRAM runs.
- [LTX 2 Ultimate Tutorial: ComfyUI & SwarmUI on Windows and Cloud](https://furkangozukara.com/apps/ltx-2-ultimate-tutorial-comfyui-swarmui-on-windows-and-cloud/): LTX2 video tutorial covering ComfyUI and SwarmUI setup, model downloads and ready presets plus Z-Image Base, on GPUs with as low as 6 GB VRAM.
- [AI Video Generation and Animation Apps](https://furkangozukara.com/topics/ai-video/): Local and cloud AI video: Wan, FramePack, LTX, Ovi, CogVideoX, MiniMax H3, Henge video studio, talking avatars and lip sync, with 1-click installers and tutorials.

## 🧩 Related SECourses apps and posts

- **[SwarmUI Update Log: LTX 2.5 Presets, MiniMax H3 Continuation & More](https://www.patreon.com/posts/167877424)**: SwarmUI latest updates: V172 adds multi-frame MiniMax H3 video continuation, and V170 brings 6 LTX 2.5 video presets with two-stage 1080p output and audio. ([guide](https://furkangozukara.com/apps/swarmui-update-log-ltx-2-5-presets-minimax-h3-continuation-more/))
- **[ComfyUI Improvements for MiniMax H3 Video Continuation and LTX 2.5](https://www.patreon.com/posts/167729645)**: ComfyUI V131 lets MiniMax H3 continue videos from the final 1 to 56 frames with its native clip guide, and V129 adds 8 official LTX 2.5 presets with audio. ([guide](https://furkangozukara.com/apps/comfyui-improvements-for-minimax-h3-video-continuation-and-ltx-2-5/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))

## ❓ Questions and answers

**How do I use several reference images with LTX 2.3?**

Install ComfyUI with the [SECourses installer](https://www.patreon.com/posts/105023709) and open the preset "LTX2.3 Licon MSR V2 Multi Subject Reference".

**Is the background image required?**

Yes. The node needs one background, and the four subject inputs are optional.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# ComfyUI-Licon-MSR

## Latest Bug Fix — New ComfyUI Compatibility

- Fixed the `Value not in list` error for the `frame_count` property on newer ComfyUI frontends.
- `frame_count` dropdown values are now serialized using ComfyUI's supported string-based `COMBO` format and converted back to integers before processing.
- Existing workflows that store `frame_count` as an integer remain supported, while newer workflows that submit values such as `"25"` as strings now work correctly.

A ComfyUI custom node for creating fixed-frame MP4 reference videos from multiple subject images and a background image, designed for LTX 2.3 MSR (Multiple-Subject-Reference) LoRA workflows.

## Latest Update

- Updated frame allocation to align reference images with LTX's 8x temporal VAE compression boundaries.
- Subject images (`1`-`4`) are resized proportionally and always kept complete; unused canvas space is filled with white.
- The background image is resized proportionally to cover the full canvas and center-cropped when necessary.
- Added `49`, `57`, and `65` frame options.

## Node

- Display name: `Licon MSR`
- Category: `Licon/MSR`

## Inputs

- `1`: optional image
- `2`: optional image
- `3`: optional image
- `4`: optional image
- `background`: required image
- `width`: output video width
- `height`: output video height
- `frame_count`: `17`, `25`, `33`, `41`, `49`, `57`, or `65`

## Behavior

Images are processed in this fixed order:

```text
1 -> 2 -> 3 -> 4 -> background
```

Disconnected `1` to `4` inputs are skipped. `background` is always required and always placed last.

Subject images are proportionally fitted inside the configured dimensions without cropping and centered on a white canvas. The background proportionally covers the full canvas and is center-cropped if its aspect ratio differs. Frames are assigned in LTX-aligned temporal groups, and the node outputs an `IMAGE` frame sequence for downstream video processing.

## Installation

Clone this repository into the ComfyUI `custom_nodes` directory:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/liconstudio/ComfyUI-Licon-MSR
```

Install requirements if needed:

```bash
pip install -r ComfyUI-Licon-MSR/requirements.txt
```

Restart ComfyUI after installation.
