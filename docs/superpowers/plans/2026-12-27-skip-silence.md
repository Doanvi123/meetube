# Skip Silence (Cắt khoảng lặng) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a Settings switch that makes MeeTube cut silent pauses while watching ordinary videos, using Media3's built-in silence skipping.

**Architecture:** Media3's default audio sink chain already contains `SilenceSkippingAudioProcessor`. A persisted phone-only flag, a pure eligibility rule, a controller call to `ExoPlayer.setSkipSilenceEnabled`, and a VoiceOver suppression flag enable it only for regular videos.

**Tech Stack:** Android/Java, androidx.media3 1.10.1 (ExoPlayer, DefaultAudioSink), JUnit4 + Robolectric, Gradle.

**Spec:** `docs/superpowers/specs/2026-12-27-skip-silence-design.md`

## Global Constraints

- Default off; preference key `skip_silence` in the existing `meetube_audio` SharedPreferences file.
- Eligible only when enabled, a current `Video` exists, it is not live, not Shorts and not a MeeTune song, its duration is unknown or > 61 000 ms, and VoiceOver is not active.
- Never change playback speed, downloads, or the speed memory; no new dependencies; no in-player skip indicator.
- English text in `values`, Vietnamese text in `values-vi`; every other language falls back to English.
- Media3 1.10.1, `minSdk 24`, Java source level as the project already configures.
- This machine has no JDK/Android SDK and the repo's submodules are not initialized, so Gradle steps below must run on a build machine (JDK 21, Android SDK 35+, `git submodule update --init`). Locally, only the pure-Java review and XML checks can run.

## Review Focus

- VoiceOver active while the video plays: skipping must stop so the translation on the second player does not lose words. (test in Task 3)
- User turns the switch on while a video is already playing: it must apply at once, not only to the next video. (test in Task 3)
- Switching between a normal video and live, Shorts, or a MeeTune song: the flag must follow each video. (tests in Tasks 1 and 3)
- The 61 000 ms Shorts boundary: 61 000 ms is a Short, 61 001 ms is eligible. (test in Task 1)
- A video with unknown duration must not be excluded as a Short. (test in Task 1)

---

### Task 1: Eligibility rule

**Files:**
- Create: `mobile/src/stmobile/java/com/newtube/mobile/player/SkipSilence.java`
- Test: `mobile/src/test/java/com/newtube/mobile/player/SkipSilenceTest.java`

**Interfaces:**
- Consumes: nothing.
- Produces: `public static boolean SkipSilence.eligible(boolean enabled, boolean live, boolean shorts, boolean music, boolean voiceOver, long durationMs)`.

- [ ] **Step 1: Write the failing test**

```java
package com.newtube.mobile.player;

import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

import org.junit.Test;

public class SkipSilenceTest {
    @Test
    public void offMeansNothingIsSkipped() {
        assertFalse(SkipSilence.eligible(false, false, false, false, false, 600_000));
    }

    @Test
    public void anOrdinaryVideoIsEligible() {
        assertTrue(SkipSilence.eligible(true, false, false, false, false, 600_000));
        assertTrue(SkipSilence.eligible(true, false, false, false, false, -1)); // unknown duration is not a Short
    }

    @Test
    public void liveShortsSongsAndVoiceOverAreNot() {
        assertFalse(SkipSilence.eligible(true, true, false, false, false, 600_000));
        assertFalse(SkipSilence.eligible(true, false, true, false, false, 600_000));
        assertFalse(SkipSilence.eligible(true, false, false, true, false, 600_000));
        assertFalse(SkipSilence.eligible(true, false, false, false, true, 600_000));
    }

    @Test
    public void shortDurationIsTreatedAsShorts() {
        assertFalse(SkipSilence.eligible(true, false, false, false, false, 61_000));
        assertTrue(SkipSilence.eligible(true, false, false, false, false, 61_001));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run (on the build machine): `./gradlew :mobile:testStmobileDebugUnitTest --tests com.newtube.mobile.player.SkipSilenceTest`
Expected: FAIL / compile error because `SkipSilence` does not exist.

- [ ] **Step 3: Implement the rule**

In `SkipSilence.java`:

```java
public static boolean eligible(boolean enabled, boolean live, boolean shorts, boolean music,
                               boolean voiceOver, long durationMs) {
    if (!enabled || live || shorts || music || voiceOver) return false;
    return durationMs <= 0 || durationMs > 61_000L; // unknown duration, or longer than a Short
}
```

Add the `MEETUBE(skip silence): ...` class comment naming the setting and the spec.

- [ ] **Step 4: Run test to verify it passes**

Run: `./gradlew :mobile:testStmobileDebugUnitTest --tests com.newtube.mobile.player.SkipSilenceTest`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add mobile/src/stmobile/java/com/newtube/mobile/player/SkipSilence.java mobile/src/test/java/com/newtube/mobile/player/SkipSilenceTest.java
git commit -m "Add skip-silence eligibility rule"
```

