# SpotifeurMMD

Minimalist **music-only** player for the Mudita Kompakt e-ink display.  
Forked from [Spotifeur](https://github.com/jean-voila/Spotifeur) and themed with [Mudita Mindful Design (MMD)](https://github.com/mudita/MMD).

## Goal

A low-distraction music player that keeps the full Spotifeur music experience (Spotify, YouTube Music, local files) while using a pure monochrome, high-contrast MMD theme scaled for the Kompakt’s 800×480 e-ink screen.

This is the **music** counterpart to the podcasts/audiobooks-focused [PodsNBooks](https://github.com/haleme-chs/PodsNBooks).

## Key decisions

- Music only (same as upstream Spotifeur — no podcasts, videos, or Canvas).
- Material 3 theme replaced with `ThemeMMD` (monochrome black & white, ripples disabled, e-ink typography).
- Optimized for the Mudita Kompakt 800×480 e-ink panel.
- Original Spotifeur music engine, protocols, and features preserved.

## Design principles (MMD + E-Ink)

- Pure black & white, high contrast.
- Large touch targets and clear typography.
- Minimal redraws / ghosting-friendly.
- Flat design: no shadows, gradients, or ripple effects.
- Scaled for the Kompakt’s 800×480 display.

## Technical approach

- Based on Spotifeur (Kotlin, Jetpack Compose, Spotify internal protocols via Login5/ClientToken, embedded Orbit audio engine).
- `ThemeMMD` + `eInkColorScheme` + `eInkTypography`.
- Dependency: `com.mudita:MMD:1.0.2`.

## Status

Initial theme swap applied. Further UI density/scaling adjustments and component swaps (`ButtonMMD`, etc.) can follow.

## Build

Same as upstream Spotifeur. You still need the official Spotify APK (version 9.2.4.2135) supplied at build time for the native audio engine.

```sh
./gradlew :app:assembleDebug -PspotifyArtifact=/path/to/com.spotify.music_9.2.4.2135.apkm
```

## License

GPL-3.0 (inherited from Spotifeur). MMD is Apache-2.0.

## References

- Upstream: [Spotifeur](https://github.com/jean-voila/Spotifeur)
- Design system: [Mudita MMD](https://github.com/mudita/MMD)
- Target device: Mudita Kompakt e-ink (800×480)
- Related: [PodsNBooks](https://github.com/haleme-chs/PodsNBooks) (podcasts + audiobooks)
