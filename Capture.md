Export weather animations as GIF or MP4.

---

## Getting Started

Click the camera button in the top-right toolbar to enter capture mode.

![capture-btn-camera](images/capture-btn-camera.png)

A resizable capture rectangle appears over the globe. Everything inside the green border will be exported.

## Capture Modes

Toggle between **Still** and **Animated** using the icon button in the overlay header.

![capture-overlay-header](images/capture-overlay-header.png)

### Still Capture

Exports a GIF or MP4 of the configured duration and FPS, but with **frozen time and camera**. Wind lines, rain, and other visual animations are captured, but the weather timestep stays fixed and the globe doesn't move.

### Animated Capture

Exports a GIF or MP4 where both **time and camera can change**. The animation sweeps through weather timesteps while the camera moves between keyframes along a flight path.

![capture-overlay-animated](images/capture-overlay-animated.png)

**Capture bar** appears at the bottom with a timeline:
- **Top row**: Weather times (UTC) at each keyframe
- **Middle row**: Track with draggable keyframe markers
- **Bottom row**: Animation elapsed time (MM:SS)

**Keyframe controls:**
- **Click** the track to add a keyframe
- **Click** a keyframe to select it (camera snaps to that position)
- **Drag** a keyframe left/right to change its time
- **Drag** a keyframe up/down past threshold to delete it
- First and last keyframes are pinned and cannot be deleted

## Flight Plan

Click the airplane icon ✈ to open the Flight Plan text editor — an alternative way to define keyframes precisely.

Format:
```
#wrap=false
# Start: 2026-02-25 00:00, End: 2026-03-07 00:00
# time; lat; lon; alt; location
2026-02-27 12:00;   48.2;     11.8; 3500
2026-02-27 18:00;   45.0;     15.0; 4200
```

- **`#wrap=true`**: Camera returns to first keyframe position at the end (loop)
- **Start/End**: Shows the available data window (info only)
- **time**: UTC timestamp
- **lat/lon**: Globe coordinates in degrees
- **alt**: Camera altitude in km above surface
- **location**: Optional label (ignored by camera, used for metadata)

The flight plan and capture bar stay in sync — edits in either are reflected in the other based on focus.

## Recording

1. Position the capture rectangle over the area of interest
2. Choose format (GIF or MP4) and settings via the gear icon ⚙
3. Click **Preview** to dry-run the animation path (animated mode)
4. Click **Record** to start capturing

Progress is shown in the overlay. When done, you can **Download** or **Share** the result.

## Settings

| Setting | Options | Description |
|---------|---------|-------------|
| Format | GIF, MP4 | Export format |
| Aspect Ratio | Free, 16:9, 4:5, 1:1, 9:16 | Constrain capture rectangle |
| FPS | 10, 15, 25 | Frames per second |
| Duration | 3s, 5s, 10s | Animation length |
| Native DPR | on/off | Export at device pixel ratio (2x on Retina) |
| Palette | Fast, Precise, Grayscale | GIF color quantization mode |
| Label | on/off | Show location label on export |

## Tips

- **Resize** the capture rectangle by dragging its edges or corners
- **Move** it by dragging the header bar
- **Location label** is auto-detected from the globe center of the rectangle
- Press **Escape** to exit capture mode at any time
- The capture rectangle position and size are remembered between sessions
