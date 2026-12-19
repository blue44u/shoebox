# Shoebox

**A personal 3D shoe collection built from phone photos with Gaussian splatting.**
[简体中文](README.zh-CN.md) · [Run the app](docs/setup.md) · [Rendering experiments](docs/details.md)

![Three shoes rotating against white backgrounds, rendered from reconstructions](demo/orbit.webp)

I wanted a digital shoe shelf where I could turn a shoe around, read the little badge on its side and look under the laces. A sneaker makes a surprisingly good test subject. The same view can contain thin cords, shiny eyelets, tiny letters and fabric with almost no contrast.

**Try it without a GPU.** [Download the project](https://github.com/blue44u/shoebox/archive/refs/heads/main.zip), unzip it and open [`demo/index.html`](demo/index.html) in a browser. Drag to rotate, press Space to play and use the arrow keys to inspect one frame at a time. The four V21.1 orbits are pre-rendered and work offline. Each shows one shoe from 120 viewpoints.

V21.1 uses depth to align neighboring frames and reduce flicker as the shoe turns. The blue sneaker and the polka-dot shoe also use hand-selected patches from the original photos. Look closely at the heel of the polka-dot shoe and you may still see the lettering double at an angle.

## Build a shelf

The [local app](shoebox/) accepts 2–8 overlapping photos of one stationary shoe. It uses FreeSplatter-O to reconstruct a 3D Gaussian scene. You can rotate it in the browser, revisit saved pairs, inspect capture coverage and export PLY, splat or MP4 files. The app interface is in Chinese.

```bash
git clone https://github.com/blue44u/shoebox.git
cd shoebox
# Follow docs/setup.md to install the native renderer and fetch assets.
python -m shoebox.cli serve --host 127.0.0.1 --port 7860
```

[Installation and first reconstruction](docs/setup.md) covers Linux, NVIDIA CUDA and model downloads. The app stores inputs and results locally and has no authentication. Keep it on localhost.

## What happens at a shoelace?

Across an occlusion boundary, a single depth estimate can put texture somewhere between a lace and the fabric beneath it. The [V21 research module](research/) estimates two visible depths, checks support in each input camera and projects detail from the photos. For small printed labels, an optional hand-selected region provides a local texture map.

| Earlier offline render | With layered projection and a selected label |
| --- | --- |
| ![Earlier blue shoe badge](docs/5890-base.png) | ![Rerendered blue shoe badge](docs/5890-joint.png) |

Both columns are renders. The lettering is easier to read, but the lower edge of the O still has a faint mark. [See the insole, laces and evaluation notes](docs/details.md).

The recorded orbits and detail crops come from separate AnySplat-based experiments. The public app runs the FreeSplatter-O baseline. The research module takes calibrated photos and Gaussians as inputs. It is not wired into the app. The original photo collection, custom checkpoints and per-shoe caches stay private.

## Test the research code

```bash
python -m pip install numpy
python -m research.synthetic
```

The numerical test runs on CPU. See [the renderer guide](research/README.md) for the CUDA test and input conventions.

## Credits

Built with [FreeSplatter](https://github.com/TencentARC/FreeSplatter), [AnySplat](https://github.com/Sage-PhysicalAI/AnySplat), [gsplat](https://github.com/nerfstudio-project/gsplat), [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) and [Three.js](https://github.com/mrdoob/three.js). See [third-party sources and notices](THIRD_PARTY.md) for the components and sample data. No pretrained weights are included.
