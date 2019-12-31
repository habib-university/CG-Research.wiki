Welcome to the CG-Research wiki!

Following is a roadmap of the project.
1. Implement the 4 stages of the CG pipeline in Python
    1. Implement screen and framebuffer. [Milestone](https://github.com/habib-university/CG-Research/milestone/1)
        1. Implement screen and framebuffer. [Issue](https://github.com/habib-university/CG-Research/issues/1)
        1. Changes to the framebuffer cause the screen to refresh. [Issue](https://github.com/habib-university/CG-Research/issues/2)
        1. The screen queries the framebuffer asynchronously at a fixed frequency, e.g. 60 Hz, for its contents. [Issue](https://github.com/habib-university/CG-Research/issues/3)
        1. Implement _double buffering_: screen always reads from _front_ buffer, while program writes to _back_ buffer. [Issue](https://github.com/habib-university/CG-Research/issues/4)
    1. Implement Fragment Processor that writes to the framebuffer. [Milestone](https://github.com/habib-university/CG-Research/milestone/2)
        1. Run Shader. [Issue](https://github.com/habib-university/CG-Research/issues/5)
        1. TBD
    1. Implement Rasterizer
        1. Compare various algorithms
        1. TBD
    1. Implement Clipper and Vertex Assembler
        1. Compare various algorithms
        1. TBD
    1. Implement Vertex Processor
        1. Run Shader
        1. TBD
1. Implement parallelization
1. Port to C++
1. Create Assignments