### Task 2: Persist the switch

**Files:**
- Modify: `mobile/src/stmobile/java/com/newtube/mobile/player/AudioPreferences.java`
- Test: `mobile/src/test/java/com/newtube/mobile/player/AudioPreferencesSkipSilenceTest.java`

**Interfaces:**
- Consumes: nothing.
- Produces: `AudioPreferences.isSkipSilenceEnabled(Context) -> boolean` and `AudioPreferences.setSkipSilenceEnabled(Context, boolean) -> void`; the setter is pure storage in this task (Task 3 adds the live refresh).

- [ ] **Step 1: Write the failing test**

```java
package com.newtube.mobile.player;

import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

import android.app.Application;
import android.content.Context;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.RuntimeEnvironment;
import org.robolectric.annotation.Config;
import org.robolectric.annotation.ConscryptMode;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 28, manifest = Config.NONE, application = Application.class)
@ConscryptMode(ConscryptMode.Mode.OFF)
public class AudioPreferencesSkipSilenceTest {
    private Context context;

    @Before
    public void setUp() {
        context = RuntimeEnvironment.getApplication();
        context.getSharedPreferences("meetube_audio", Context.MODE_PRIVATE).edit().clear().commit();
    }

    @Test
    public void offByDefaultAndStoredLikeStableVolume() {
        assertFalse(AudioPreferences.isSkipSilenceEnabled(context));
        AudioPreferences.setSkipSilenceEnabled(context, true);
        assertTrue(AudioPreferences.isSkipSilenceEnabled(context));
        assertTrue(context.getSharedPreferences("meetube_audio", Context.MODE_PRIVATE)
                .getBoolean("skip_silence", false));
        AudioPreferences.setSkipSilenceEnabled(context, false);
        assertFalse(AudioPreferences.isSkipSilenceEnabled(context));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `./gradlew :mobile:testStmobileDebugUnitTest --tests com.newtube.mobile.player.AudioPreferencesSkipSilenceTest`
Expected: FAIL / compile error because the two methods do not exist.

- [ ] **Step 3: Implement the preference**

Add to `AudioPreferences`, beside the stable-volume pair:

```java
public static boolean isSkipSilenceEnabled(Context context) {
    return prefs(context).getBoolean("skip_silence", false);
}

