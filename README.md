# XENOFLOW 0.5.4

Focused functionality and performance update based on the 0.5.3 development source.

## Changes in 0.5.4
- Node influence radius now uses device-pixel-correct scaling, matching node placement and rendering.
- Node strength uses a clearer, stronger falloff curve; zero strength disables the force.
- Each particle group now has one independently editable solid color, using the same native color-picker approach as nodes. Existing multi-color groups are migrated to their first color.
- Particle trails use a pair of off-screen WebGL framebuffers. The previous frame is faded on the GPU and new particle positions are drawn into the buffer, so trail history is visual-only and adds no physics entities.
- Trail persistence and opacity are separated: persistence controls fade rate; opacity controls particle/trail brightness.
- Added a general Simulation speed control in Dynamics (0.25×–4×), below the core node, trail, and color work in priority.
- Cached each group's RGB color to avoid parsing a hex color for every particle on every frame.

## Notes
- The trail buffer is shared across groups; each group's Trail intensity still controls that group's contribution.
- The simulation speed control scales the simulation time step; very high values may be more demanding on slower devices.
- Device rendering and sustained performance still need validation on the target Android device.
