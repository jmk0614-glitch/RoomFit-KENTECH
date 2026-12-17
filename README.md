# Assignment 4 – RoomFit: KENTECH Dorm Room Simulator

Course: Data Literacy Foundations (2026 Fall)  
Student: Jeong Minkyeong (20260328)

Service direction: **an interactive dorm room decorating simulator for KENTECH students.** Students select their dormitory room type, arrange furniture accessories and decorations, and prepare a personalized move-in checklist before moving in.

## Room types

| Room type | Description |
|---|---|
| Four-person unit | Individual private room in a four-person unit |
| Two-person unit (without living room) | Larger individual private room |
| Two-person unit (with living room) | Individual private room with a loft bed and desk underneath |

Room layouts are based on dormitory photos and floor plans. Dimensions are approximate.

## Files

```
index.html    # website, including HTML, CSS and JavaScript
README.md     # project overview, features and instructions
```

The website uses the Canvas API to render rooms and objects, and localStorage to save room designs and checklist items. No external dataset, additional libraries or backend server is required.

## How to run

1. Download or clone this repository.
2. Open `index.html` in a web browser (Chrome is recommended).

No installation or build command is required.

## Website contents

1. Welcome screen and dormitory room type selection.
2. Room decorating studio: place items by clicking or dragging them into the room, including onto desk shelves.
3. Item customization: change colors, sizes and X, Y and Z-axis rotation; duplicate or delete items.
4. Room customization: change blanket and pillow colors, rotate the room view, zoom and switch between day and night modes.
5. Saved rooms: save and reload room designs or download an image.
6. Move-in checklist: add personal items, mark them as completed and add items used in the decorated room.

## Limitations

Room dimensions and furniture sizes are estimates. Canvas-based rendering has limitations in realistic 3D visualization, object occlusion and collision detection. Saved designs and checklist items are stored locally in the user's browser.

## Deployment

The website can be deployed on Vercel as a static website. Select the GitHub repository, use the `Other` framework preset and leave the build command empty.

Repository: https://github.com/jmk0614-glitch/RoomFit-KENTECH

Deployed service: https://roomfit-kentech.vercel.app/

## Reports

Product Requirements Document (PRD) and AI Development Report (submitted separately).
