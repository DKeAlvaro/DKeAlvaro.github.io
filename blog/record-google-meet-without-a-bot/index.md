# How to build a desktop meeting recorder that captures Google Meet without a bot

To build a desktop meeting recorder without a bot, you need three streams: system audio, the user's mic, and the browser window with the Meet call. If you also want diarization, you need to map who said each sentence. Say your app turns customer calls into Linear issues. If your PM asks "Would dark mode help?" and the transcript credits the customer, you just invented a feature request.

I built this twice on Windows 11: first from scratch with Electron and native Windows APIs, and then with Recall.ai's [Desktop Recording SDK](https://docs.recall.ai/docs/desktop-sdk) inside [a sample Electron app](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample). If you just want the comparison table, [jump to the end](#build-it-or-use-the-sdk).

## Why choose desktop recording over a bot?

First is form factor. If you already ship a desktop app on the user's machine, recording is just another button in an app they already keep open.

Second is UX. You don't add an extra bot tile to the call, which can make people uncomfortable on sales or customer calls even when everyone knows the meeting is recorded. (With Recall.ai's Raw Media mode, Meet still lists your user twice as a companion, covered in Option 2.)

Third is waiting rooms. When an external org hosts the call, the host decides whether to admit a bot. A desktop recorder works as long as your user is in the call.

