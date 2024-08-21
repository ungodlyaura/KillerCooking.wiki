**The coding standard for this game is using Unreal Engines coding standard.**
- https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/DevelopmentSetup/CodingStandard/

## 1. **Naming Conventions**
- **Blueprints**: Use BP_(blueprint)
- **Variables**: Use descriptive names with PascalCase (PlayerHolding, CookingTime). Booleans start with "b" (bCanMove, bGamePaused).
- **Events**: Use PascalCase with a verb that describes the action (OnInteract, Startup).

## 2. **Blueprint/Node Organization**
- **Comment Boxes**: Place comment box (right click > create or hold c and click) over related nodes and give title of what it does.
- **Reroute Nodes**: Try to avoid grouped up jumbled mess of wires using reroute nodes.
- **Node Alignment**: Keep nodes progressing from left to right.

## 3. **Performance**
- **Tick Events**: Try to use only the tick event in BP_ThirdPerson, by using the seconds variable.
- **Event-Driven/Bindings**: Try to use events to start actions instead of constantly checking variables. This includes using bindings, as they check variables every frame.

## 4. **Commenting**
- **Tooltips**: Use to explain what a variable/node is for.
- **Comments**: Explain what groups of node's are for (even within other comments).
- **Print**: Mainly for debugging but can be used for information as well.

## 5. **Debugging**
- **Print Strings**: Create print statements of parts of the code you are unsure are being run, print variables you are unsure being set, etc.
- **Breakpoints**: Create a breakpoint to stop game and let you inspect variables at a current time for example.

