---
name: render-scene
description: Render physical objects to scale in a static or interactive scene. Use when the user asks for a render, 3D preview or simulation of an object in its space, wants to place an object somewhere ("put this painting here"), wants to see its reach, fit or clearances, or adds or changes an element in an existing scene.
---

# Render Scene

A scene answers a physical question: does it fit, how far does it reach, what does it hit. Use `show-me` for logic and
flows, `animate` for UI motion and `cinetic` for video.

## 1. Inventory the elements

Give every element one role:

| Role | Meaning | Example |
| --- | --- | --- |
| Fixed | Never moves; others collide with it | wall, floor, desk |
| Movable | The user moves it | painting, chair, screen |
| Driven | Follows a movable element | arm segments, cables |
| Ghost | Dashed outline of a reachable position | highest point |

Record its dimensions, attachment point, degrees of freedom, limits and possible collisions. Mark each number as
measured, published or assumed. Ask at once for the measurements that decide the answer, such as the space around the
object; assume the others and render.

### Resolve "this" and "here"

- **This** is the object: take its shape and size from the photo, link or description. Show the user's own image on its
  face when they supply one, such as a painting. When a size comes from a photo, read
  [size from a photo](references/size-from-photo.md).
- **Here** is a surface plus a position on it, indoors or outdoors: wall, floor, ceiling, ground, vehicle interior, or
  the top of another object. When it is unclear, choose the likeliest spot and say so.
- The object being placed is movable and its surroundings are fixed. Make the object fixed when the user confirms its
  position.

### Leave room for people

When people walk past the object or use it, read [space planning](references/interior-design/space-planning.md) and add
the clearances as limits. They are design guidelines, not building rules. Its layout solver needs OR-Tools; use it only
when the user asks for an automatic arrangement.

When the user asks what suits the room, read the matching file: [style](references/interior-design/style-guide.md),
[color](references/interior-design/color-science.md) or [lighting](references/interior-design/lighting-design.md).

Done when every element has a role, every number has a source and every needed clearance is a limit.

## 2. Prove the surface

Use a static image when one view answers the question, and an interactive scene when the user wants to move something.
Before building, draw one trivial frame in the surface where the user will see it. If WebGL is missing there, project
the geometry onto a 2D canvas with a depth buffer, or use SVG. In T3 Code, show the page as the inline HTML reference of
`show-me` describes.

Done when the trivial frame is visible in that surface.

## 3. Build from one model

- Use one unit and one origin, with dimensions as named constants.
- `pose(state)` returns every position. The drawn objects, ghosts and limit checks all read it.
- `blocked(state)` returns the obstacle or limit that forbids a state, or nothing.
- Build fixed elements once. Redraw movable, driven and ghost elements from the state.
- Start with simple shapes at the real size: they are enough to check fit. When the user wants realism, follow the
  [3D model guide](references/threejs-assets/GUIDE.md) to find a model, record its license and scale it.

To add an element, extend the inventory, its geometry and `blocked`. Keep existing behavior.

Done when every element of the inventory is drawn from `pose` and checked by `blocked`.

## 4. Start with direct manipulation

For a three.js scene, read the [interaction guide](references/threejs-interaction/GUIDE.md) for picking and camera
controls. It targets r188: match its imports to the version you load.

The first version has the scene, dragging and a reset button:

- Dragging an element moves it. Dragging the background turns the view.
- Move the element to the point where the pointer ray meets its surface, so a painting slides along the wall and a chair
  along the floor. Use this instead of `DragControls`, which moves it parallel to the screen and off its surface.
- Put a small handle on the element for an axis that dragging cannot express.
- At a limit, the element stops at the last valid position, slides along the obstacle when it can, and shows a short
  reason such as "Stop: the arm touches the wall". Highlight the obstacle. Obstacles are hard stops, without elastic
  over-drag.
- Show ghosts when the user asks for reachable positions: one tab per movement, one label per ghost, and a tab that hides
  them all.
- Apply `mobile-native` for touch.

Add sliders, panels or instructions in the scene only when the user asks for them.

Done when the user can reach every allowed position by dragging or with a handle.

## 5. Verify

Preview every view at desktop and phone width. Simulate a drag to each limit and log the final state and its reason.

Done when every limit has stopped the element with the right reason, dragging to an extreme lands on its ghost, reset
restores the initial state, and labels are readable without overlaps. Say whether the input was simulated or real.

## 6. Answer

Give the physical answer first, then one line on how to move the element. Report the distances needed to install it, such
as height from the floor and from the edges. List the assumptions and name the missing measurement that matters most.
Credit downloaded models that require it. Fit does not prove strength: say when a wall, fixing or support must be checked
for the weight.

When the user supplies a measurement, change the constant, verify again, and say what they gain or lose compared with the
previous version.
