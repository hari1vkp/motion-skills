# Remotion implementation

Use the project's package manager, installed versions and existing scripts. In a new project, start with a minimal composition. Register its ID, dimensions, fps and duration in frames. Keep renders outside the skill directory.

## Timing

Drive visuals from the timeline, including 3D camera and shader uniforms. Avoid wall-clock time, CSS keyframes, unseeded randomness and React Three Fiber's useFrame loop. A frame must look identical when rendered out of order.

Inside a Sequence, useCurrentFrame() starts at zero. For a short title entrance, place this component inside the sequence and hold after it settles.

```tsx
import {Easing, interpolate, useCurrentFrame, useVideoConfig} from 'remotion';

export function Title({text}: {text: string}) {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const end = Math.max(1, Math.round(0.4 * fps));
  const progress = interpolate(frame, [0, end], [0, 1], {
    easing: Easing.out(Easing.cubic),
    extrapolateLeft: 'clamp',
    extrapolateRight: 'clamp',
  });
  return (
    <h1 style={{
      opacity: progress,
      transform: `translateY(${(1 - progress) * 0.35}em)`,
    }}>{text}</h1>
  );
}
```

Set each shot's boundaries from absolute timestamps rounded to frames. Subtract overlaps when budgeting transitions. The last valid frame is durationInFrames minus one.

## Assets and output

Use staticFile() for assets in public/ and Remotion's Img for stills. Ensure fonts load before measuring or capturing text. For media, use components compatible with the installed version. Check the [Remotion docs](https://www.remotion.dev/docs/) for unfamiliar APIs only as needed.

Example commands from an existing npm project with the local Remotion CLI. Replace Main with the actual ID and choose unused output paths.

```sh
npx remotion compositions
npx remotion still Main out/check.png --frame=0
npx remotion render Main out/video.mp4
```

Inspect the encoded file for duration, dimensions, frame rate and expected audio. Check the settled title and densest shot as well as the opening.
