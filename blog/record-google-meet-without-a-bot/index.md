# How to record Google Meet without a bot: video, per-participant audio and diarized transcripts

## What we're building

> **The goal:** every feature request from our customer calls becomes a Linear issue, with a clip of the customer asking for it.

<video src="demo.mp4" poster="demo-poster.webp" width="100%" controls playsinline>
</video>

To cut that clip, we need to keep the recording. A note taker doesn't have to: Granola, for example, [works from the transcript and doesn't save the audio](https://docs.granola.ai/help-center/taking-notes/transcription). That's why we're building our own.

We also don't want a bot that has to be let into the call, so the recorder has to run on our computer. We'll build it in JavaScript, with Electron. You can write the recording part yourself or use an SDK.

## What we need from the call

What you have to build depends on your use case. For ours, we need:

- **The recording, with audio and video**, to cut the clip. The customer may be showing something on the screen.
- **The transcript, with the right name on every sentence.** If our PM asks "would dark mode help?" and the transcript says it was the customer, we have just invented a feature request.
- **Nothing live.** We create the issues after the call.

We'll do it for Google Meet on Windows.

## What it takes to build it

### Capture the audio and video

Windows can record everything the computer plays ([loopback recording](https://learn.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording)). Electron has it as [`audio: 'loopback'`](https://www.electronjs.org/docs/latest/api/session#sessetdisplaymediarequesthandlerhandler-opts). Everything comes in one mix, even notifications.

The mix doesn't include our own voice, so we also record the microphone and keep both in sync. With speakers, the microphone also picks up the other people, so we have to remove the echo.

For the video, we can [record the browser window](https://learn.microsoft.com/en-us/windows/uwp/audio-video-camera/screen-capture), but if we switch tabs, it records the other tab.

### Know who said what

With two people in the call, this is easy: the microphone has our voice and the computer's audio has theirs. With more people, the other voices are mixed.

Working out who said each sentence is called diarization. Some models do it from the mixed audio, but they make mistakes and return labels like "Speaker 1" instead of names. A separate audio stream for each participant is more reliable, but hard to get from Meet.

So we have to get the names from Meet's page, for example its live captions.

### Upload, store and transcribe

The upload has to survive a bad connection, and the recording has to stay private. To cut the clip, the transcription service has to return the time of each word.

### Keep it working when Meet changes

To get the names, our code has to read them from Meet's page, and Google can change that page at any time. It happened to [this open source extension](https://github.com/teja119/google-meet-transcriber): it found Meet's captions by their CSS class names, Google changed them, and it stopped working until someone fixed it.

### If you need something else

| If you need... | What changes |
|---|---|
| Text during the call | You need a fast model that transcribes while people talk |
| Mac | The user has to give permission, and [the setup changes with the macOS version](https://www.electronjs.org/docs/latest/api/desktop-capturer#caveats) |
| Zoom or Teams | The call can be in a desktop app, so there is no web page to read the names from |

## Using an SDK for the capture

We don't want to maintain the part that gets the names, so we use Recall.ai's [Desktop Recording SDK](https://docs.recall.ai/docs/desktop-sdk). It captures the call, uploads it and gives us a transcript with names.

When Meet changes, we still have to wait for a new version of the SDK and update it, but we don't have to find out what broke. For example, [one update](https://docs.recall.ai/docs/dsdk-changelog) fixed a bug that mixed up the other person with you while presenting.

### How the SDK works

From opening the call to getting the transcript, this is what happens:

1. The SDK tells our app when there is a call open.
2. When we click Start, our backend asks Recall.ai for an upload token. The token only works for that recording, so the API key never leaves the backend.
3. The SDK records the call and sends it straight to Recall.ai. The video never goes through our server.
4. When the recording is ready, Recall.ai calls our backend (a webhook), and we ask for the transcript. Another webhook tells us when it's done.

This is the same call, first with our own recorder and then with the SDK. The big difference is that the voices never get mixed, so nobody has to guess the names:

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="how-the-sdk-works-dark.webp">
  <img src="how-the-sdk-works-light.webp" width="860" alt="The same Google Meet call with Maya, Luis and you, recorded in two ways. Building it yourself, Maya and Luis arrive in one audio mix, your microphone is recorded apart, and the names are read from Meet's page. Your code syncs the audio, removes the echo, stores the video, transcribes and guesses which name goes with each voice. With the SDK and Raw Media, the Desktop SDK records one audio stream per person with their name, and Recall.ai stores the video and transcribes each stream. You only build the backend, which gives the SDK an upload token and receives webhooks.">
</picture>
</p>

So we still need a backend, and the user has to give the SDK permission to use the browser, once, before the first call.

### Raw Media vs Legacy capture

The SDK can record a call in two ways:

- **[Raw Media](https://docs.recall.ai/docs/desktop-recording-sdk-raw-media)** takes the call's own audio and video, with a separate stream for each person. It's the one in the diagram above.
- **[Legacy capture](https://docs.recall.ai/docs/specialized-configurations)** records what your computer shows and plays. The audio is one mix, and the names come from who Meet shows as speaking. When two people talk at once, words can go to the wrong person.

The SDK uses Legacy capture when it [can't use Raw Media](https://docs.recall.ai/docs/specialized-configurations). Neither one adds a bot to the call, but in our tests with Raw Media, Meet listed us twice. The second entry is a companion, and other people can [see it](https://support.google.com/meet/answer/11295507), but the host doesn't have to let it in.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="raw-media-vs-legacy-dark.webp">
  <img src="raw-media-vs-legacy-light.webp" width="760" alt="Raw Media compared with Legacy capture. What it records: the call's own audio and video streams, or the meeting window, the mic and the system audio. Who joins the call: no bot, but Meet can list you twice, as a companion, or no bot. Speaker names: one audio stream per person, each with its own name, or names matched from mixed audio, which can fail if people overlap. Meet tab in the background: video keeps recording, or it stops without picture-in-picture. Setup on Windows: one permission before the first call, or no permission prompts.">
</picture>
</p>

We use Raw Media because the right name matters more to us than an extra entry in the list. If you can't have that entry, try Legacy capture, with [`disableRawMedia: true`](https://docs.recall.ai/docs/specialized-configurations).

Even with Raw Media, two people sharing a laptop [get the same name](https://docs.recall.ai/docs/diarization).

### When it's better to build it yourself

- **You don't need names or video.** Recording the system audio and the mic is enough.
- **The recording can't leave your computers.** The SDK [uploads it to Recall.ai](https://docs.recall.ai/docs/desktop-sdk).
- **You need Linux or Intel Macs.** The SDK [doesn't support them](https://docs.recall.ai/docs/dsdk-supported-platforms).
- **You record a lot of hours.** Recall.ai costs [$0.50 per hour, plus $0.15 for the transcript](https://www.recall.ai/pricing), so your own recorder can be cheaper.

If you host the calls on a [Google Workspace plan with recording](https://support.google.com/meet/answer/9308681), [Meet's API](https://developers.google.com/workspace/meet/api/guides/artifacts) may already give you the video and transcript.

## Adding it to an Electron app

[The template](https://github.com/DKeAlvaro/recall-desktop-sdk-meet-sample) has the whole recorder and its setup. You need Windows with Chrome, Node.js and a Recall.ai account. These are the two parts that matter most.

Starting the recording, with the call that the SDK found and the token from the backend:

```js
// src/main.js
await RecallAiSdk.startRecording({ windowId, uploadToken: upload.uploadToken });
```

The SDK then sends a `recording-started` event. Check its `rawMedia` value: if it's `false`, you are recording with Legacy capture.

And asking for the transcript, with each person's audio transcribed separately:

```js
// src/backend.js
await callRecallApi('POST', `/api/v1/recording/${upload.recordingId}/create_transcript/`, {
  provider: { recallai_async: { language_code: 'auto' } },
  diarization: { use_separate_streams_when_available: true },
});
```

In the template, the backend runs inside the app, to try it without a server. Don't ship it like that, or every user will have your API key.

## From the transcript to Linear

With the names right, the rest is short. A model (we use Gemini) picks the sentences where a customer asks for something. Our code copies the quote and its time from the transcript, so the model can't invent them, and [ffmpeg](https://ffmpeg.org/) cuts that moment from the video.

Nothing goes to Linear until you click "Create issue", because the model can be wrong.

We've only tested it on Windows with Chrome, in short calls.
