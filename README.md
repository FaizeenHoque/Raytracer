# Raytracer

so basically, this is a GPU path tracer and scene editor i built as a learning project. it renders scenes in real time and uses progressive sampling to gradually clean up the image while the camera stays still. there's also an ImGui editor where you can create objects, mess around with materials, and adjust pretty much everything in the scene.

## what is raytracing?

raytracing is basically a way of rendering images by simulating how light behaves.

instead of just drawing the surfaces that the camera can see, we shoot rays into the scene and figure out what happens when they hit something. does the light bounce off? does it scatter in another direction? does the object emit light itself?

by repeating this process, we can simulate things like reflections, shadows, lighting, and depth of field.

## how does it work?

for every pixel on the screen, the renderer shoots one or more rays from the camera into the scene. these rays can hit objects like spheres and triangles.

when a ray hits something, the material determines what happens next. a rough surface scatters the ray in different directions, while a smooth surface reflects it. emissive materials can also act as light sources.

the ray keeps bouncing around until it reaches the maximum number of bounces or stops contributing to the result.

since we're using random samples to calculate lighting, a single frame can look pretty noisy. to fix that, the renderer keeps an accumulation buffer and averages samples from previous frames with new ones. basically, the longer you leave the camera still, the cleaner the image gets.

moving the camera resets the accumulation because we don't want samples from an old camera position affecting the new view.

## how this raytracer is built

the application uses OpenGL to draw a fullscreen quad, but the actual path tracing happens inside a GLSL fragment shader running on the GPU.

spheres and triangles are passed to the shader through uniform buffers. cubes and quads are converted into triangles before being sent over.

the default scene has a procedural sky, ground, and sun. you can also create your own light sources using emissive materials.

the editor starts with an empty scene, so you can build everything yourself. there's a Scene panel for the render preview, a Hierarchy panel for managing objects, and a Properties panel where you can edit their transforms and materials.

## features

you can create spheres, cubes, and quads directly from the editor and change pretty much everything about them, including their position, rotation, scale, colour, emission, smoothness, and specular probability.

you can also tweak the raytracing settings, such as maximum bounces, rays per pixel, and accumulation. the camera has its own set of settings too, including field of view, clipping planes, orientation, focus distance, divergence, and defocus.

there's also a render panel where you can set a target sample count, start a progressive render, and cancel it whenever you want. once you're happy with the result, you can capture it as a PNG.

projects can be saved and loaded as well. project files are saved to `~/Downloads/project.json`, while captured images go into `~/Downloads`.

## tech stack

the whole thing is written in C++17. OpenGL 3.3 handles rendering, GLFW handles the window and input, Dear ImGui is used for the editor interface, GLAD loads OpenGL functions, and GLM handles all the vector and matrix maths.

CMake takes care of the build process. GLFW and GLM are fetched automatically, while Dear ImGui and the project source files are included in the repository.

## installation

you'll need CMake 3.20 or newer, a C++17 compiler, Python 3 with the `glad` package, and the OpenGL and X11 development libraries on Linux.

on Debian or Ubuntu, install the dependencies using:

```bash
sudo apt install build-essential cmake python3 python3-pip libgl1-mesa-dev xorg-dev
python3 -m pip install glad
```

then build the project:

```bash
cmake -S . -B build
cmake --build build
```

## running

run the application from inside the build directory. this is important because the program loads its shaders from `../shaders`.

```bash
cd build
./raytracer
```

to move around the scene, hold the right mouse button while hovering over the Scene panel. use `W`, `A`, `S`, and `D` to move around, `E` or `Space` to move up, and `Q` or `Left Ctrl` to move down. press `R` to reset the camera.

moving the camera resets the accumulation buffer.

## editing and rendering

to create something, right-click an empty area in the Hierarchy and select **Create Object**. you can add spheres, cubes, and quads.

select an object to edit its properties. any changes to the scene or camera automatically reset the accumulation, so the renderer starts working on the updated scene.

the Options menu contains the raytracing and camera settings. for a final render, go to the Render panel, set your target sample count, and hit **Render**. you can cancel it whenever you want, and **Capture** saves the current result as a PNG.

if you want to mess with the code and create scenes programmatically, the object and scene definitions are in `src/objects` and `src/headers/scene.h`. the default scene is set up inside `Scene::Setup()` in `src/scene.cpp`.

## screenshots

![Reflective Room](assets/screenshots/Reflective_Room.png)

![Reflective Spheres](assets/screenshots/Reflective_Spheres.png)

![Focus Blur](assets/screenshots/Focus_Blur.png)

![Editor Preview](assets/screenshots/EditorPreview.png)

## credits

built using GLFW, GLAD, and GLM.

a lot of what i learned while making this came from graphics programming tutorials and resources shared by the open-source community.

special thanks to [Sebastian Lague](https://www.youtube.com/watch?v=Qz0KTGYJtUk&list=PLFt_AvWsXl0dlgwe4JQ0oZuleqOTjmox3) for his raytracing series. it was a really useful resource for understanding how all of this works.

other resources i found useful:

[Ray Tracing in One Weekend](https://raytracing.github.io/)

[Casual Shadertoy Path Tracing 1: Basic Camera, Diffuse, Emissive](https://blog.demofox.org/2020/05/25/casual-shadertoy-path-tracing-1-basic-camera-diffuse-emissive/)