A [meeting bot](https://www.recall.ai/product/meeting-bot-api) still makes more sense if nobody has your app installed, or if you need calls recorded when your user doesn't attend.

Also plan for participant consent. Without a bot in the participant list, nobody can see they are being recorded, so your app has to notify everyone (calendar note, verbal heads-up, or chat message). Some jurisdictions require everyone's consent, not just notice. Recall.ai's SDK has a flag that posts a notice in Meet's chat for you.

## Option 1: Building it without an SDK

Recall.ai already has [a guide on building a botless recorder on macOS](https://www.recall.ai/blog/how-i-built-a-botless-meeting-recorder-from-scratch). I built this on Windows 11 with Electron 45.8 and Chromium 156. I started with synthetic voices and test tones in Chrome 159 so I knew what each file should contain, then tested the browser side in a real two-person Meet call in Brave 159. I only had my laptop, so I didn't test a headset, Windows 10, or macOS.

### Start with Electron's system audio loopback

First we need two audio streams: our mic and everyone else coming out of the speakers. On Windows we capture speaker output with **loopback**, a mode that opens an output device for reading so the OS copies what other apps play.

This works in Electron because Chromium supports Windows loopback via `getDisplayMedia()`, built for sharing a screen with audio. Since Electron has no built-in picker pop-up, `main.mjs` registers `setDisplayMediaRequestHandler` and answers `{ video: screen, audio: 'loopback' }`. In `renderer.js` we stop the video track, open the mic with `getUserMedia()`, and let `MediaRecorder` flush `them.webm` and `me.webm` every 5 seconds. `preload.cjs` just bridges chunks to disk.

```js
// main.mjs
import { appendFile } from 'node:fs/promises';
import path from 'node:path';
import { app, BrowserWindow, desktopCapturer, ipcMain, session } from 'electron';

app.whenReady().then(() => {
  // Answers getDisplayMedia() without showing a picker.
  session.defaultSession.setDisplayMediaRequestHandler(async (_request, callback) => {
    const [screen] = await desktopCapturer.getSources({ types: ['screen'] });
    callback({ video: screen, audio: 'loopback' });
  });
  ipcMain.handle('save-chunk', (_event, track, bytes) => {
    if (!['me', 'them'].includes(track)) throw new Error('Unknown track');
    return appendFile(path.join(app.getPath('userData'), `${track}.webm`), Buffer.from(bytes));
  });
  const preload = path.join(import.meta.dirname, 'preload.cjs');
  new BrowserWindow({ webPreferences: { preload } }).loadFile('index.html');
});
```

```js
// preload.cjs
const { contextBridge, ipcRenderer } = require('electron');
contextBridge.exposeInMainWorld('saveChunk', (track, bytes) => ipcRenderer.invoke('save-chunk', track, bytes));
```

```js
// renderer.js
const RAW = { echoCancellation: false, noiseSuppression: false, autoGainControl: false };

async function startRecording() {
  // getDisplayMedia() insists on video. Stopping that track leaves the audio running.
  const system = await navigator.mediaDevices.getDisplayMedia({
    video: true,
    audio: { ...RAW, restrictOwnAudio: true },
  });
  system.getVideoTracks()[0].stop();
  const mic = await navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: 'all' } });

  return [record('them', system), record('me', mic)];
}

function record(track, stream) {
  const recorder = new MediaRecorder(new MediaStream(stream.getAudioTracks()), {
    mimeType: 'audio/webm;codecs=opus',
  });
  recorder.ondataavailable = async ({ data }) => saveChunk(track, await data.arrayBuffer());
  recorder.start(5000); // hand over a chunk every 5 seconds
  return recorder;
}

document.querySelector('button').onclick = startRecording;
```

With a one-line HTML button, that's 44 lines total.

The first snag: passing `audio: true` to `getDisplayMedia()` makes Chromium treat system audio like a call mic. It downmixes to mono and enables `echoCancellation`, `noiseSuppression`, and `autoGainControl`, which dropped my test tones by 24 dB. Turning those three filters off with `RAW` fixes it.

On the mic side, `echoCancellation: 'all'` ([added in Chrome 141](https://developer.chrome.com/release-notes/141)) strips speaker playback from the mic track. Because I ran my live Meet test with speakers muted, I verified Electron accepts `'all'` and records both tracks, not real acoustic echo cancellation. I also passed `restrictOwnAudio: true` on the system track, which on Windows 11 changes which output devices get recorded.

### Windows default devices, process loopback, and output switches

Under the hood, Windows audio runs on WASAPI. Windows routes sounds using [three device roles](https://learn.microsoft.com/en-us/windows/win32/coreaudio/device-roles): `eConsole` (system sounds/games), `eMultimedia` (music/YouTube), and `eCommunications` (voice/video calls). Windows Settings groups the first two together, leaving two visible defaults (on my laptop: built-in speakers and my HDMI monitor).

Because WASAPI loopback [only captures one device at a time](https://learn.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording), if Meet plays through the other default device or a headset, you record silence.

Setting `restrictOwnAudio: true` in Electron works around this on Windows 11: Chromium switches to exclude-mode capture across every output device except your own app, so the tone on my HDMI communications device showed up cleanly. The catch is that **everything else on the PC gets recorded too** (Spotify, notifications, other tabs), and Windows 10 falls back to single-device loopback.

To keep Spotify out, you need native [WASAPI process loopback](https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/applicationloopbackaudio-sample/) (Recall.ai's [WASAPI guide](https://www.recall.ai/blog/windows-wasapi) goes deeper) aimed at Chrome's process tree across all output devices. Even then, you can't isolate one Chrome tab from outside the browser: targeting just the Meet tab's PID gave me ~100 silent packets per second with zero errors, because Chrome routes every tab through one shared audio process. Targeting Chrome's main tree leaves Spotify out, but a YouTube tab in the same browser still mixes into the call.

![Table of four test tones and three capture methods. Device loopback of the default output records a Chrome tab on the default speakers, another app, and another Chrome tab, but misses a tab that plays on the communications device. Process loopback on Chrome's process tree records the tabs on both devices and leaves out the other app, but includes the other tab. Process loopback on one tab's own process records only silence.](assets/audio-paths.png)

You hit a similar silent failure if the user switches default output mid-call (like putting on a headset). I scripted a switch from laptop speakers to my HDMI monitor while Chrome played a tone:

| Recorder | After the default output changes |
| --- | --- |
| WASAPI loopback on the original device | Chrome moves to the new device. No packets, no error |
| Electron `audio: 'loopback'` | Digital silence. The track still says `live`, with no `ended` or `mute` event |
| Electron with `restrictOwnAudio` | Keeps recording |
| WASAPI process loopback on Chrome | Keeps recording, with a small dip during the switch |

WASAPI only throws [`AUDCLNT_E_DEVICE_INVALIDATED`](https://learn.microsoft.com/en-us/windows/win32/coreaudio/recovering-from-an-invalid-device-error) when a device is physically unplugged. If the old speakers stay connected and Chrome moves to the new default, nothing errors out. In native code, listen for `IMMNotificationClient::OnDefaultDeviceChanged` and reopen the stream. In Electron, listen for `devicechange` and restart capture. Either way, show a live volume meter on both tracks so a dead track is obvious.

### Permissions, Meet's mute button, and finding the window with UI Automation

Windows doesn't prompt for system audio, but users can block desktop mic access in Settings with no pop-up. Check before recording with `systemPreferences.getMediaAccessStatus('microphone') !== 'granted'` and open Settings via `shell.openExternal('ms-settings:privacy-microphone')`:

```js
// main.mjs (import shell and systemPreferences from 'electron')
if (systemPreferences.getMediaAccessStatus('microphone') !== 'granted') {
  shell.openExternal('ms-settings:privacy-microphone');
}
```

My laptop returned `granted`, so I never hit the other branch. On macOS, initial setup has much more friction (mic, screen recording, and accessibility prompts).

Then comes the privacy trap: **muting yourself in Meet doesn't mute your mic on Windows**. Clicking Meet's red mute button only tells the Chrome tab to stop sending WebRTC audio. Windows has no idea, so your Electron app keeps recording the open mic. In a live call where Meet popped up "Are you talking? Your mic is off.", `me.webm` still recorded my voice clearly at -21.6 dBFS (peaks at -8.1 dBFS - on the dBFS scale, 0 is the ceiling and below -90 is effectively silence).

To respect Meet's mute state, you have to read the button from Meet's UI. First you need to find the call window, and window titles won't cut it because a Chrome window title only shows the active tab. The second the user checks Gmail, "Meet" disappears from the title.

The Windows solution is **UI Automation**, the accessibility API screen readers like Narrator use to inspect tabs, text fields, and buttons. Node and Electron have no built-in UIA support, so in production this lives in a native addon or helper process. I tested it in Python with `comtypes` and `pywin32` calling `UIAutomationCore.dll`:

```python
import comtypes.client, win32gui
comtypes.client.GetModule("UIAutomationCore.dll")
from comtypes.gen import UIAutomationClient as UIA

CONTROL_TYPE, TAB_ITEM, EDIT = 30003, 50019, 50004
SELECTED, VALUE = 30079, 30045
uia = comtypes.client.CreateObject(UIA.CUIAutomation, interface=UIA.IUIAutomation)

def descendants(root, control_type):
    condition = uia.CreatePropertyCondition(CONTROL_TYPE, control_type)
    found = root.FindAll(UIA.TreeScope_Descendants, condition)
    return [found.GetElement(i) for i in range(found.Length)]

def chrome_windows():
    handles = []
    win32gui.EnumWindows(lambda h, _: handles.append(h), None)
    return [h for h in handles if win32gui.IsWindowVisible(h)
            and win32gui.GetClassName(h) == "Chrome_WidgetWin_1"]

for hwnd in chrome_windows():
    root = uia.ElementFromHandle(hwnd)
    tabs = [(t.CurrentName, bool(t.GetCurrentPropertyValue(SELECTED)))
            for t in descendants(root, TAB_ITEM)]
    edits = [e.GetCurrentPropertyValue(VALUE) for e in descendants(root, EDIT)]
    print(win32gui.GetWindowText(hwnd), tabs, edits)
```

Because Chrome, Edge, Brave, and every Electron app share class `Chrome_WidgetWin_1`, filter by process name too (`chrome.exe`, `msedge.exe`), then walk the tree for `TabItem`, `Edit`, and `Button`. On my real Meet call (7 open tabs, 63 buttons), each query took 25-32 ms active and 37-46 ms minimized. The address bar returned `meet.google.com/pdk-tnrt-wmt?authuser=0` (no `https://`), and UIA found `Turn on microphone`, `Captions and translation`, `Leave call`, and participant names even while minimized.

Three UIA traps came up right away:

- Lazy accessibility tree: Chromium builds page accessibility trees on demand, so the first query can come back empty. Retry once or twice.
- Active tab only: UIA lists every tab's name, but page buttons and captions only exist for the front tab. When the user switches to Gmail, cache the last mute state and drop mic audio if they were muted.
- Localized tab names: Chromium appends tab status in the browser's UI language. My Spanish browser showed `Uso de memoria de Meet - pdk-tnrt-wmt: grabación de la cámara y el micrófono: 562 MB` while Meet's buttons stayed English (`Turn on microphone`). Match substrings and handle translations, never exact strings.

### Window capture, Picture-in-Picture, and why you can't just capture the tab

Recording the full screen leaks notifications, Slack, or a password manager, so you target the browser window with Windows Graphics Capture (tested in Python with `windows-capture`; in Electron you'd start from `desktopCapturer.getSources({ types: ['window'] })`, though I haven't tested that Electron path).

![Five captures of the same Chrome window. With the call tab selected: 58.5 frames per second. After switching tabs: 58 frames per second, of the inbox. Fully covered by another window: no frames. Minimized: no frames. The Picture-in-Picture window, with the main one minimized: 60 frames per second.](assets/window-capture-states.png)

Window capture breaks as soon as someone multitasks during a call:

- Tab switching: WGC captures the Chrome window, not the Meet tab. Clicking Gmail records the user's inbox at full frame rate unless you poll the active tab via UIA and blank the video.
- Occlusion and minimizing: When another window fully covers Chrome, [Chrome treats it like a background tab and stops rendering frames](https://chromium.googlesource.com/chromium/src/+/main/docs/windows_native_window_occlusion_tracking.md). On my real Meet call, capture dropped from 29.0 fps straight to 0.0 fps with no errors behind a maximized window, recovering to 29.0 fps when uncovered. Minimizing also gave 0.0 fps. Recall.ai's docs note that [Legacy capture keeps recording behind a covering window](https://docs.recall.ai/docs/legacy-local-recording-behavior#when-will-legacy-capture-record-video) via a different capture path.
- Automatic Picture-in-Picture: Switching tabs in Meet pops open an [auto-PiP window](https://workspaceupdates.googleblog.com/2024/08/picture-in-picture-in-google-meet-will-open-when-switching-tabs.html) (`Chrome_WidgetWin_1`, `WS_EX_TOPMOST`) titled `Meet - pdk-tnrt-wmt` without the browser suffix. On my call it held 31.2 fps while the main window sat on another tab, kept 29.2 fps when I minimized the main window (0.0 fps), and closed when I returned to Meet. Following it means detecting that window, switching capture, and surviving a resolution drop (1920x1200 to 454x587).

Why not capture the Meet tab directly with Chrome's `getDisplayMedia()` or [`chrome.tabCapture`](https://developer.chrome.com/docs/extensions/reference/api/tabCapture)? In my test, tab capture held 30 fps even when covered, minimized, or on another tab, and [`surfaceSwitching: 'exclude'`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia#surfaceswitching) hides "Share this tab instead". The catch is that both APIs only work from inside Chrome (`getDisplayMedia()` needs a web page and picker, and `chrome.tabCapture` needs a Chrome extension), so an Electron desktop app would have to ship a companion Chrome extension too (Recall.ai has a guide on [building a Chrome recording extension with `tabCapture`](https://www.recall.ai/blog/how-to-build-a-chrome-recording-extension)).

### Speaker diarization and getting real names

Two files separate "me" from "them", which works for 1-on-1 calls, but "them" can easily be five people in one mixed track. Splitting speakers out of mixed audio ([diarization](https://www.recall.ai/blog/speaker-diarization)) degrades fast on overlapping speech: on the AMI meeting benchmark, pyannote reports a [17% diarization error rate](https://huggingface.co/pyannote/speaker-diarization-community-1).

Even perfect audio diarization only outputs "Speaker 1" and "Speaker 2", not who is your PM vs the customer. To get real names without an SDK, recorders scrape Meet's live captions or active-speaker tiles via an extension or UIA. That breaks silently whenever Google changes Meet's minified CSS classes (like `iOzk7`) or DOM tree: in [one real commit](https://github.com/vivek-nexus/transcriptonic/commit/208a088660389b654c0755072a47d344b5d86894), TranscripTonic had to replace `firstChild` with `childNodes[1]` in three places after Meet added one extra `<div>`. ARIA labels last longer, but they are localized and need captions enabled. Nothing crashes when a selector breaks. You just ship transcripts with blank speaker names until a customer complains.

### After the call

I stopped building the DIY path after capture to keep this post focused on recording. In production you still need:

- Crash-safe files and remuxing: `recorder.start(5000)` flushes chunks so crashes don't lose the call (killing a test after five 1-second chunks left a playable 5.04-second file). Keep chunks in order (only the first holds the header) and run `ffmpeg -i them.webm -c copy them-fixed.webm`, because [Chromium's `MediaRecorder` never writes a duration header](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/modules/mediarecorder/README.md) needed for seeking.
- Resilient uploads: People shut their laptops the second a call ends, so you need a local buffer, a persistent queue across restarts, and cleanup for abandoned S3 multipart uploads (5 MiB minimum per part except the last).
- Transcription and monitoring: A backend pipeline with retries, word-level timestamps, mic/system alignment, plus a live volume meter and alerts for empty speaker names since almost every capture bug fails silently.

## Option 2: Using Recall.ai's Desktop Recording SDK

Recall.ai's [Desktop Recording SDK](https://docs.recall.ai/docs/desktop-sdk) is an npm package for Electron covering meeting detection, capture, upload, and transcription via their API. On Windows it supports [Google Meet in Chrome and Edge, plus the Zoom and Microsoft Teams desktop apps](https://docs.recall.ai/docs/dsdk-supported-platforms), as well as Apple Silicon Macs.

My own testing was narrower: Google Meet in Chrome 159 on Windows 11 with SDK v2.0.50 across 27 short recordings (December 20-22). Everything outside that comes from Recall.ai's docs.

### Raw Media vs Legacy capture

The SDK tries [Raw Media](https://docs.recall.ai/docs/desktop-recording-sdk-raw-media) first. Per [Recall's FAQ](https://docs.recall.ai/docs/desktop-recording-sdk-faq#how-does-the-desktop-recording-sdk-record-meetings), Raw Media captures the audio, camera, and screen-share streams exchanged directly between the client and meeting provider, giving separate tracks per participant. On Meet it needs `browser-automation` (Step 2), and because it doesn't capture window pixels, minimizing or switching tabs doesn't cut the video.

When Raw Media isn't available, it falls back to [Legacy capture](https://docs.recall.ai/docs/legacy-local-recording-behavior): OS audio, window capture, and accessibility info like Option 1. It follows Meet's PiP at lower resolution, records one mixed track, and loses video when minimized or on another tab without PiP.

![Raw Media compared with Legacy capture. What it records: the call's own audio and video streams, or the meeting window, the microphone, and the system audio. Who joins the call: no bot in either, but with Raw Media, Meet lists your user a second time. Audio: one track per participant, or one mixed track. Speaker names: each track carries its participant's name, or names come from who Meet shows as speaking. Meet tab in the background: video keeps recording, or no video unless Picture-in-Picture is open.](assets/raw-media-vs-legacy.png)

The same app and API request produced very different structures (Raw Media was a 91-second call between my laptop and a second account on my phone and Legacy was 24 seconds of me talking alone on my laptop):

| | Raw Media recording | Legacy recording |
| --- | --- | --- |
| Separate audio | Two tracks, both 91.0 s long and aligned | None |
| Participants in the transcript | Two, each with its Meet name | Me, twice: participant `0` and participant `32766` |

In Legacy mode, `0` was the Meet participant and `32766` is [the reserved ID for the local mic](https://docs.recall.ai/docs/legacy-local-recording-behavior#why-does-the-desktop-sdk-show-duplicate-participants) (`32767` is system audio). Since the SDK can attach a detected name to those IDs, I showed up twice, so filter both out when counting participants.

### Two real surprises: the Meet companion entry and silent fallback

First, no bot joins and there is no waiting room, **but with Raw Media Google Meet lists your user a second time as a "companion"** (Meet's second-screen mode). Everyone on the call sees it, so warn users before their first recording and don't treat it as a recording notice.

Second, if Raw Media fails to start (unsupported client, missing permission, or unavailable metadata per [the docs](https://docs.recall.ai/docs/specialized-configurations#how-to-identify-legacy-capture)), the SDK silently falls back to Legacy so you don't drop the call. This happened to me twice, 14 minutes apart, with `browser-automation` already granted, and the very next recording used Raw Media again.

Always check `rawMedia` on `recording-started`, show it in your UI, and save it with the recording. To force Legacy on purpose, pass `disableRawMedia: true` to `startRecording`.

### Step by step: from a Meet call to a diarized transcript

The [sample app](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample) is plain JavaScript with no build step: `src/main.js` drives the SDK in Electron's main process, while `src/backend.js` holds the API key, mints single-use upload tokens, and handles webhooks. Media streams straight from the laptop to Recall.ai without touching your server.

![On your user's computer, main.js controls the Desktop Recording SDK and gets an upload token from backend.js, the only place with the API key. First, backend.js creates an upload in Recall.ai. Second, the SDK sends it the call's audio and video. Third, a webhook says the recording is ready. Fourth, backend.js requests the transcript. Fifth, a webhook says the transcript is ready.](assets/how-it-works-light.png)

Local setup needs Node.js 22.12+, a Recall.ai API key, an ngrok domain, and a webhook endpoint with its signing secret. One gotcha: on accounts created on or after December 15, 2025, create the workspace verification secret first on the API keys page or webhooks arrive unsigned (full setup in the [README](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample#run-it)). The sample runs post-call. For live data during the call, the SDK also emits [real-time per-participant audio events](https://docs.recall.ai/docs/desktop-recording-sdk-raw-media#per-participant-audio-and-video) (not tested here).

[![The sample app after a call. Click to watch the demo.](assets/demo-poster.webp)](assets/demo.mp4)

The snippets below are trimmed from commit `3d419e6` ([`callRecallApi`](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample/blob/3d419e6/src/backend.js#L282) is a small `fetch` wrapper with auth headers).

#### Step 1: Register listeners before `init()`

Register listeners before calling `init()` because the first `permission-status` event fires during `init()`. `meeting-detected` replaces Option 1's window discovery, and routing `meeting-updated` to the same handler merges late metadata like the Meet URL:

```js
// src/main.js
import RecallAiSdk from '@recallai/desktop-sdk';

const meetings = new Map();
function onMeeting({ window }) {
  meetings.set(window.id, { ...meetings.get(window.id), ...window });
}

RecallAiSdk.addEventListener('permission-status', onPermissionStatus);
RecallAiSdk.addEventListener('meeting-detected', onMeeting);
RecallAiSdk.addEventListener('meeting-updated', onMeeting);
RecallAiSdk.addEventListener('recording-started', onRecordingStarted);
RecallAiSdk.addEventListener('recording-ended', onRecordingEnded);

await RecallAiSdk.init({
  apiUrl: 'https://us-west-2.recall.ai', // your workspace's region
  acquirePermissionsOnStartup: [], // skips macOS startup prompts; Windows ignores it
});
```

#### Step 2: Request Raw Media permission before the first call

```js
await RecallAiSdk.requestPermission('browser-automation');
```

Put this behind an onboarding button ("Enable recording") since granting it can restart the browser. Wait for `permission-status` to emit `granted`, not just for the promise to resolve.

#### Step 3: Create a fresh upload on your backend

```js
// src/backend.js
const upload = await callRecallApi('POST', '/api/v1/sdk_upload/', {
  recording_config: {
    video_mixed_mp4: {}, // the video to play back
    participant_events: {}, // names, and who spoke when
    audio_separate_raw: {}, // one audio track per participant, Raw Media only
  },
});
// Send upload.upload_token to Electron; keep upload.id and upload.recording_id.
```

Create a new upload per recording attempt so your API key stays on the backend. To post an automatic notice in Meet chat when recording starts (untested in the sample), add `_chat_compliance_message: "I'm recording this meeting to take notes."` next to `recording_config` and watch `compliance-message-status` (`sent`, `timeout`, or `cancelled`) per [the docs](https://docs.recall.ai/docs/desktop-sdk#send-a-compliance-message-in-meeting-chat). Notice isn't consent where two-party consent laws apply.

#### Step 4: Start, check `rawMedia`, and stop

```js
// src/main.js
await RecallAiSdk.startRecording({ windowId, uploadToken });

function onRecordingStarted({ window, rawMedia }) {
  if (window.id !== windowId) return;
  showStatus(rawMedia ? 'Raw Media' : 'Legacy capture');
}

await RecallAiSdk.stopRecording({ windowId });
```

Rely on `recording-started` and `recording-ended` for real state. Don't auto-record on every `meeting-detected`: right after stopping, the SDK detects the still-open call under a new `windowId`. Deduplicate by Meet URL ([Recall's FAQ](https://docs.recall.ai/docs/desktop-recording-sdk-faq#how-to-deduplicate-dsdk-session-on-the-same-device)).

#### Step 5: Verify and deduplicate webhooks

Wait for `sdk_upload.complete` (not `recording-ended`) before requesting a transcript:

```js
// src/backend.js
const seen = new Set(); // message IDs already handled

async function handleWebhookRequest(req, res) {
  let rawBody;
  try {
    const chunks = [];
    for await (const chunk of req) chunks.push(chunk);
    rawBody = Buffer.concat(chunks).toString('utf8'); // exact bytes that were signed
    verifyRequestFromRecall({ secret, headers: req.headers, payload: rawBody });
  } catch {
    return res.writeHead(400).end();
  }
  res.writeHead(200).end(); // respond before doing work

  // Accounts created before December 15, 2025 use svix-id instead of webhook-id.
  const messageId = req.headers['webhook-id'] ?? req.headers['svix-id'];
  if (seen.has(messageId)) return;
  seen.add(messageId);

  let event;
  try {
    const payload = JSON.parse(rawBody);
    event = payload.event;
    if (event === 'sdk_upload.complete') await createTranscript(payload.data.recording.id);
    if (event === 'transcript.done') await fetchTranscript(payload.data.transcript.id);
  } catch (err) {
    console.error(event, err);
  }
}
```

Verify the HMAC on the raw body before `JSON.parse()` ([`verifyRequestFromRecall`](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample/blob/3d419e6/src/backend.js#L158) is ~20 lines), return `200` immediately, and deduplicate message IDs (an old 502 endpoint of mine got 7 retries over a day+, matching Recall's [retry schedule](https://docs.recall.ai/reference/webhooks-overview#retry-schedules)). Subscribe to `sdk_upload.recording_started` as a canary for wrong secrets, and subscribe only to `sdk_upload.complete` ([webhook docs](https://docs.recall.ai/docs/desktop-recording-sdk-webhooks)), not both `complete` and `completed`, because both appear in the dashboard and both fired for the same recording in my workspace.

#### Step 6: Request the diarized transcript and play the video

```js
async function createTranscript(recordingId) {
  await callRecallApi('POST', `/api/v1/recording/${recordingId}/create_transcript/`, {
    provider: { recallai_async: { language_code: 'auto' } },
    diarization: { use_separate_streams_when_available: true },
  });
}

async function fetchTranscript(transcriptId) {
  const transcript = await callRecallApi('GET', `/api/v1/transcript/${transcriptId}/`);
  const response = await fetch(transcript.data.download_url); // pre-signed, no API key
  return response.json();
}
```

`use_separate_streams_when_available: true` transcribes each Raw Media track separately with Meet names (on Legacy, the same call falls back to active-speaker events). Labels are per device, so multiple people sharing one laptop come back under one name ([hybrid diarization](https://docs.recall.ai/docs/diarization#hybrid-diarization) can separate their voices via a third-party provider, without names).

Across 25 short recordings (5-91 seconds), 24 transcripts arrived in 6-12 seconds and the slowest took 27 seconds. Each entry pairs a participant with timestamped words:

```json
{
  "participant": { "id": 200, "name": "Maya Lopez", "is_host": false },
  "words": [
    { "text": "Agreed.", "start_timestamp": { "relative": 73.9 }, "end_timestamp": { "relative": 74.8 } }
  ]
}
```

For playback, store `recordingId` and fetch a fresh `recording.media_shortcuts.video_mixed.data.download_url` from `GET /api/v1/recording/${recordingId}/` when the user clicks Play, because pre-signed video URLs [expire after 5 hours](https://docs.recall.ai/docs/video-playback).

### Before you ship it

Six things have to change from the local sample before shipping to real users:

- Move `backend.js` (zero Electron imports) to an authenticated server with a database and webhook timestamp checks so your API key isn't shipped inside Electron.
- Unpack the SDK outside `app.asar` and code-sign the app because it spawns native binaries ([publishing guide](https://docs.recall.ai/docs/publishing-your-app)).
- Allow the SDK's `postinstall` script in npm 12+, pnpm, or Bun, or startup fails with `Desktop SDK: Couldn't launch!` ([installation docs](https://docs.recall.ai/docs/desktop-sdk#installation)).
- Stop active recordings on quit (`stopRecording`, wait for `recording-ended`, then `shutdown()`). The sample's [`quitSafely`](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample/blob/3d419e6/src/main.js#L279) waits up to 10 seconds.
- Plan for no offline mode: Recall's [safe shutdown docs](https://docs.recall.ai/docs/dsdk-safe-shutdown) say it survives brief drops and stops after 60 seconds offline.
- On Windows, [meeting detection](https://docs.recall.ai/docs/desktop-recording-sdk-faq#why-isnt-my-meeting-being-detected) requires Chrome or Edge on the active virtual desktop (Brave wasn't detected, and an already-open call needed a leave/rejoin to be picked up).

## Build it or use the SDK?

| What happens | Your own capture | Desktop Recording SDK |
| --- | --- | --- |
| The default output changes mid-call | Plain loopback goes silent with no error. Process loopback and `restrictOwnAudio` keep going | Audio comes from the call's streams, not an output device |
| Your user mutes in Meet | Your recorder keeps hearing the mic unless you read Meet's mute state | [The SDK stops recording it](https://docs.recall.ai/docs/desktop-recording-sdk-vs-native-and-cross-platform-apis#mute-detection) |
| Your user switches to another tab | Window capture records that tab | The call keeps recording |
| Two people talk at once | Your user has their own track. Everyone else shares one, and audio diarization mixes them up | One audio track per participant |
| Speaker names | Scraped from Meet's DOM, until Google changes it | Included in the transcript |
| The network drops for minutes | You can keep writing to disk | Survives short drops, stops after 60 seconds offline |
| Where the audio goes | Wherever you choose | Recall.ai's cloud |

The SDK column comes from Recall.ai's docs, except separate tracks and speaker names which I verified directly. On Legacy fallback, three rows revert toward Option 1: OS audio devices, one mixed track, and no video on another tab without PiP.

The takeaway from building both:

- Go with the SDK if you need reliable speaker names, video across tab switches, or both macOS and Windows. Tradeoffs: cloud media, no offline mode, Meet's duplicate companion entry, and usage pricing (~$13/month per user for 20 hours at [December 2026 rates](https://www.recall.ai/pricing): $0.50/hr recording + $0.15/hr transcription, and storage is free for 7 days, then $0.05/recorded hour per 30 days).
- Build it yourself if two tracks ("me" and "them") are enough or audio can't leave the user's machine. For a personal Windows 11 notetaker, the 44-line Electron recorder plus local Whisper goes far as long as you keep `restrictOwnAudio`, add a volume meter, and handle Meet's mute button.
- Don't underestimate maintenance. Recall's own [SDK changelog](https://docs.recall.ai/docs/dsdk-changelog) has recent Windows fixes for black Meet video starting in Chrome 158, calls splitting in two after returning from a background tab, and Meet mute detection. If you own capture, every Chrome or Meet change like that is your bug to fix.
