## README Reflection — CS 330 Final Project

**How do I approach designing software?**

Before this course, my "design process" was mostly just opening an editor and starting. Building the desk scene forced me to actually plan before touching code — I had to look at a reference photo and break it down into primitives before I could write a single `Draw` call. The mug handle is a good example: there's no torus primitive in this library, so the design step was figuring out *how* to approximate one — seven cylinder segments placed using sine/cosine around an arc — before I wrote any code for it. That's a new skill for me: decomposing a complex shape into the primitives I actually have access to, instead of assuming I need the "right" shape to exist.

My process ended up being: look at the reference object, identify the simplest primitives that could combine to form it, sketch out rough position/rotation math on paper, then implement and adjust. The book is the clearest case — instead of one box, I used four stacked boxes so the layering would actually read as a book instead of a slab.

That decomposition habit is going to carry over into any future work, graphics or not. Most complex problems are really a handful of simple pieces in the right configuration — the skill is seeing the pieces.

**How do I approach developing programs?**

The biggest shift was treating iteration as the default, not a fallback. Early on I assumed once the math for an object's position was right, it was done. The pencil disproved that fast — getting the eraser, ferrule, body, cone tip, and graphite point to line up required understanding that a rotated cylinder of length L centered at position x extends L/2 in each direction. I didn't get that right the first time. I got it right the third time, after watching pieces overlap or leave gaps and adjusting the math each pass.

The other big strategy shift was debugging by isolating variables instead of guessing. The black-screen lighting bug is the one I'll remember — I had a Phong lighting setup that should've worked, and the screen was just black. It turned out my C++ uniform names (`lightSources[]`) didn't match what the GLSL shader expected (`pointLights[]`). Nothing crashed, nothing errored, it just silently failed. That taught me to check the seams between systems — C++ and shader code, in this case — before assuming the logic itself is wrong.

By the final milestones I was reflexively checking things like file paths and exact naming (`.jpg` vs `.jpeg` cost me a working session) before diving into more complex theories. My approach went from "the code is probably wrong" to "let me rule out the boring stuff first."

**How can computer science help me in reaching my goals?**

Computational graphics gave me a much better intuition for spatial math — transformations, coordinate spaces, how rotation and translation interact — that I don't think I'd have gotten as concretely from a textbook. Doing it hands-on, watching a mug handle clip through itself because of an arc miscalculation, makes the math stick in a way derivations on paper don't.

Professionally, this project is also the first thing in my portfolio that demonstrates a full pipeline: geometry, texturing, lighting, and camera controls working together in a real-time application, with documentation showing the reasoning behind the decisions. Even outside of graphics-specific roles, the debugging discipline and the comfort with low-level rendering concepts (shaders, uniforms, the render loop) are skills that show up anywhere performance or visual fidelity matters — game dev, simulation, data visualization, AR/VR.
