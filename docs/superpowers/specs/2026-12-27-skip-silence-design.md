# Skip silence (cắt khoảng lặng) — design

## Intent

While watching an ordinary YouTube video (lecture, talk, podcast), MeeTube
automatically cuts out silent pauses and jumps past them, then continues
normally when sound returns. The user picked this over a visible 2x–4x speed
boost: the silence should be skipped, not played faster.

## Approaches

- **A — temporary speed boost** (custom PCM detector raising playback speed
  while silent): rejected by the user; changes what is on screen, needs speed
  bookkeeping and speed changes flush the audio sink.
- **B — Media3 skip-silence (chosen)**: ExoPlayer already has
  `SilenceSkippingAudioProcessor` inside its default `AudioProcessorChain`,
  which our `DefaultAudioSink` uses; `ExoPlayer.setSkipSilenceEnabled(true)`
  turns it on. Media3 handles the position discontinuity, so video and seek
  bar stay in sync. Smallest change, no new audio code.
- **C — custom silence-skipping AudioProcessor** with tuned thresholds: not
  v1. Media3's defaults (silence > 100 ms, keep 20 % of it up to 2 s, attenuate
  to 10 %, threshold ≈ −30 dBFS) are a sensible "cut the dead air" starting
  point; tuning can be a follow-up if real videos need it.

## Behaviour

- New switch in **Settings → Audio**, right after Stable volume:
  - en: **Skip silence** — "Cuts silent pauses while watching videos"
  - vi: **Cắt khoảng lặng** — "Tự bỏ qua các đoạn im lặng khi xem video"
  - Off by default. Persisted in `meetube_audio` (`skip_silence`, via
    `AudioPreferences`), like Stable volume.
  - Added to Settings search keywords (en + vi).
- The switch applies immediately, including to the video currently playing
  (and to every later source opened), via `ExoPlayer.setSkipSilenceEnabled`.
- One-time toggle only; no custom thresholds or per-video setting in v1.

## Not applied when

- MeeTune songs (`MeeTune.isMusic(video)`) — music pauses are intentional.
- Live streams (`video.isLive`).
- Shorts: `video.isShorts` or duration ≤ 61 s (the heuristic the app's own
  Shorts logic uses, `AutoFrameRateController`).
- Voice-over is active (`VoiceOver` plays a translation on a second player in
  step with the video; skipping silence on the video would cut translated
  speech). While voice-over is on, skip-silence is suppressed and turned back on
  when it stops.

## Parts

- `AudioPreferences`: `isSkipSilenceEnabled` / `setSkipSilenceEnabled`;
  the setter refreshes the current player.
- `SkipSilence` (small helper): pure `eligible(enabled, live, shorts, music,
  voiceOver, durationMs)` rule so it is unit-testable without Android.
- `Media3PlayerController`: `applySkipSilence()` — sets the flag on `mPlayer`
  from the eligibility rule; called in `setPlayer`, when a source opens
  (before prepare), on setting change, and when voice-over starts/stops.
  `setVoiceOverActive(boolean)` holds the suppression flag.
- `VoiceOver`: report active state (on while asking/translating/playing, off on
  stop/fail/release) to the controller.
- `PlayerPages.audio()`, `SettingsSearch`, and string files
  (`values/strings_settings.xml`, `values/strings_settings_search.xml` and
  their `values-vi` copies; other languages fall back to English).

## Tests / verification

- Unit tests for `SkipSilence.eligible` (enabled off, live, shorts, short
  duration, song, voice-over, normal video).
- This machine has no JDK/Android SDK, so no local build or device run.
  Device check list for whoever builds (`./gradlew :mobile:assembleStmobileDebug`):
  toggle on → play a talking video with pauses → video jumps over them and
  resumes on speech; a MeeTune song, live stream and Short live unaffected;
  voice-over active unaffected; toggle off → back to normal; setting survives
  app restart.

## Non-goals

- No in-player "skipping" badge or log (Media3 exposes no public skip event to
  the app).
- No speed boost, no downloads processing, no custom sensitivity UI.
