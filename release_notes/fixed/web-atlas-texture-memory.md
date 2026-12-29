gpui_renderer_wgpu: Free the GPU memory of dropped images and glyph textures
right away on WebGPU. Apps that draw a new image each frame could hold several
gigabytes until the browser collected garbage.