public static void setSkipSilenceEnabled(Context context, boolean enabled) {
    prefs(context).edit().putBoolean("skip_silence", enabled).apply();
}
```

Javadoc: "MEETUBE(skip silence): off by default, video-only; the player reads it when a source opens."

- [ ] **Step 4: Run test to verify it passes**

Run: `./gradlew :mobile:testStmobileDebugUnitTest --tests com.newtube.mobile.player.AudioPreferencesSkipSilenceTest`
Expected: PASS (1 test).

- [ ] **Step 5: Commit**

```bash
git add mobile/src/stmobile/java/com/newtube/mobile/player/AudioPreferences.java mobile/src/test/java/com/newtube/mobile/player/AudioPreferencesSkipSilenceTest.java
git commit -m "Store the skip-silence preference"
```

### Task 3: Drive the player and suppress it during VoiceOver

**Files:**
- Modify: `mobile/src/stmobile/java/com/newtube/mobile/player/Media3PlayerController.java`
- Modify: `mobile/src/stmobile/java/com/newtube/mobile/player/AudioPreferences.java`
- Modify: `mobile/src/stmobile/java/com/newtube/mobile/ui/playback/VoiceOver.java`
- Test: `mobile/src/test/java/com/newtube/mobile/player/Media3SkipSilenceTest.java`

**Interfaces:**
- Consumes: `SkipSilence.eligible(...)` from Task 1 and `AudioPreferences.isSkipSilenceEnabled` / `setSkipSilenceEnabled` from Task 2.
- Produces: `public void Media3PlayerController.setVoiceOverActive(boolean)`, package-private `static void Media3PlayerController.refreshSkipSilence()`, private `applySkipSilence()`; `AudioPreferences.setSkipSilenceEnabled` now refreshes the current player.

- [ ] **Step 1: Write the failing test**

```java
package com.newtube.mobile.player;

import static org.junit.Assert.assertEquals;

import android.app.Application;
import android.content.Context;

import androidx.media3.common.Player;
import androidx.media3.exoplayer.ExoPlayer;

import com.liskovsoft.smartyoutubetv2.common.app.models.data.Video;
import com.liskovsoft.smartyoutubetv2.common.app.models.playback.listener.PlayerEventListener;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.RuntimeEnvironment;
import org.robolectric.annotation.Config;
import org.robolectric.annotation.ConscryptMode;

import java.lang.reflect.Proxy;
import java.util.ArrayList;
import java.util.List;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 28, manifest = Config.NONE, application = Application.class)
@ConscryptMode(ConscryptMode.Mode.OFF)
public class Media3SkipSilenceTest {
    private final List<Boolean> skipCalls = new ArrayList<>();
    private Context context;
    private Media3PlayerController controller;

    @Before
    public void setUp() {
        context = RuntimeEnvironment.getApplication();
        context.getSharedPreferences("meetube_audio", Context.MODE_PRIVATE).edit().clear().commit();
        PlayerEventListener listener = (PlayerEventListener) Proxy.newProxyInstance(
                PlayerEventListener.class.getClassLoader(), new Class<?>[] {PlayerEventListener.class},
                (proxy, method, args) -> null);
        controller = new Media3PlayerController(context, listener);
        ExoPlayer player = (ExoPlayer) Proxy.newProxyInstance(ExoPlayer.class.getClassLoader(),
                new Class<?>[] {ExoPlayer.class}, (proxy, method, args) -> {
                    switch (method.getName()) {
                        case "setSkipSilenceEnabled": skipCalls.add((Boolean) args[0]); return null;
                        case "getAudioSessionId": return 0;
                        case "getPlaybackState": return Player.STATE_IDLE;
                        case "getPlayWhenReady": return false;
                        case "addListener": case "addAnalyticsListener":
                        case "removeListener": case "removeAnalyticsListener":
                        case "clearMediaItems": case "clearVideoSurface":
                        case "stop": case "release": return null;
                        case "isPlaying": return false;
                        default: throw new AssertionError("Unexpected player call: " + method.getName());
                    }
                });
        controller.setPlayer(player);
    }

    @After
    public void tearDown() {
        controller.release();
    }

    private static Video video(boolean live, boolean shorts) {
        Video v = new Video();
        v.videoId = "abc";
        v.isLive = live;
        v.isShorts = shorts;
        return v;
    }

    @Test
    public void togglingWhileAVideoPlaysAppliesAtOnce() {
        controller.setVideo(video(false, false));
        assertEquals(java.util.Arrays.asList(false, false), skipCalls); // setPlayer + setVideo, default off
        AudioPreferences.setSkipSilenceEnabled(context, true);
        assertEquals(Boolean.TRUE, skipCalls.get(skipCalls.size() - 1));
    }

