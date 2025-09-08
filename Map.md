# Map
![map-main.png](illustrations/map-main.png)

To open a new map, click the corresponding button if no maps are open, or click **+** to the right of all map tabs. To add a map to a campaign, use the menu `Campaign -> Add -> Map`.

You can open any jpg, png, bmp image or the custom dam (DM-assist map) format.

Tools are described below. Press `esc` to deactivate any tool.

Move the map using LMB with no active tool, or MMB with an active tool. Zoom with the mouse wheel.

The map is automatically saved in dam format on close if it was opened as part of a campaign.
You can also manually save it by right-clicking the tab and choosing **_Save_**.

## Shared Access
To open a viewer window for players, right-click the map tab and choose **_Share_**.
This window is view-only and doesn't allow scene editing. All actions from the main window are synced here.

## Ruler
A key tool for measuring distances.

Right-click <img src="static/ruler.svg" width="20"> and choose **Calibrate**.
Click twice on the map to mark a segment, then enter the distance in the dialog.

After calibration, the ruler automatically enters measurement mode.

Click twice on the map to show distance.
![measure.png](illustrations/measure.png)

To delete lines or text, right-click them with the ruler tool active.

## Fog of War
To add fog, use <img src="static/fog_hide.svg" width="20">, to remove use <img src="static/fog_reveal.svg" width="20">. Change brush size with `ctrl + SCROLL`.
You can hide or reveal the whole map by right-clicking the respective fog button and choosing **Hide all** or **Reveal all**.

## Light
![light.png](illustrations/light.png)

The _light_ tool <img src="static/torch.svg" width="20"> adds light sources to the map. Drag existing sources with this tool to move them.

Adjust light radius using spinboxes. Light scales according to ruler calibration.

Click <img src="static/palette.svg" width="20"> to change color.

Check **_update fog_** so fog is automatically cleared when placing or moving lights.

Right-click a light source with the tool active to delete it.

## Effect Shapes
![shapes.png](illustrations/shapes.png)

The _shapes_ tool lets you draw spell areas on the map.

Each shape (line, circle, triangle, square) is drawn with two clicks. The first sets the origin point, the second defines size/distance.

Shapes follow [area of effect rules](https://dnd.su/articles/mechanics/157-spellcasting/#areas-of-effect) from D&D.

After the first click, a dynamic preview of the shape appears for convenience:
- Radius for circles
- Length for lines
- Height for triangles
- Edge length for squares

To change color, click <img src="static/palette.svg" width="20"> in the drawing section.

Right-click a shape to delete it.

## Brush

![brush.png](illustrations/brush.png)

The _brush_ tool <img src="static/brush.svg" width="20"> allows freehand drawing on the map.

Brush color is synchronized with the effects tool. You can adjust opacity using a slider.

Use `ctrl + SCROLL` to change brush size (similar to fog tool).

Right-click a drawn line to delete it.

### Grid
![grid-square.png](illustrations/grid-square.png)
![grid-hex.png](illustrations/grid-hex.png)

A square or hexagonal grid can be applied to the map. The mode is selected by switching the drop-down list.

Next to the drop-down list, you can control the size of the grid cells.