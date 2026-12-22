# dt-depth-models

depth models for darktable, packed as `.dtmodel` files - they work out whats near and whats far in a photo, so you can mask by distance.

stock darktable has no depth mask (yet), so you need [danktable](https://github.com/bazdesh/danktable), for now the `depth-mask` branch.

- **depth anything v2 small** - 92 MB, does thin details well, struggles with glass

### install

preferences > AI > *install from repository…* > *manage repositories…*, add `bazdesh/dt-depth-models` and pick the model. or grab the `.dtmodel` from [releases](https://github.com/bazdesh/dt-depth-models/releases) and use *import from file…*

### credits

[Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) by Lihe Yang et al., onnx version by [fabio-sim](https://github.com/fabio-sim/Depth-Anything-ONNX), both Apache-2.0. I only added the darktable config and packed it.