    @Test
    public void liveShortsAndVoiceOverTurnItOff() {
        AudioPreferences.setSkipSilenceEnabled(context, true);
        controller.setVideo(video(false, false));
        assertEquals(Boolean.TRUE, skipCalls.get(skipCalls.size() - 1));
        controller.setVideo(video(true, false));
        assertEquals(Boolean.FALSE, skipCalls.get(skipCalls.size() - 1));
        controller.setVideo(video(false, true));
        assertEquals(Boolean.FALSE, skipCalls.get(skipCalls.size() - 1));
        controller.setVideo(video(false, false));
        assertEquals(Boolean.TRUE, skipCalls.get(skipCalls.size() - 1));
        controller.setVoiceOverActive(true);
        assertEquals(Boolean.FALSE, skipCalls.get(skipCalls.size() - 1));
        controller.setVoiceOverActive(false);
        assertEquals(Boolean.TRUE, skipCalls.get(skipCalls.size() - 1));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `./gradlew :mobile:testStmobileDebugUnitTest --tests com.newtube.mobile.player.Media3SkipSilenceTest`
Expected: FAIL / compile error because `setVoiceOverActive` and the controller behaviour do not exist.

- [ ] **Step 3: Implement the controller and wire VoiceOver**

In `Media3PlayerController`:

```java
private boolean mVoiceOverActive;

static void refreshSkipSilence() {
    Media3PlayerController current = sCurrent;
    if (current != null) current.applySkipSilence();
}

private void applySkipSilence() {
    if (mPlayer == null) return;
    Video video = getVideo();
    boolean on = video != null && SkipSilence.eligible(
            AudioPreferences.isSkipSilenceEnabled(mContext),
            video.isLive, video.isShorts, MeeTune.isMusic(video),
            mVoiceOverActive, video.getDurationMs());
    mPlayer.setSkipSilenceEnabled(on);
}

public void setVoiceOverActive(boolean active) {
    if (mVoiceOverActive == active) return;
    mVoiceOverActive = active;
    applySkipSilence();
}
```

Call `applySkipSilence()` at the end of each of these, after the player/video is assigned:
- `setPlayer(ExoPlayer player)` (after `sCurrent = this`).
- `setVideo(Video video)` (after `mVideo = new WeakReference<>(video)`).
- `openMediaSource(...)` near `updateLoudnessGain(null);`, before `setMediaSource` / `prepare`.

In `AudioPreferences.setSkipSilenceEnabled`, after the `apply()` call add `Media3PlayerController.refreshSkipSilence();`.

In `VoiceOver`:
- At the end of `setState(...)`, before `mHost.onVoiceOverChanged()`:
  `Media3PlayerController controller = mHost.controller(); if (controller != null) controller.setVoiceOverActive(isOn());`
- In `stopRun()`, after the ducked player is restored:
  `Media3PlayerController controller = mHost.controller(); if (controller != null) controller.setVoiceOverActive(false);`

- [ ] **Step 4: Run tests to verify they pass**

Run: `./gradlew :mobile:testStmobileDebugUnitTest --tests com.newtube.mobile.player.SkipSilenceTest --tests com.newtube.mobile.player.AudioPreferencesSkipSilenceTest --tests com.newtube.mobile.player.Media3SkipSilenceTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add mobile/src/stmobile/java/com/newtube/mobile/player/Media3PlayerController.java mobile/src/stmobile/java/com/newtube/mobile/player/AudioPreferences.java mobile/src/stmobile/java/com/newtube/mobile/ui/playback/VoiceOver.java mobile/src/test/java/com/newtube/mobile/player/Media3SkipSilenceTest.java
git commit -m "Apply skip silence to videos and pause it for voice-over"
```

### Task 4: Settings row, search and strings

**Files:**
- Modify: `mobile/src/stmobile/java/com/newtube/mobile/ui/settings/PlayerPages.java`
- Modify: `mobile/src/stmobile/java/com/newtube/mobile/ui/settings/SettingsSearch.java`
- Modify: `mobile/src/stmobile/res/values/strings_settings.xml`
- Modify: `mobile/src/stmobile/res/values/strings_settings_search.xml`
- Modify: `mobile/src/stmobile/res/values-vi/strings_settings.xml`
- Modify: `mobile/src/stmobile/res/values-vi/strings_settings_search.xml`

**Interfaces:**
- Consumes: `AudioPreferences.isSkipSilenceEnabled` / `setSkipSilenceEnabled` from Task 2; the setting takes effect immediately via Task 3.
- Produces: the user-facing row and searchable strings.

- [ ] **Step 1: Add the row**

In `PlayerPages.audio()`, after the Stable volume row, add:

```java
rows.add(SettingsRow.toggle(context.getString(R.string.mobile_settings_skip_silence),
        context.getString(R.string.mobile_settings_skip_silence_summary),
        () -> AudioPreferences.isSkipSilenceEnabled(context),
        enabled -> AudioPreferences.setSkipSilenceEnabled(context, enabled)));
```

- [ ] **Step 2: Make it searchable**

After the stable-volume entry in `SettingsSearch`'s table, add:

```java
{R.string.mobile_settings_skip_silence, R.string.mobile_settings_search_kw_skip_silence},
```

- [ ] **Step 3: Add the English strings**

In `values/strings_settings.xml`, after the stable-volume strings:

```xml
<string name="mobile_settings_skip_silence">Skip silence</string>
<string name="mobile_settings_skip_silence_summary">Cuts silent pauses while watching videos</string>
```

In `values/strings_settings_search.xml`, after the stable-volume keyword:

```xml
<string name="mobile_settings_search_kw_skip_silence">skip silence silent pause quiet cut</string>
```

- [ ] **Step 4: Add the Vietnamese strings**

In `values-vi/strings_settings.xml`:

```xml
<string name="mobile_settings_skip_silence">Cắt khoảng lặng</string>
<string name="mobile_settings_skip_silence_summary">Tự bỏ qua các đoạn im lặng khi xem video</string>
```

In `values-vi/strings_settings_search.xml`:

```xml
<string name="mobile_settings_search_kw_skip_silence">cắt khoảng lặng bỏ qua im lặng yên lặng tĩnh lặng</string>
```

- [ ] **Step 5: Verify the resources locally**

Run:

```bash
python3 - <<'PY'
import xml.etree.ElementTree as ET
for f in ["mobile/src/stmobile/res/values/strings_settings.xml",
          "mobile/src/stmobile/res/values/strings_settings_search.xml",
          "mobile/src/stmobile/res/values-vi/strings_settings.xml",
          "mobile/src/stmobile/res/values-vi/strings_settings_search.xml"]:
    ET.parse(f)
print("XML OK")
PY
grep -n "skip_silence\|mobile_settings_skip_silence" mobile/src/stmobile/java/com/newtube/mobile/ui/settings/PlayerPages.java mobile/src/stmobile/java/com/newtube/mobile/ui/settings/SettingsSearch.java
```

Expected: `XML OK` and both Java references `mobile_settings_skip_silence`.

- [ ] **Step 6: Build on the build machine (not this machine)**

Run: `./gradlew :mobile:assembleStmobileDebug` (JDK 21, Android SDK 35+, initialized submodules).
Expected: BUILD SUCCESSFUL and an APK under `mobile/build/outputs/apk/stmobile/debug/`.

- [ ] **Step 7: Commit**

```bash
git add mobile/src/stmobile/java/com/newtube/mobile/ui/settings/PlayerPages.java mobile/src/stmobile/java/com/newtube/mobile/ui/settings/SettingsSearch.java mobile/src/stmobile/res/values/strings_settings.xml mobile/src/stmobile/res/values/strings_settings_search.xml mobile/src/stmobile/res/values-vi/strings_settings.xml mobile/src/stmobile/res/values-vi/strings_settings_search.xml
git commit -m "Add the skip-silence switch to Settings"
```

## On-device check (when a build machine is available)

- Turn **Cắt khoảng lặng** on in Settings → Audio, play a talking video with pauses: the player jumps past pauses and resumes on speech; the seek bar stays in sync.
- Play a MeeTune song, a live stream and a Short: no silence is cut.
- Turn VoiceOver on during a video: silence is not skipped while it runs; turning it off restores the behaviour.
- Turn the switch off: pauses play normally; restart the app: the setting is still on/off as left.
