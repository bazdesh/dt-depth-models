# dt-depth-models

depth models for darktable, packed as `.dtmodel` files - they work out whats near and whats far in a photo, so you can mask by distance.

stock darktable has no depth mask (yet), so you need [danktable](https://github.com/bazdesh/danktable).

- **depth anything v2 small** - 92 MB, the fastest, does thin details well, struggles with glass
- **depth anything v2 large** - 619 MB, a lot better with people and fine shapes, slower. non-commercial use only
- **infinidepth** - 570 MB, the most subtle gradations, the slowest one. free for personal use, companies have to [register](https://github.com/zju3dv/InfiniDepth/blob/main/LICENSE) with its authors first

the two big ones need about 5 GB of free memory.

### install

preferences > AI > *install from repository…* > *manage repositories…*, add `bazdesh/dt-depth-models` and pick the model. or grab the `.dtmodel` from [releases](https://github.com/bazdesh/dt-depth-models/releases) and use *import from file…*

### credits

[Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) by Lihe Yang et al., onnx version by [fabio-sim](https://github.com/fabio-sim/Depth-Anything-ONNX), small is Apache-2.0, large is [CC-BY-NC-4.0](https://creativecommons.org/licenses/by-nc/4.0/).

[InfiniDepth](https://github.com/zju3dv/InfiniDepth) by ZJU3DV, Zhejiang University, built with [DINOv3](https://github.com/facebookresearch/dinov3) by Meta. its licenses are in [licenses](licenses) and inside the `.dtmodel`.

the darktable configs, the infinidepth to onnx conversion and the packing were done by Claude (Anthropic).
