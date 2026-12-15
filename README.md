# CS-330: Computational Graphics and Visualization

Carlos Sotelo

## Project overview

My final project recreates a desktop scene containing a monitor, keyboard, mouse, coffee mug, stack of books, and pencil holder. The application uses C++ and OpenGL to combine primitive shapes, apply textures and lighting, and support interactive camera navigation. Users can move through the scene, adjust travel speed, and switch between perspective and orthographic projection.

## Project artifacts

- [Final 3D scene project ZIP](CS330_FinalProjectSubmission.zip)
- [Design decisions document](CS330_Final_Project_Design_Decisions.docx)

## How do I approach designing software?

I approach software design by breaking a larger problem into smaller parts and identifying what each part needs to accomplish. For this project, I studied the reference photograph and identified the primitive shapes that could represent each object. I started with the monitor, established its proportions, and then added the remaining desktop objects. This helped me manage the scene's complexity while maintaining a consistent layout.

The project strengthened my ability to plan geometry, use transformations, and choose textures and material properties. I refined the design through the milestones and incorporated feedback about the monitor support, hollow mug, and layered book construction. In future work, I can apply this approach by building a small working version first, testing its main features, and adding detail in manageable stages.

## How do I approach developing programs?

I develop programs by implementing a working foundation and refining it through testing and iteration. My approach evolved from drawing individual shapes to organizing complete objects into functions such as DrawMonitor and DrawKeyboard. DrawPart provides a common path for transformations, textures, and materials, while MakeLathe reuses a geometric profile to generate different shapes. Loops also reduce repeated code for keyboard keys and books.

Iteration helped me address problems that were difficult to identify from the source code alone. I checked object placement visually, adjusted texture scaling and lighting, and revised camera controls. When projection switching was difficult to verify, displaying the active mode in the window title made the behavior easier to check. I also learned that testing a packaged application requires checking its resources and folder structure. Future projects will benefit from this combination of modular code, incremental builds, visual checks, and deployment testing.

## How can computer science help me in reaching my goals?

Computer science gives me tools to turn ideas into applications and solve problems systematically. Computational graphics connected programming with linear algebra through practical work with coordinates, vectors, and transformation matrices. These skills will support future coursework involving mathematics, simulations, and software development.

Professionally, I can expand on this experience through interactive interfaces, visualizations, and training applications. Creating a scene that responds to user input helped me think about usability alongside technical correctness. Debugging, reusable functions, resource management, and performance considerations will also remain useful in software projects beyond graphics. I would like to continue learning about realistic shadows, reflections, and techniques for rendering more detailed environments efficiently.
