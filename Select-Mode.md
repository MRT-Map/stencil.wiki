# Select Mode

The Select Mode allows selecting of components.

## Selecting

To select a component, `L-Click` it. Shift+L-click to select multiple components. If you have multiple components, `Shift+L-Click`ing selected components also deselects them one by one.

Select a point by clicking within its hitbox. Select a line by clicking near its outline.

For areas, zooming in will reveal a transparent body which is not selectable. This is so that other components within the footprint of this area are selectable. If so, the selectable area is instead the opaque area around the edges.

After selecting, the [Component Editor](Component-Editor.md) will show information about the selected components.

### Marquee Select

`L-Click`ing and dragging will show a dashed box. When the mouse is released, any components fully within this box will be selected. You can also `Shift+L-Click` and drag to add to the existing selection.

## Moving

To move a component, hold `Ctrl` and drag the component.

## Clipboard

`Ctrl+C` to copy and `Ctrl+X` to cut the selected components, and `Ctrl+V` to paste them. Note that components will be pasted into the namespace where the last component was created in.

## Deleting

`Delete` to delete the selected components.

## Context Menu

`R-Click` a component to view its context menu where you can copy, cut, paste and delete the component using your mouse.
