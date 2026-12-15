# HISPlayer API

This page describes the public API of the HISPlayer Unity XR SDK. It has two classes:

* [**HISPlayerManager**](#hisplayermanager-api): playback, tracks, captions, audio, DRM and rendering.
* [**HISPlayerDownloadManager**](#hisplayerdownloadmanager-api): offline download.

| I want to... | Go to |
|---|---|
| Write my first player script | [Quick start](#quick-start) |
| Understand how to call the API | [How to use the API](#how-to-use-the-api) |
| Set up streams in the Inspector or in code | [Stream settings](#stream-settings) |
| Find a function (all of them, by task) | [Summary](#summary) |
| React to events and errors | [Events](#events), [Errors](#errors) |
| Look up a type or an enum | [Types and enums](#types-and-enums) |
| Download content for offline playback | [HISPlayerDownloadManager](#hisplayerdownloadmanager-api) |

---

# HISPlayerManager API

**Package:** `HISPlayerAPI` (SDK package `com.hisplayer.hisplayersdk`)

```csharp
public class HISPlayerManager : MonoBehaviour
```

**HISPlayerManager** is the main class of the SDK. It plays video and gives access to tracks, captions, audio, DRM and rendering. To use it, make your own script that **inherits from `HISPlayerManager`** and add the script to a GameObject.

## Quick start

1. Create a script that **inherits from `HISPlayerManager`** and add it to a GameObject.
2. Set the streams (URL, render mode, XR layer) in **Multi Stream Properties** in the Inspector. See [Stream settings](#stream-settings).
3. Call **`SetUpPlayer()`** before any other player function.
4. Override the **event functions** you need. Always call `base.Awake()` if you override `Awake()`.

```csharp
using HISPlayerAPI;
using UnityEngine;

public class MyPlayer : HISPlayerManager
{
    protected override void Awake()
    {
        base.Awake();   // required
    }

    void Start()
    {
        SetUpPlayer();  // initialize the players
    }

    protected override void EventPlaybackReady(HISPlayerEventInfo eventInfo)
    {
        // The stream is ready. param1 is the number of tracks.
        Debug.Log($"Player {eventInfo.playerIndex} ready, tracks: {eventInfo.param1}");
    }

    protected override void ErrorInfo(HISPlayerErrorInfo errorInfo)
    {
        Debug.LogError($"HISPlayer error {errorInfo.errorType}: {errorInfo.stringInfo}");
    }
}
```

Set the **License Key** in the Inspector (**`licenseKey`**). It is not required in the Unity Editor.
If **`autoPlay`** of a stream is off, call `Play(playerIndex)` yourself (for example in `EventPlaybackReady`).

---

## How to use the API

**`playerIndex`**: Almost every function takes a `playerIndex`. It is the index of an element in **Multi Stream Properties** (`multiStreamProperties`): index 0 is the first element, 1 the second, and so on. The same value is in `HISPlayerEventInfo.playerIndex`.

**Access**: Most functions are `protected`, so you must call them from a script that inherits from **HISPlayerManager**. To call one from a Unity button or another script, make a `public` function in your script that calls it. Functions that are `public` in the SDK can be called from any script.

**Order**: Call **SetUpPlayer** first. Use **GetTracks** and the track functions after `EventPlaybackReady`.

## Summary

Click a method name to go to its description. Methods that are `public` can be called from any script (see [How to use the API](#how-to-use-the-api)).

### Related types

| Type | Description |
|---|---|
| [StreamProperties](#stream-settings) | The settings of one stream (an element of Multi Stream Properties). |
| [XRLayerProperties](#xrlayerproperties) | The XR layer settings of a stream (**ExternalSurface** render mode). |
| [HISPlayerEventInfo](#hisplayereventinfo), [HISPlayerErrorInfo](#hisplayererrorinfo) | The information that events and errors give. |
| [HISPlayerTrack](#hisplayertrack), [HISPlayerAudioTrack and HISPlayerCaptionTrack](#hisplayeraudiotrack-and-hisplayercaptiontrack) | Video, audio and caption tracks. |
| [VideoSourceOptions](#videosourceoptions), [DRM_Token](#drm_token), [ExternalSubtitle and ExternalSubtitleList](#externalsubtitle-and-externalsubtitlelist), [HTTPHeader and HTTPHeaderList](#httpheader-and-httpheaderlist) | Content options. |
| [Enums](#enums) | `HISPlayerRenderMode`, `HISPlayerError`, `LogLevel` and others. |

### Events and errors (functions that you can override)

| Method | Description |
|---|---|
| `Awake` | Unity start. Call `base.Awake()` if you override it. |
| `EventPlaybackReady`, `EventPlaylistChange`, `EventVideoSizeChange`, `EventPlaybackPlay`, `EventPlaybackPause`, `EventPlaybackStop`, `EventPlaybackSeek`, `EventVolumeChange`, `EventEndOfPlaylist`, `EventOnTrackChange`, `EventVideoTrackChange`, `EventOnStreamRelease`, `EventTextRender`, `EventAutoTransition`, `EventPlaybackBuffering`, `EventEndOfContent`, `EventNetworkConnected`, `EventTimelineUpdated` | See the [Events](#events) table. |
| `ErrorInfo`, `ErrorNetworkFailed` | See [Errors](#errors). |

### Method summary

#### Lifecycle

| Return type | Method |
|---|---|
| `protected void` | [**SetUpPlayer**](#setupplayer)()<br>Initializes the player system. |
| `protected void` | [**Release**](#release)()<br>Frees all resources. |
| `protected void` | [**ReleaseAsync**](#releaseasync)(`Action onReleased`)<br>Frees all resources and calls a callback when done. |

#### Playback control

| Return type | Method |
|---|---|
| `protected void` | [**Play**](#play)(`int playerIndex`)<br>Plays a stream. |
| `protected void` | [**Pause**](#pause)(`int playerIndex`)<br>Pauses a stream. |
| `protected void` | [**Stop**](#stop)(`int playerIndex`)<br>Stops a stream. |
| `protected void` | [**Seek**](#seek)(`int playerIndex, long milliseconds`)<br>Seeks to a time. |
| `protected void` | [**SeekToFrame**](#seektoframe)(`int playerIndex, long frameNumber`)<br>Seeks to a frame. |
| `protected void` | [**SetVolume**](#setvolume)(`int playerIndex, float volume`)<br>Sets the volume. |
| `protected float` | [**GetVolume**](#getvolume)(`int playerIndex`)<br>Gets the volume. |
| `protected bool` | [**IsMuted**](#ismuted)(`int playerIndex`)<br>Checks if a stream is muted. |
| `protected void` | [**SetPlaybackSpeedRate**](#setplaybackspeedrate)(`int playerIndex, float speed`)<br>Sets the playback speed. |
| `protected float` | [**GetPlaybackSpeedRate**](#getplaybackspeedrate)(`int playerIndex`)<br>Gets the playback speed. |
| `protected bool` | [**IsPlaying**](#isplaying)(`int playerIndex`)<br>Checks if a stream is playing. |
| `protected bool` | [**IsLive**](#islive)(`int playerIndex`)<br>Checks if the content is live. |
| `protected long` | [**GetVideoPosition**](#getvideoposition)(`int playerIndex`)<br>Gets the timeline position. |
| `protected long` | [**GetVideoDuration**](#getvideoduration)(`int playerIndex`)<br>Gets the duration. |
| `protected long` | [**GetProgramDateTimeEpoch**](#getprogramdatetimeepoch)(`int playerIndex`)<br>Gets the program date time as epoch. |
| `protected string` | [**GetProgramDateTimeString**](#getprogramdatetimestring)(`int playerIndex`)<br>Gets the program date time as text. |
| `protected int` | [**GetVideoWidth**](#getvideowidth)(`int playerIndex`)<br>Gets the width of the current track. |
| `protected int` | [**GetVideoHeight**](#getvideoheight)(`int playerIndex`)<br>Gets the height of the current track. |

#### Streams and content

| Return type | Method |
|---|---|
| `protected void` | [**AddStream**](#addstreamnewstream)(`StreamProperties newStream`)<br>Adds a stream. |
| `protected void` | [**AddStream**](#addstreamnewstream-out-streamindex)(`StreamProperties newStream, out int streamIndex`)<br>Adds a stream and returns its index. |
| `protected void` | [**RemoveStream**](#removestream)(`int playerIndex`)<br>Removes a stream. |
| `protected void` | [**AddVideoContent**](#addvideocontenturl-mimetype)(`int playerIndex, string url, HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION`)<br>Adds a URL to a stream. |
| `protected void` | [**AddVideoContent**](#addvideocontenturl-keyserveruri-tokenkey-tokenvalue-mimetype)(`int playerIndex, string url, string keyServerUri, string tokenKey = "", string tokenValue = "", HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION`)<br>Adds DRM content to a stream. |
| `protected void` | [**AddVideoContent**](#addvideocontenturl-httpheaderlist-mimetype)(`int playerIndex, string url, HTTPHeaderList httpHeaderList, HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION`)<br>Adds content with HTTP headers to a stream. |
| `protected void` | [**AddVideoContent**](#addvideocontenturl-options)(`int playerIndex, string url, VideoSourceOptions options = default`)<br>Adds content with options to a stream. |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturlindex)(`int playerIndex, int urlIndex`)<br>Switches to another URL of the playlist. |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturl)(`int playerIndex, string url`)<br>Changes the video of a stream. |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturl-mimetype)(`int playerIndex, string url, HISPlayerMimeTypes mimeType, int startingBitrate = 0`)<br>Changes the video of a stream, with a MIME type and an optional initial bitrate. |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturl-mimetype-extsubtitles-startingbitrate)(`int playerIndex, string url, HISPlayerMimeTypes mimeType, ExternalSubtitleList extSubtitles, int startingBitrate = 0`)<br>Changes the video of a stream, with external subtitles and an optional initial bitrate (Android). |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturl-keyserveruri-tokenkey-tokenvalue-mimetype)(`int playerIndex, string url, string keyServerURI, string tokenKey = "", string tokenValue = "", HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION, int startingBitrate = 0`)<br>Changes the video of a stream to DRM content. |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturl-options)(`int playerIndex, string url, VideoSourceOptions options = default`)<br>Changes the video of a stream, with options. |
| `protected void` | [**ChangeVideoContent**](#changevideocontenturl-httpheaderlist)(`int playerIndex, string url, HTTPHeaderList httpHeaderList, int startingBitrate = 0`)<br>Changes the video of a stream, with HTTP headers. |
| `protected void` | [**RemoveVideoContent**](#removevideocontent)(`int playerIndex, int urlIndex`)<br>Removes a URL from a stream. |

#### Video tracks and ABR

| Return type | Method |
|---|---|
| `protected HISPlayerTrack[]` | [**GetTracks**](#gettracks)(`int playerIndex`)<br>Gets the video tracks. |
| `protected int` | [**GetTrackCount**](#gettrackcount)(`int playerIndex`)<br>Gets the number of video tracks. |
| `protected int` | [**GetTrackBitrate**](#gettrackbitrate)(`int playerIndex, int trackIndex`)<br>Gets the bitrate of a track. |
| `protected int` | [**GetTrackWidth**](#gettrackwidth)(`int playerIndex, int trackIndex`)<br>Gets the width of a track. |
| `protected int` | [**GetTrackHeight**](#gettrackheight)(`int playerIndex, int trackIndex`)<br>Gets the height of a track. |
| `protected string` | [**GetTrackID**](#gettrackid)(`int playerIndex, int trackIndex`)<br>Gets the ID of a track. |
| `protected void` | [**SelectTrack**](#selecttrack)(`int playerIndex, int trackIndex`)<br>Uses one track and disables ABR. |
| `protected void` | [**SetMaxBitrate**](#setmaxbitrate)(`int playerIndex, int bitrate`)<br>Sets the maximum bitrate. |
| `protected void` | [**SetMinBitrate**](#setminbitrate)(`int playerIndex, int bitrate`)<br>Sets the minimum bitrate. |
| `protected void` | [**EnableABR**](#enableabr)(`int playerIndex`)<br>Turns ABR on. |
| `protected void` | [**DisableABR**](#disableabr)(`int playerIndex`)<br>Turns ABR off. |
| `protected int` | [**GetNetworkBandwidth**](#getnetworkbandwidth)()<br>Gets the network bandwidth. |
| `protected int` | [**GetCurrentVideoBitrate**](#getcurrentvideobitrate)(`int playerIndex`)<br>Gets the bitrate of the video track that is playing (Android). |
| `protected void` | [**SetFastStartBandwidthEstimate**](#setfaststartbandwidthestimate)(`bool enable`)<br>Uses the first transfer sample as the bandwidth estimate (Android). |
| `protected void` | [**ResetBandwidthEstimate**](#resetbandwidthestimate)()<br>Discards the bandwidth measured by earlier playbacks (Android). |
| `protected void` | [**SetQualityChangeDurationsInMs**](#setqualitychangedurationsinms)(`int minDurationForQualityIncreaseMs, int maxDurationForQualityDecreaseMs, int minDurationToRetainAfterDiscardMs`)<br>Sets how long ABR waits before it changes the quality (Android). |

#### Audio tracks

| Return type | Method |
|---|---|
| `public HISPlayerAudioTrack[]` | [**GetAudioTrackList**](#getaudiotracklist)(`int playerIndex`)<br>Gets the audio tracks. |
| `public int` | [**GetAudioCount**](#getaudiocount)(`int playerIndex`)<br>Gets the number of audio tracks. |
| `public string` | [**GetAudioID**](#getaudioid)(`int playerIndex, int audioTrackIndex`)<br>Gets the ID of an audio track. |
| `public string` | [**GetAudioLanguage**](#getaudiolanguage)(`int playerIndex, int audioTrackIndex`)<br>Gets the language of an audio track. |
| `public void` | [**SelectAudioTrack**](#selectaudiotrack)(`int playerIndex, int audioTrackIndex`)<br>Uses an audio track. |

#### Captions

| Return type | Method |
|---|---|
| `protected void` | [**EnableCaptions**](#enablecaptions)(`int playerIndex, bool enabled`)<br>Turns captions on or off. |
| `public HISPlayerCaptionTrack[]` | [**GetCaptionTrackList**](#getcaptiontracklist)(`int playerIndex`)<br>Gets the captions. |
| `public int` | [**GetCaptionsCount**](#getcaptionscount)(`int playerIndex`)<br>Gets the number of captions. |
| `public string` | [**GetCaptionID**](#getcaptionid)(`int playerIndex, int ccTrackIndex`)<br>Gets the ID of a caption. |
| `public string` | [**GetCaptionLanguage**](#getcaptionlanguage)(`int playerIndex, int ccTrackIndex`)<br>Gets the language of a caption. |
| `public void` | [**SelectCaptionTrack**](#selectcaptiontrack)(`int playerIndex, int ccTrackIndex`)<br>Uses a caption. |

#### Audio data (Unity audio)

| Return type | Method |
|---|---|
| `public float[][]` | [**GetAudioData**](#getaudiodata)(`int playerIndex, int sampleSizePerChannel`)<br>Gets the PCM data of each channel. |
| `public void` | [**FillAudioData**](#fillaudiodata)(`int playerIndex, float[] audioData, int inputChannelIndex, List<int> speakerChannelIndexes`)<br>Fills an audio buffer with PCM data. |
| `public int` | [**GetAudioSessionId**](#getaudiosessionid)(`int playerIndex`)<br>Gets the audio session ID. |

#### Multistream

| Return type | Method |
|---|---|
| `protected void` | [**SynchronizeMultiStreams**](#synchronizemultistreams)(`int primaryPlayerIndex, int secondaryPlayerIndex, long offsetMs = 0`)<br>Makes a secondary stream follow a primary stream. |

#### DRM (Widevine)

| Return type | Method |
|---|---|
| `public string` | [**GetWidevineSecurityLevel**](#getwidevinesecuritylevel)(`int playerIndex`)<br>Gets the Widevine security level. |

#### Rendering and external surface

| Return type | Method |
|---|---|
| `public void` | [**SetExternalSurface**](#setexternalsurface)(`int playerIndex, IntPtr surface`)<br>Sets the external surface of a player. |
| `public void` | [**ReleaseExternalSurface**](#releaseexternalsurface)(`int playerIndex`)<br>Releases the external surface of a player. |
| `public void` | [**EnableSurfaceCopy**](#enablesurfacecopy)(`int playerIndex, RenderTexture targetTexture`)<br>Copies the video frame to a RenderTexture. |
| `public void` | [**DisableSurfaceCopy**](#disablesurfacecopy)(`int playerIndex, RenderTexture targetTexture`)<br>Stops the surface copy. |
| `public void` | [**SetStereoscopicRendering**](#setstereoscopicrendering)(`int playerIndex, HISPlayerStereoMode stereoMode, bool overrideRect, Rect srcRectLeft, Rect srcRectRight, Rect destRectLeft, Rect destRectRight`)<br>Sets stereoscopic rendering (old API). |

#### Settings and diagnostics

| Return type | Method |
|---|---|
| `public void` | [**SetLogLevel**](#setloglevel)(`LogLevel logLevel`)<br>Sets how many logs are shown. |
| `public string[]` | [**GetAvailableCodecs**](#getavailablecodecs)()<br>Gets the codecs of the device. |
| `protected void` | [**SetMinBufferDurationInMs**](#setminbufferdurationinms)(`int minBufferDurationInMs`)<br>Sets the minimum buffer duration. |
| `protected void` | [**SetMaxBufferDurationInMs**](#setmaxbufferdurationinms)(`int maxBufferDurationInMs`)<br>Sets the maximum buffer duration. |
| `protected void` | [**SetPlaybackBufferInMs**](#setplaybackbufferinms)(`int playbackBufferInMs`)<br>Sets the playback buffer. |
| `protected void` | [**SetTargetBufferSize**](#settargetbuffersize)(`int targetBufferSize`)<br>Sets the target buffer size in bytes (Android). |
| `protected void` | [**SetPrioritizeTimeOverBufferSize**](#setprioritizetimeoverbuffersize)(`bool enable`)<br>Gives priority to the buffer durations over the buffer size (Android). |
| `protected void` | [**SetBufferConfiguration**](#setbufferconfiguration)(`int minBufferDurationInMs, int maxBufferDurationInMs, int targetBufferSize, bool prioritizeTimeOverSize`)<br>Sets the whole buffer configuration at once (Android). |
| `protected void` | [**SetDecodedFrameBufferEnabled**](#setdecodedframebufferenabled)(`bool enabled, int playerIndex = 0`)<br>Advanced: turns the decoded frame buffer on or off. |
| `protected Task<Texture2D>` | [**GetDecodedFrameAtTimestamp**](#getdecodedframeattimestamp)(`int msec, bool deletePreviousFrames = true`)<br>Advanced: gets a decoded frame. |
| `protected Vector2Int` | [**GetDecodedFramesBufferRange**](#getdecodedframesbufferrange)()<br>Advanced: gets the range of the decoded frame buffer. |

## Fields

| Field | Type | Description |
|---|---|---|
| `licenseKey` | `string` | License key that makes the SDK work. Not required in the Unity Editor. |
| `multiStreamProperties` | `List<StreamProperties>` | The properties of every stream. Do not change this list directly: use **AddStream** and **RemoveStream**. |

## Stream settings

Each element of **Multi Stream Properties** is a `StreamProperties` object. You can set most values in the Inspector. Values marked *read-only* have no setter in code: set them in the Inspector or with the constructor.

### Constructors

| Constructor | Description |
|---|---|
| `StreamProperties()` | Default values. |
| `StreamProperties(bool isLoopPlaybackEnabled = true, bool isAutoTransitionEnabled = false, bool isUnityAudioEnabled = false, HISPlayerAmbisonicAudio ambisonic = HISPlayerAmbisonicAudio.NONE)` | Sets **LoopPlayback**, **AutoTransition**, **UnityAudio** and **AmbisonicAudio**, in that order. |

### Rendering

| Member | Type | Description |
|---|---|---|
| `renderMode` | `HISPlayerRenderMode` | Type of texture for rendering. `NONE` by default. |
| `material` | `Material` | The Unity Material. |
| `rawImage` | `RawImage` | The Unity Raw Image. |
| `renderTexture` | `RenderTexture` | The Unity Render Texture. |
| `externalSurface` | `IntPtr` | The external surface object. |
| `xrLayer` | `XRLayerProperties` | For the **ExternalSurface** render mode on an XR device (OpenXR composition layer). See [XRLayerProperties](#xrlayerproperties). |
| `EnableRendering` | `bool` | Turns rendering of this stream on or off. You can change it at any moment, but only at runtime. |
| `FlipTextureVertically` | `bool` | Flips the texture vertically (Material, RenderTexture and RawImage). Set it before **SetUpPlayer** or **AddStream**. Android only. |

### Content

| Member | Type | Description |
|---|---|---|
| `url` | `List<string>` | The URLs of the stream (the playlist). |
| `urlMimeTypes` | `List<HISPlayerMimeTypes>` | The MIME type of each URL, at the same index as `url`. |
| `autoPlay` | `bool` | If true, the player starts playing after the set-up. |
| `ExternalSubtitles` | `List<ExternalSubtitleList>` *(read-only)* | The external subtitles, one **ExternalSubtitleList** per URL. Each subtitle becomes a caption track: it is in **GetCaptionTrackList** and you can select it with **SelectCaptionTrack**. Android only. Add to the returned list; do not assign a new list. |
| `CustomHTTPHeaders` | `List<HTTPHeaderList>` *(read-only)* | The custom HTTP headers, one **HTTPHeaderList** per URL. See [Custom HTTP Headers](/custom-http-headers.md). Add to the returned list; do not assign a new list. |
| `EnableCustomHTTPHeaders` | `bool` *(read-only)* | True if custom HTTP headers are enabled for this stream. Set in the Inspector. |
| `SynchronizeCustomHTTPHeaders()` | method | Updates the internal header data after you change **CustomHTTPHeaders**. |

### Playback

| Member | Type | Description |
|---|---|---|
| `LoopPlayback` | `bool` *(read-only)* | Loops the current playback. `true` by default. |
| `AutoTransition` | `bool` *(read-only)* | Goes to the next video of the playlist when one ends. Has no effect when **LoopPlayback** is true. `false` by default. |
| `startingBitrate` | `int` | Initial bitrate in bits per second: the first track is chosen with a bitrate up to this value. `0` = not used (default). Only a value greater than 0 is applied. Shown in the Inspector as **Initial Bitrate (Android, bps)**. Android only. |
| `manifestTimeout` | `int` | Timeout of the manifest request. |
| `segmentsTimeout` | `int` | Timeout of the segment requests. |

### Audio

| Member | Type | Description |
|---|---|---|
| `UnityAudio` | `bool` *(read-only)* | Gives the audio data to a Unity AudioSource through `OnAudioFilterRead()` instead of the device speaker. `SetVolume` does not work in this mode: change the volume of the Unity AudioSource. `false` by default. See [Audio Data Retrieval](/audio-retrieval.md). |
| `AmbisonicAudio` | `HISPlayerAmbisonicAudio` *(read-only)* | Ambisonic audio: ambiX (1st to 3rd order) and TBE. Enabling it disables **UnityAudio**. `NONE` by default. See [Ambisonic](/ambisonic.md). |

### DRM

| Member | Type | Description |
|---|---|---|
| `enableDRM` | `bool` | Enables DRM for this stream. Set it to true before you use the DRM versions of **AddVideoContent** and **ChangeVideoContent**. |
| `keyServerURI` | `List<string>` | The DRM license server of each URL. |
| `DRMTokens` | `List<DRM_Token>` | The DRM token of each URL. See [DRM_Token](#drm_token). |

### Advanced

| Member | Type | Description |
|---|---|---|
| `adsProperties` | `List<AdsProperties>` | Advertisement settings. Not used on XR headsets. |

### XRLayerProperties

Used by `StreamProperties.xrLayer` for the **ExternalSurface** render mode (Android OpenXR).

| Member | Type | Description |
|---|---|---|
| `videoScreen` | `GameObject` | The GameObject where the video is rendered. An empty GameObject is enough. Its Transform sets the position, rotation and scale of the video. |
| `order` | `int` | Order of the video relative to the rest of the scene. **1 or higher**: the video is over everything the camera renders. **-1 or lower**: the video is behind everything. **Never use 0** (the order of Unity's own scene layer). Use a different value for each stream. A stereo layer uses two orders: this one and the next. |
| `projection` | `HISPlayerXRLayerProjection` | `Quad` (flat screen placed by `videoScreen`), `Equirect360` or `Equirect180`. |
| `stereoMode` | `HISPlayerStereoMode` | `None` (mono), `LeftRight` or `TopBottom`. A stereo layer uses two composition orders: the **order** value and the next one. |
| `matchVideoAspect` | `bool` | Makes the quad match the aspect ratio of the video (for example, a 21:9 film is not stretched to a 16:9 quad). The quad never grows past the scale of `videoScreen`. `Quad` projection only. |
| `radius` | `float` | Radius, in metres, of the equirect sphere. `0` (default) makes a 360° video infinite. `Equirect360` and `Equirect180` only. |

---

## Events

Events tell you what the player does. To use an event, **override** the function in your script that inherits from `HISPlayerManager`. Every function receives a [`HISPlayerEventInfo`](#hisplayereventinfo) (`eventType`, `playerIndex`, `param1`..`param4`, `stringInfo`), except `EventTextRender`. A `param` that an event does not use is `-1`.

```csharp
protected override void EventPlaybackReady(HISPlayerEventInfo eventInfo)
{
    // your code
}
```

| Function | `HISPlayerEvent` | When it happens | Parameters |
|---|---|---|---|
| `EventPlaybackReady` | `HISPLAYER_EVENT_PLAYBACK_READY` | The playback of a stream is ready. Functions such as **GetTracks** return `null` before this event. | `param1`: number of tracks |
| `EventPlaylistChange` | `HISPLAYER_EVENT_PLAYLIST_CHANGE` | The playlist changed (a URL was added or removed). | `param1`: playlist length |
| `EventVideoSizeChange` | `HISPLAYER_EVENT_VIDEO_SIZE_CHANGE` | The video size of the current track changed. | `param1`: width, `param2`: height |
| `EventPlaybackPlay` | `HISPLAYER_EVENT_PLAYBACK_PLAY` | A playback started to play. | |
| `EventPlaybackPause` | `HISPLAYER_EVENT_PLAYBACK_PAUSE` | A playback was paused. | |
| `EventPlaybackStop` | `HISPLAYER_EVENT_PLAYBACK_STOP` | A playback was stopped. | |
| `EventPlaybackSeek` | `HISPLAYER_EVENT_PLAYBACK_SEEK` | A playback was sought to a new position. | `param1`: old position (ms), `param2`: new position (ms) |
| `EventVolumeChange` | `HISPLAYER_EVENT_VOLUME_CHANGE` | The volume changed. | `param1`: new volume |
| `EventEndOfPlaylist` | `HISPLAYER_EVENT_END_OF_PLAYLIST` | A playlist reached its end. | |
| `EventOnTrackChange` | `HISPLAYER_EVENT_ON_TRACK_CHANGE` | The tracks of the stream changed. ABR does **not** trigger this event. | `param1`: video tracks, `param2`: subtitle tracks, `param3`: audio tracks |
| `EventVideoTrackChange` | `HISPLAYER_EVENT_VIDEO_TRACK_CHANGE` | The video track that is playing changed, for example when ABR switches to another quality. Unlike `EventVideoSizeChange`, it is also triggered between tracks that have the same resolution. Android only. | `param1`: width, `param2`: height, `param3`: bitrate in bps (same value as `HISPlayerTrack.bitrate`) |
| `EventOnStreamRelease` | `HISPLAYER_EVENT_ON_STREAM_RELEASE` | A player or stream was released. | `param1`: number of players after the release |
| `EventTextRender` | `HISPLAYER_EVENT_TEXT_RENDER` | The text of a caption was generated. Receives a [`HISPlayerCaptionElement`](#hisplayercaptionelement), not a `HISPlayerEventInfo`. | `caption`, `position`, `alignment`, `line` |
| `EventAutoTransition` | `HISPLAYER_EVENT_AUTO_TRANSITION` | The playback went to the next video of the playlist by itself. | |
| `EventPlaybackBuffering` | `HISPLAYER_EVENT_PLAYBACK_BUFFERING` | A playback is buffering. | |
| `EventEndOfContent` | `HISPLAYER_EVENT_END_OF_CONTENT` | A playback reached the end of the video content. | |
| `EventNetworkConnected` | `HISPLAYER_EVENT_NETWORK_CONNECTED` | The network is connected again. | |
| `EventTimelineUpdated` | `HISPLAYER_EVENT_TIMELINE_UPDATED` | The timeline of the current video was updated. For live content this can happen regularly, and it can change the value of **GetVideoPosition()**. | |

The events `HISPLAYER_EVENT_AD_BLOCK_STARTED`, `HISPLAYER_EVENT_AD_BLOCK_END`, `HISPLAYER_EVENT_AD_STARTED`, `HISPLAYER_EVENT_AD_STOPPED`, `HISPLAYER_EVENT_AD_PODS_INFO` and `HISPLAYER_EVENT_ID3_METADATA` exist in the `HISPlayerEvent` enum, but they are not used on XR headsets.

### Awake

`protected virtual void Awake()`: Unity calls it when the scene starts. You can override it, but you **must call `base.Awake()`** in your function.

---

## Errors

Override **`ErrorInfo`** to get every error. It receives a [`HISPlayerErrorInfo`](#hisplayererrorinfo) (`errorType`, `playerIndex`, `param1`, `stringInfo`). The network error also has its own function.

| Function | When it happens |
|---|---|
| `protected virtual void ErrorInfo(HISPlayerErrorInfo errorInfo)` | Any error. Check `errorInfo.errorType` against the [`HISPlayerError`](#hisplayererror) list. |
| `protected virtual void ErrorNetworkFailed(HISPlayerErrorInfo errorInfo)` | `HISPLAYER_ERROR_NETWORK_FAILED`: the Internet connection fails. |

---

## Methods

The methods are in alphabetical order. In every method, `playerIndex` is the index of the stream in **Multi Stream Properties** (see [How to use the API](#how-to-use-the-api)).

### AddStream(newStream)

```csharp
protected void AddStream(StreamProperties newStream);
```

Adds a new stream to `multiStreamProperties`. Use this function; do not change the list by hand.

**Parameters**

| Name | Description |
|---|---|
| `newStream` | The properties of the new stream. |

### AddStream(newStream, out streamIndex)

```csharp
protected void AddStream(StreamProperties newStream, out int streamIndex);
```

Adds a new stream to `multiStreamProperties`, like the first form, and gives you its index. Use this function; do not change the list by hand.

**Parameters**

| Name | Description |
|---|---|
| `newStream` | The properties of the new stream. |
| `streamIndex` | The index of the new stream. Use it as `playerIndex` in other functions, for example **RemoveStream**. |

### AddVideoContent(url, mimeType)

```csharp
protected void AddVideoContent(int playerIndex, string url, HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION);
```

Adds new content (a URL) to a stream. The `url` can be a local file path. If **`enableDRM`** is true, the content is added with an empty license.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `mimeType` | Optional. The MIME type of the URL. Default: `URL_EXTENSION` (the type comes from the URL extension). |

### AddVideoContent(url, keyServerUri, tokenKey, tokenValue, mimeType)

```csharp
protected void AddVideoContent(int playerIndex, string url, string keyServerUri, string tokenKey = "", string tokenValue = "", HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION);
```

Adds new DRM-protected content to a stream, with its license server and an optional token. **`enableDRM`** must be true. The `url` can be a local file path.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `keyServerUri` | The DRM license server of the URL. |
| `tokenKey, tokenValue` | Optional. The DRM token for the license server. Default: `""`. |
| `mimeType` | Optional. The MIME type of the URL. Default: `URL_EXTENSION` (the type comes from the URL extension). |

### AddVideoContent(url, httpHeaderList, mimeType)

```csharp
protected void AddVideoContent(int playerIndex, string url, HTTPHeaderList httpHeaderList, HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION);
```

Adds new content to a stream, with custom HTTP headers for its requests. The `url` can be a local file path.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `httpHeaderList` | The custom HTTP headers to attach to the requests for this content. |
| `mimeType` | Optional. The MIME type of the URL. Default: `URL_EXTENSION` (the type comes from the URL extension). |

### AddVideoContent(url, options)

```csharp
protected void AddVideoContent(int playerIndex, string url, VideoSourceOptions options = default);
```

Adds new content to a stream, with optional values (external subtitles, HTTP headers, DRM, MIME type). The `url` can be a local file path.

Example:

```csharp
ExternalSubtitleList subtitles = new ExternalSubtitleList();
subtitles.Add("https://.../subtitles_en.vtt", "en");
subtitles.Add("https://.../subtitles_es.srt", "es");

AddVideoContent(playerIndex, "https://...", new VideoSourceOptions { ExternalSubtitles = subtitles, keyServerURI = "https://..." });
```

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `options` | Optional values: external subtitles, HTTP headers, DRM and MIME type. See [VideoSourceOptions](#videosourceoptions). |

### ChangeVideoContent(urlIndex)

```csharp
protected void ChangeVideoContent(int playerIndex, int urlIndex);
```

Changes the video of a stream to another URL that is already in the playlist. The next playback starts **paused** if **`autoPlay`** is off.

**Parameters**

| Name | Description |
|---|---|
| `urlIndex` | Index of the URL in the list of URLs. |

### ChangeVideoContent(url)

```csharp
protected void ChangeVideoContent(int playerIndex, string url);
```

Changes the video of a stream to a new URL. The next playback starts **paused** if **`autoPlay`** is off. This replaces the playlist with the new content. The `url` can be a local file path.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |

### ChangeVideoContent(url, mimeType)

```csharp
protected void ChangeVideoContent(int playerIndex, string url, HISPlayerMimeTypes mimeType, int startingBitrate = 0);
```

Changes the video of a stream to a new URL with a MIME type. The next playback starts **paused** if **`autoPlay`** is off. This replaces the playlist with the new content. The `url` can be a local file path.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `mimeType` | The MIME type of the URL. |
| `startingBitrate` | Optional. Initial bitrate in bits per second: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: `0` (not used). Android only. |

### ChangeVideoContent(url, mimeType, extSubtitles, startingBitrate)

```csharp
protected void ChangeVideoContent(int playerIndex, string url, HISPlayerMimeTypes mimeType, ExternalSubtitleList extSubtitles, int startingBitrate = 0);
```

Changes the video of a stream to a new URL, with external subtitles and an optional initial bitrate. With `startingBitrate` = 0 it works like the overload with a MIME type. The next playback starts **paused** if **`autoPlay`** is off. This replaces the playlist with the new content.

> **Platform:** Android only.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `mimeType` | The MIME type of the URL. |
| `extSubtitles` | The external subtitles of the URL (`null` for none). |
| `startingBitrate` | Optional. Initial bitrate in bits per second: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: `0` (not used). Android only. |

### ChangeVideoContent(url, keyServerURI, tokenKey, tokenValue, mimeType)

```csharp
protected void ChangeVideoContent(int playerIndex, string url, string keyServerURI, string tokenKey = "", string tokenValue = "", HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION, int startingBitrate = 0);
```

Changes the video of a stream to new DRM-protected content, with its license server and an optional token. The next playback starts **paused** if **`autoPlay`** is off. This replaces the playlist with the new content. The `url` can be a local file path.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `keyServerURI` | The DRM license server of the URL. |
| `tokenKey, tokenValue` | Optional. The DRM token for the license server. Default: `""`. |
| `mimeType` | Optional. The MIME type of the URL. Default: `URL_EXTENSION` (the type comes from the URL extension). |
| `startingBitrate` | Optional. Initial bitrate in bits per second: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: `0` (not used). Android only. |

### ChangeVideoContent(url, options)

```csharp
protected void ChangeVideoContent(int playerIndex, string url, VideoSourceOptions options = default);
```

Changes the video of a stream to a new URL, with optional values (external subtitles, HTTP headers, DRM, MIME type). The next playback starts **paused** if **`autoPlay`** is off. This replaces the playlist with the new content. The `url` can be a local file path.

Example:

```csharp
ExternalSubtitleList subtitles = new ExternalSubtitleList();
subtitles.Add("https://.../subtitles_en.vtt", "en");
subtitles.Add("https://.../subtitles_es.srt", "es");

ChangeVideoContent(playerIndex, "https://...", new VideoSourceOptions { ExternalSubtitles = subtitles, keyServerURI = "https://..." });
```

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `options` | Optional values: external subtitles, HTTP headers, DRM, MIME type and initial bitrate. See [VideoSourceOptions](#videosourceoptions). |

### ChangeVideoContent(url, httpHeaderList)

```csharp
protected void ChangeVideoContent(int playerIndex, string url, HTTPHeaderList httpHeaderList, int startingBitrate = 0);
```

Changes the video of a stream to a new URL, with custom HTTP headers for its requests. The next playback starts **paused** if **`autoPlay`** is off. This replaces the playlist with the new content. The `url` can be a local file path.

**Parameters**

| Name | Description |
|---|---|
| `url` | The link to the new video. Check that it is correct. |
| `httpHeaderList` | The custom HTTP headers to attach to the requests for this content. |
| `startingBitrate` | Optional. Initial bitrate in bits per second: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: `0` (not used). Android only. |

### DisableABR

```csharp
protected void DisableABR(int playerIndex);
```

Turns ABR off: the player does not change tracks, whatever the bandwidth.

### DisableSurfaceCopy

```csharp
public void DisableSurfaceCopy(int playerIndex, RenderTexture targetTexture);
```

Stops the copy that **EnableSurfaceCopy** started.

**Parameters**

| Name | Description |
|---|---|
| `targetTexture` | The RenderTexture that received the frame. |

### EnableABR

```csharp
protected void EnableABR(int playerIndex);
```

Turns ABR on: the player changes tracks by itself. ABR is on by default.

### EnableCaptions

```csharp
protected void EnableCaptions(int playerIndex, bool enabled);
```

Turns the captions of the stream on or off.

**Parameters**

| Name | Description |
|---|---|
| `enabled` | `true` to turn the captions on. |

### EnableSurfaceCopy

```csharp
public void EnableSurfaceCopy(int playerIndex, RenderTexture targetTexture);
```

Copies the video output frame (the external surface) to a RenderTexture. You can put the texture on any Unity mesh (a Cube, a Quad). Call it after **SetUpPlayer**.

**Parameters**

| Name | Description |
|---|---|
| `targetTexture` | The RenderTexture that receives the frame. |

### FillAudioData

```csharp
public void FillAudioData(int playerIndex, float[] audioData, int inputChannelIndex, List<int> speakerChannelIndexes);
```

Fills the audio buffer with new audio PCM data.

**Parameters**

| Name | Description |
|---|---|
| `audioData` | The audio buffer to fill. |
| `inputChannelIndex` | Index of the audio channel, in the channel order of the stream (for example C=0, L=1, R=2, Ls=3, Rs=4). |
| `speakerChannelIndexes` | Speaker output channels (for example L=0, R=1 in Stereo speaker mode). |

> **Note:** Use this function when **`UnityAudio`** is true. **Android only.** See [Audio Data Retrieval](/audio-retrieval.md).
>
> **Limits:** Call it only inside `OnAudioFilterRead()`. Anywhere else the buffer stays empty (all zero). The sound that you write there gets no Unity 3D processing (distance attenuation, panning).

### GetAudioCount

```csharp
public int GetAudioCount(int playerIndex);
```

Gets the number of audio tracks of the stream.

**Returns:** The number of audio tracks.

### GetAudioData

```csharp
public float[][] GetAudioData(int playerIndex, int sampleSizePerChannel);
```

Gets the audio PCM data of each channel, as float arrays. The channel order is the channel layout of the stream's audio, for example C L R Ls Rs.

**Parameters**

| Name | Description |
|---|---|
| `sampleSizePerChannel` | The size of the data that you request for each channel. |

**Returns:** The PCM data. One array per channel.

> **Note:** Use this function when **`UnityAudio`** is true. **Android only.** See [Audio Data Retrieval](/audio-retrieval.md).

### GetAudioID

```csharp
public string GetAudioID(int playerIndex, int audioTrackIndex);
```

Gets the ID of an audio track.

**Parameters**

| Name | Description |
|---|---|
| `audioTrackIndex` | Index of the audio track. |

### GetAudioLanguage

```csharp
public string GetAudioLanguage(int playerIndex, int audioTrackIndex);
```

Gets the language of an audio track.

**Parameters**

| Name | Description |
|---|---|
| `audioTrackIndex` | Index of the audio track. |

### GetAudioSessionId

```csharp
public int GetAudioSessionId(int playerIndex);
```

Gets the audio session identifier.

**Returns:** The identifier.

### GetAudioTrackList

```csharp
public HISPlayerAudioTrack[] GetAudioTrackList(int playerIndex);
```

Gets information about all audio tracks of the stream.

**Returns:** An array of [HISPlayerAudioTrack](#hisplayeraudiotrack-and-hisplayercaptiontrack).

### GetAvailableCodecs

```csharp
public string[] GetAvailableCodecs();
```

Gets the codecs that the device supports. You can call it before or after **SetUpPlayer**.

**Returns:** The list of codecs.

### GetCaptionID

```csharp
public string GetCaptionID(int playerIndex, int ccTrackIndex);
```

Gets the ID of a caption.

**Parameters**

| Name | Description |
|---|---|
| `ccTrackIndex` | Index of the caption. |

### GetCaptionLanguage

```csharp
public string GetCaptionLanguage(int playerIndex, int ccTrackIndex);
```

Gets the language of a caption.

**Parameters**

| Name | Description |
|---|---|
| `ccTrackIndex` | Index of the caption. |

### GetCaptionsCount

```csharp
public int GetCaptionsCount(int playerIndex);
```

Gets the number of captions of the stream.

**Returns:** The number of captions.

### GetCaptionTrackList

```csharp
public HISPlayerCaptionTrack[] GetCaptionTrackList(int playerIndex);
```

Gets information about all captions of the stream.

**Returns:** An array of [HISPlayerCaptionTrack](#hisplayeraudiotrack-and-hisplayercaptiontrack).

### GetCurrentVideoBitrate

```csharp
protected int GetCurrentVideoBitrate(int playerIndex);
```

Gets the bitrate of the video track that is playing. It is the same value as `HISPlayerTrack.bitrate`. It tells apart the tracks that have the same resolution, and it follows the ABR track switches. To know when the track changes, use `EventVideoTrackChange`.

> **Platform:** Android only.

**Returns:** The bitrate in bps, or `-1` if it is not known or not supported.

### GetDecodedFrameAtTimestamp

```csharp
protected Task<Texture2D> GetDecodedFrameAtTimestamp(int msec, bool deletePreviousFrames = true);
```

Gets a decoded frame. This is an advanced feature.

**Parameters**

| Name | Description |
|---|---|
| `msec` | The timestamp of the frame, in milliseconds. |
| `deletePreviousFrames` | Optional. Default: `true`. |

### GetDecodedFramesBufferRange

```csharp
protected Vector2Int GetDecodedFramesBufferRange();
```

Gets the range of the buffer of decoded frames. This is an advanced feature.

### GetNetworkBandwidth

```csharp
protected int GetNetworkBandwidth();
```

Gets the current network bandwidth.

**Returns:** An estimation, in kbps.

### GetPlaybackSpeedRate

```csharp
protected float GetPlaybackSpeedRate(int playerIndex);
```

Gets the speed rate of the stream.

**Returns:** The speed rate.

### GetProgramDateTimeEpoch

```csharp
protected long GetProgramDateTimeEpoch(int playerIndex);
```

Gets the epoch time of the first `EXT-X-PROGRAM-DATE-TIME` tag of the manifest. Only for HLS manifests that have the tag.

**Returns:** Seconds since 1970.

### GetProgramDateTimeString

```csharp
protected string GetProgramDateTimeString(int playerIndex);
```

Gets the `EXT-X-PROGRAM-DATE-TIME` value of the manifest. Only for HLS manifests that have the tag.

**Returns:** The value, as a string.

### GetTrackBitrate

```csharp
protected int GetTrackBitrate(int playerIndex, int trackIndex);
```

Gets the bitrate of a track.

**Parameters**

| Name | Description |
|---|---|
| `trackIndex` | Index of the track in the list returned by **GetTracks**. |

### GetTrackCount

```csharp
protected int GetTrackCount(int playerIndex);
```

Gets the number of video tracks of the stream.

**Returns:** The number of tracks.

### GetTrackHeight

```csharp
protected int GetTrackHeight(int playerIndex, int trackIndex);
```

Gets the height of a track.

**Parameters**

| Name | Description |
|---|---|
| `trackIndex` | Index of the track in the list returned by **GetTracks**. |

### GetTrackID

```csharp
protected string GetTrackID(int playerIndex, int trackIndex);
```

Gets the ID of a track.

**Parameters**

| Name | Description |
|---|---|
| `trackIndex` | Index of the track in the list returned by **GetTracks**. |

### GetTracks

```csharp
protected HISPlayerTrack[] GetTracks(int playerIndex);
```

Gets the video tracks of the current video.

**Returns:** An array of [HISPlayerTrack](#hisplayertrack).

> **Note:** Call it after `EventPlaybackReady`. Before that event it returns `null`.

### GetTrackWidth

```csharp
protected int GetTrackWidth(int playerIndex, int trackIndex);
```

Gets the width of a track.

**Parameters**

| Name | Description |
|---|---|
| `trackIndex` | Index of the track in the list returned by **GetTracks**. |

### GetVideoDuration

```csharp
protected long GetVideoDuration(int playerIndex);
```

Gets the total duration of the current video.

**Returns:** The duration, in milliseconds.

### GetVideoHeight

```csharp
protected int GetVideoHeight(int playerIndex);
```

Gets the height of the current track.

**Returns:** The height.

### GetVideoPosition

```csharp
protected long GetVideoPosition(int playerIndex);
```

Gets the position on the timeline of the current video.

**Returns:** The position, in milliseconds.

### GetVideoWidth

```csharp
protected int GetVideoWidth(int playerIndex);
```

Gets the width of the current track.

**Returns:** The width.

### GetVolume

```csharp
protected float GetVolume(int playerIndex);
```

Gets the current audio volume of the stream.

**Returns:** The volume.

### GetWidevineSecurityLevel

```csharp
public string GetWidevineSecurityLevel(int playerIndex);
```

Gets the security level of the loaded Widevine DRM content, as a string. See [DRM](/drm.md) for the set-up.

**Returns:** The security level.

### IsLive

```csharp
protected bool IsLive(int playerIndex);
```

Checks if the content of the stream is live content.

**Returns:** `true` for live content.

### IsMuted

```csharp
protected bool IsMuted(int playerIndex);
```

Checks if the stream is muted.

**Returns:** `true` if the player is muted.

### IsPlaying

```csharp
protected bool IsPlaying(int playerIndex);
```

Checks if the stream is playing.

**Returns:** `true` if the player is playing.

### Pause

```csharp
protected void Pause(int playerIndex);
```

Pauses the stream.

### Play

```csharp
protected void Play(int playerIndex);
```

Plays the stream.

### ResetBandwidthEstimate

```csharp
protected void ResetBandwidthEstimate();
```

Discards the bandwidth that the previous playbacks measured, so that the next playback starts from the initial estimate. The bandwidth meter is shared by all the players of the app, so a previous playback otherwise affects the track that is selected at the start of the next one.

> **Platform:** Android only.
>
> **Limits:** Call it while no content is loading.

### Release

```csharp
protected void Release();
```

Frees all resources internally. In SDK 4.3.0 and below, call it before you change the Unity scene or quit the application. In SDK 4.4.0 and above, the SDK calls it automatically, so you do not need to.

> **Note:** Use **Release** (not **ReleaseAsync**) when you want to release and play again in the same scene.

### ReleaseAsync

```csharp
protected void ReleaseAsync(Action onReleased);
```

Frees all resources internally, like **Release**, and calls `onReleased` when the release is done. Use it instead of **Release** right before you change the Unity scene, and load the next scene inside `onReleased`.

With the **External Surface** render mode, the video is shown with XR Video Layers, and the scene usually has other XR layers too (UI panel, controller pointer). **ReleaseAsync** first hides those layers and releases a few frames later. On some XR devices, such as Android XR, a scene change while these layers are still shown can crash the app. If the scene has no such layers, the release happens at once.

```csharp
ReleaseAsync(() => SceneManager.LoadScene("NextScene"));
```

**Parameters**

| Name | Description |
|---|---|
| `onReleased` | Called when the release is done. It can be `null`. |

> **Note:** Do not keep playing in the same scene after you call it: the XR layers of the scene (UI panel, controller pointer) stay hidden. To release and play again in the same scene, use **Release**.

### ReleaseExternalSurface

```csharp
public void ReleaseExternalSurface(int playerIndex);
```

Releases the external surface of a player. This is optional: call it only before you destroy the surface at runtime. Call it after **SetUpPlayer**.

### RemoveStream

```csharp
protected void RemoveStream(int playerIndex);
```

Removes a stream (a player).

### RemoveVideoContent

```csharp
protected void RemoveVideoContent(int playerIndex, int urlIndex);
```

Removes content from the playlist of a stream.

**Parameters**

| Name | Description |
|---|---|
| `urlIndex` | Index of the URL in the list of URLs. |

### Seek

```csharp
protected void Seek(int playerIndex, long milliseconds);
```

Seeks the stream to a time of the video.

**Parameters**

| Name | Description |
|---|---|
| `milliseconds` | The time to seek to, in milliseconds. |

> **Note:** In the SDK the parameter is spelled `miliseconds` (one "l"). This matters only if you use a named argument.

### SeekToFrame

```csharp
protected void SeekToFrame(int playerIndex, long frameNumber);
```

Seeks the stream to a frame of the video.

**Parameters**

| Name | Description |
|---|---|
| `frameNumber` | The frame number to seek to. |

### SelectAudioTrack

```csharp
public void SelectAudioTrack(int playerIndex, int audioTrackIndex);
```

Selects an audio track. Call **GetAudioTrackList** first to see the tracks.

**Parameters**

| Name | Description |
|---|---|
| `audioTrackIndex` | Index of the audio track. |

### SelectCaptionTrack

```csharp
public void SelectCaptionTrack(int playerIndex, int ccTrackIndex);
```

Selects a caption. Call **GetCaptionTrackList** first to see the captions.

**Parameters**

| Name | Description |
|---|---|
| `ccTrackIndex` | Index of the caption. |

> **Note:** The text of the captions arrives in `EventTextRender`.

### SelectTrack

```csharp
protected void SelectTrack(int playerIndex, int trackIndex);
```

Selects a track as the main track. The possible tracks are the ones that **GetTracks** returns.

**Parameters**

| Name | Description |
|---|---|
| `trackIndex` | Index of the track in the list returned by **GetTracks**. |

> **Note:** This **disables ABR**. To turn it on again, use **EnableABR**.

### SetDecodedFrameBufferEnabled

```csharp
protected void SetDecodedFrameBufferEnabled(bool enabled, int playerIndex = 0);
```

Turns the buffer of decoded frames on or off. This is an advanced feature.

**Parameters**

| Name | Description |
|---|---|
| `enabled` | `true` to turn it on. |

### SetExternalSurface

```csharp
public void SetExternalSurface(int playerIndex, IntPtr surface);
```

Sets the external surface of a player. If one was already set, it is replaced. Use it when you change the shape of the overlay with a new surface. Call it after **SetUpPlayer**, with a valid new surface.

**Parameters**

| Name | Description |
|---|---|
| `surface` | The new external surface. |

### SetBufferConfiguration

```csharp
protected void SetBufferConfiguration(int minBufferDurationInMs, int maxBufferDurationInMs, int targetBufferSize, bool prioritizeTimeOverSize);
```

Sets the whole buffer configuration at once. Nothing changes when the durations are not valid (a negative value, or a maximum lower than the minimum).

> **Platform:** Android only.
>
> **Order:** Call it **before** [SetUpPlayer](#setupplayer).

**Parameters**

| Name | Description |
|---|---|
| `minBufferDurationInMs` | The minimum buffer duration, in milliseconds. |
| `maxBufferDurationInMs` | The maximum buffer duration, in milliseconds. |
| `targetBufferSize` | The target buffer size, in bytes. `0` or less = default. |
| `prioritizeTimeOverSize` | `true` to give priority to the buffer durations over the buffer size. |

### SetFastStartBandwidthEstimate

```csharp
protected void SetFastStartBandwidthEstimate(bool enable);
```

Uses the first transfer sample as the bandwidth estimate before the bandwidth meter has measured enough data. The player then selects a measured track from the second chunk, instead of using the default estimate. It is off by default. It has no effect when an initial bitrate (`startingBitrate`) is set.

> **Platform:** Android only.
>
> **Order:** Call it **before** [SetUpPlayer](#setupplayer).

**Parameters**

| Name | Description |
|---|---|
| `enable` | `true` to use the first transfer sample as the bandwidth estimate. |

### SetLogLevel

```csharp
public void SetLogLevel(LogLevel logLevel);
```

Sets the amount of logs to show. Every log whose level is **greater than or equal** to `logLevel` is shown. Call it before **SetUpPlayer** or **AddStream**.

**Parameters**

| Name | Description |
|---|---|
| `logLevel` | See [LogLevel](#loglevel). |

### SetMaxBitrate

```csharp
protected void SetMaxBitrate(int playerIndex, int bitrate);
```

Sets a new maximum bitrate. This does not disable ABR. The possible tracks are the ones that **GetTracks** returns.

**Parameters**

| Name | Description |
|---|---|
| `bitrate` | The bitrate, in bits per second. |

### SetMaxBufferDurationInMs

```csharp
protected void SetMaxBufferDurationInMs(int maxBufferDurationInMs);
```

Buffer setting of the players.

**Parameters**

| Name | Description |
|---|---|
| `maxBufferDurationInMs` | The duration, in milliseconds. |

### SetMinBitrate

```csharp
protected void SetMinBitrate(int playerIndex, int bitrate);
```

Sets a new minimum bitrate. This does not disable ABR. The possible tracks are the ones that **GetTracks** returns.

**Parameters**

| Name | Description |
|---|---|
| `bitrate` | The bitrate, in bits per second. |

### SetMinBufferDurationInMs

```csharp
protected void SetMinBufferDurationInMs(int minBufferDurationInMs);
```

Buffer setting of the players.

**Parameters**

| Name | Description |
|---|---|
| `minBufferDurationInMs` | The duration, in milliseconds. |

### SetPlaybackBufferInMs

```csharp
protected void SetPlaybackBufferInMs(int playbackBufferInMs);
```

Buffer setting of the players.

**Parameters**

| Name | Description |
|---|---|
| `playbackBufferInMs` | The duration, in milliseconds. |

### SetPlaybackSpeedRate

```csharp
protected void SetPlaybackSpeedRate(int playerIndex, float speed);
```

Sets the speed rate of the stream. The default is `1.0f`.

**Parameters**

| Name | Description |
|---|---|
| `speed` | Must be greater than `0.0f` and at most `8.0f`. |

### SetPrioritizeTimeOverBufferSize

```csharp
protected void SetPrioritizeTimeOverBufferSize(bool enable);
```

Sets whether the buffer duration limits have priority over the buffer size limit.

> **Platform:** Android only.
>
> **Order:** Call it **before** [SetUpPlayer](#setupplayer).

**Parameters**

| Name | Description |
|---|---|
| `enable` | `true` to give priority to the time over the size. |

### SetQualityChangeDurationsInMs

```csharp
protected void SetQualityChangeDurationsInMs(int minDurationForQualityIncreaseMs, int maxDurationForQualityDecreaseMs, int minDurationToRetainAfterDiscardMs);
```

Sets how long the adaptive track selection waits before it changes the quality. A lower `minDurationForQualityIncreaseMs` makes the quality go up sooner after the playback starts. A higher `maxDurationForQualityDecreaseMs` makes the player lower the quality sooner. A lower `minDurationToRetainAfterDiscardMs` replaces the buffered low quality chunks sooner. A value of `0` means the default value. Nothing changes when a value is negative.

> **Platform:** Android only.
>
> **Order:** Call it **before** [SetUpPlayer](#setupplayer).

**Parameters**

| Name | Description |
|---|---|
| `minDurationForQualityIncreaseMs` | The minimum buffered duration, in milliseconds, that is needed to switch to a higher quality. `0` = default (10000). |
| `maxDurationForQualityDecreaseMs` | The quality is only lowered when the buffered duration is below this value, in milliseconds. `0` = default (25000). |
| `minDurationToRetainAfterDiscardMs` | When the quality can go up, the buffered lower quality chunks (up to 1279x719) that start after this duration from the playback position are discarded and downloaded again in the higher quality. A lower value makes the quality go up sooner, but downloads more data. It only has effect when the buffered duration is longer than this value, in milliseconds. `0` = default (25000). |

### SetStereoscopicRendering

```csharp
public void SetStereoscopicRendering(int playerIndex, HISPlayerStereoMode stereoMode, bool overrideRect, Rect srcRectLeft, Rect srcRectRight, Rect destRectLeft, Rect destRectRight);
```

Sets stereoscopic rendering for a stream that uses a RenderTexture, a Material or a RawImage.

> **Note:** This is an **old API**. For **ExternalSurface**, use `XRLayerProperties.stereoMode`.

### SetTargetBufferSize

```csharp
protected void SetTargetBufferSize(int targetBufferSize);
```

Sets the target buffer size in bytes. A value of `0` or less restores the default size.

> **Platform:** Android only.
>
> **Order:** Call it **before** [SetUpPlayer](#setupplayer).

**Parameters**

| Name | Description |
|---|---|
| `targetBufferSize` | The target buffer size, in bytes. |

### SetUpPlayer

```csharp
protected void SetUpPlayer();
```

Initializes the player video stream system internally. **Call it before anything else.**

### SetVolume

```csharp
protected void SetVolume(int playerIndex, float volume);
```

Sets the volume of the stream.

**Parameters**

| Name | Description |
|---|---|
| `volume` | A value from `0.0f` to `1.0f`. |

> **Note:** When **UnityAudio** is true, **SetVolume** does not work. Change the volume of the Unity AudioSource instead.

### Stop

```csharp
protected void Stop(int playerIndex);
```

Stops the stream.

### SynchronizeMultiStreams

```csharp
protected void SynchronizeMultiStreams(int primaryPlayerIndex, int secondaryPlayerIndex, long offsetMs = 0);
```

Makes the secondary stream follow the primary stream. The secondary stream seeks to the current time of the primary stream plus the offset. You can call it after **SetUpPlayer**.

**Parameters**

| Name | Description |
|---|---|
| `primaryPlayerIndex` | Index of the main stream. |
| `secondaryPlayerIndex` | Index of the stream that follows the main stream. |
| `offsetMs` | Optional. The time offset of the secondary stream, in milliseconds. `0` (default): both streams play the same timestamp. **Positive**: the secondary stream plays from a point ahead of the main stream. **Negative**: from a point behind. |
## Types and enums

### Structs and classes

#### HISPlayerEventInfo

The information of an event (a struct).

| Member | Type | Description |
|---|---|---|
| `eventType` | `HISPlayerEvent` | The event. |
| `playerIndex` | `int` | The player where the event happened. |
| `param1` .. `param4` | `float` | Values that depend on the event. `-1` if the event gives no value. See the [Events](#events) table. |
| `stringInfo` | `string` | Log information about the event. |

#### HISPlayerErrorInfo

The information of an error (a struct).

| Member | Type | Description |
|---|---|---|
| `errorType` | `HISPlayerError` | The error. |
| `playerIndex` | `int` | The player where the error happened. |
| `param1` | `float` | A value that depends on the error. `-1` if there is none. |
| `stringInfo` | `string` | Log information about the error. |

#### HISPlayerTrack

A video track (a struct). Returned by **GetTracks**.

| Member | Type | Description |
|---|---|---|
| `id` | `string` | ID of the track. |
| `bitrate` | `int` | Bitrate, in bits per second. |
| `width` | `int` | Width. |
| `height` | `int` | Height. |
| `framerate` | `float` | Frames per second. |

#### HISPlayerAudioTrack and HISPlayerCaptionTrack

Structs returned by **GetAudioTrackList** and **GetCaptionTrackList**.

| Member | Type | Description |
|---|---|---|
| `id` | `string` | ID of the audio track or the caption. |
| `language` | `string` | Language of the audio track or the caption. |

#### HISPlayerCaptionElement

The text of a caption (a struct). Received by **EventTextRender**.

| Member | Type | Description |
|---|---|---|
| `playerIndex` | `int` | The player where the event happened. |
| `caption` | `string` | The next generated caption text. |
| `position` | `float` | Horizontal position of the text (left-right axis), as a fraction from 0.0 to 1.0 of the display. |
| `alignment` | `HISPlayerCaptionAlignment` | How the text is aligned in the cue box: `LEFT`, `RIGHT` or `CENTER`. |
| `line` | `float` | Vertical position of the text cue box, as a fraction from 0.0 to 1.0. |

#### VideoSourceOptions

Optional values for **AddVideoContent** and **ChangeVideoContent** (a struct).

| Member | Type | Description |
|---|---|---|
| `ExternalSubtitles` | `ExternalSubtitleList` | The external subtitles of the URL. Each subtitle becomes a caption track with its language (see **GetCaptionTrackList**, **SelectCaptionTrack**). Android only. |
| `HTTPHeadersList` | `HTTPHeaderList` | The custom HTTP headers to send with the requests for the URL. |
| `keyServerURI` | `string` | The DRM license server of the URL. |
| `tokenKey` | `string` | The key of the DRM token of the URL. |
| `tokenValue` | `string` | The value of the DRM token. |
| `mimeType` | `HISPlayerMimeTypes` | The MIME type to use. |
| `startingBitrate` | `int` | Initial bitrate in bits per second, for **ChangeVideoContent**. Only a value greater than 0 is applied, and then the player is recreated. Default: `0` (not used). Android only. |

#### DRM_Token

The DRM token of a URL (a struct).

| Member | Type | Description |
|---|---|---|
| `tokenKey` | `string` | The key of the token. |
| `tokenValue` | `string` | The value of the token. |

> Keep the strings that you do not use empty: `new DRM_Token("", "")`. Do not leave them `null` (`new DRM_Token()`): the SDK then fails to add the content and sends no Unity event.

#### ExternalSubtitle and ExternalSubtitleList

`ExternalSubtitle` is one subtitle file. `ExternalSubtitleList` holds the subtitles of one URL.

| `ExternalSubtitle` member | Type | Description |
|---|---|---|
| `url` | `string` | URL of the subtitle file. WebVTT and SRT are supported: a path that ends in `.srt` is read as SRT, any other as WebVTT. |
| `language` | `string` | Language as an ISO 639-1 code, for example `"en"` or `"es"`. **Required.** Each subtitle of the same URL needs a different language, because caption tracks are selected by language. This is the language that **GetCaptionTrackList** reports. |

| `ExternalSubtitleList` member | Description |
|---|---|
| `List<ExternalSubtitle> subtitles` | The subtitles. |
| `int Count` *(read-only)* | Number of subtitles. |
| `void Add(string url, string language)` | Adds a subtitle. |
| `void Add(ExternalSubtitle subtitle)` | Adds an existing `ExternalSubtitle`. |
| `bool Remove(ExternalSubtitle subtitle)` | Removes a subtitle. Returns true if it was removed. |
| `void Clear()` | Removes all subtitles. |

#### HTTPHeader and HTTPHeaderList

`HTTPHeader` is one custom HTTP header. `HTTPHeaderList` holds the headers of one URL. See [Custom HTTP Headers](/custom-http-headers.md).

| `HTTPHeader` member | Type | Description |
|---|---|---|
| `key` | `string` | Key of the header. |
| `value` | `string` | Value of the header. |

| `HTTPHeaderList` member | Description |
|---|---|
| `List<HTTPHeader> headers` | The headers. |
| `int Count` *(read-only)* | Number of headers. |
| `void Add(string key, string value)` | Adds a header. |
| `void Add(HTTPHeader header)` | Adds an existing `HTTPHeader`. |
| `bool Remove(string key)` | Removes the first header with this key. Returns true if one was removed. |
| `bool Remove(HTTPHeader header)` | Removes a header. Returns true if it was removed. |
| `void Clear()` | Removes all headers. |
| `bool Contains(string key)` | True if a header with this key exists. |
| `string Get(string key)` | The value of the header with this key, or `null` if there is none. |

### Enums

#### HISPlayerRenderMode

| Value | Description |
|---|---|
| `RenderTexture` | Render to a RenderTexture. |
| `Material` | Render to a Material. |
| `RawImage` | Render to a RawImage. |
| `ExternalSurface` | Render with XR Video Layers (recommended on XR headsets). |
| `NONE` | No render mode. |

See [Render Modes](/rendermodes.md).

#### HISPlayerXRLayerProjection

| Value | Use it for |
|---|---|
| `Quad` | Flat (rectilinear) video. |
| `Equirect360` | 360° video. |
| `Equirect180` | 180° video. |

#### HISPlayerStereoMode

| Value | Description |
|---|---|
| `None` | Mono video. |
| `LeftRight` | Side-by-side stereo video. |
| `TopBottom` | Top-and-bottom stereo video. |

#### HISPlayerMimeTypes

| Value | Description |
|---|---|
| `URL_EXTENSION` | The MIME type comes from the URL extension. |
| `HLS` | Uses `application/x-mpegURL`. |
| `DASH` | Uses `application/dash+xml`. Not supported on iOS and macOS. |

#### HISPlayerCaptionAlignment

`LEFT`, `RIGHT`, `CENTER`.

#### HISPlayerError

The `errorType` of **HISPlayerErrorInfo**. All errors arrive in **ErrorInfo**. See [Errors](#errors).

| Value | Number | Own function |
|---|---|---|
| `HISPLAYER_ERROR_LICENSE_EXPIRED` | 0 | |
| `HISPLAYER_ERROR_NOT_VALID_APPID` | 1 | |
| `HISPLAYER_ERROR_GENERAL_LICENSE_ERROR` | 2 | |
| `HISPLAYER_ERROR_ANDROID_API_NOT_SUPPORTED` | 3 | |
| `HISPLAYER_ERROR_IOS_API_NOT_REGISTERED` | 4 | |
| `HISPLAYER_ERROR_LICENSE_DISABLED` | 5 | |
| `HISPLAYER_ERROR_BAD_REQUEST_MALFORMED` | 6 | |
| `HISPLAYER_ERROR_NOT_VALID_DEVICE` | 8 | |
| `HISPLAYER_ERROR_NETWORK_FAILED` | 11 | `ErrorNetworkFailed` |
| `HISPLAYER_ERROR_IMPRESSIONS_LIMIT_REACHED` | 12 | |
| `HISPLAYER_ERROR_PLAYBACK_DURATION_LIMIT_REACHED` | 13 | |
| `HISPLAYER_ERROR_PLATFORM_NOT_REGISTERED` | 18 | |
| `HISPLAYER_ERROR_LICENSE_SERVICE_ERROR` | 19 | |

#### LogLevel

Used by **SetLogLevel**.

| Value | Level | Shows |
|---|---|---|
| `DEBUG` | 0 | Messages for debugging and troubleshooting. Normally only during development. |
| `INFO` | 1 | General information about the execution. |
| `WARNING` | 2 | Possible problems that may need attention. |
| `ERROR` | 3 | Critical errors that may stop the application from working. |
| `NONE` | 4 | No log messages. |

#### HISPlayerAmbisonicAudio

Used by **StreamProperties**. See [Ambisonic](/ambisonic.md).

| Value | Description |
|---|---|
| `NONE` | No ambisonic audio. |
| `AMBIX_4Channels` | First order ambiX, 4 channels. |
| `AMBIX_4Channels_2HeadLockedChannels` | First order ambiX, 4 channels, plus 2 head-locked channels. |
| `AMBIX_9Channels` | Second order ambiX, 9 channels. |
| `AMBIX_9Channels_2HeadLockedChannels` | Second order ambiX, 9 channels, plus 2 head-locked channels. |
| `AMBIX_16Channels` | Third order ambiX, 16 channels. |
| `AMBIX_16Channels_2HeadLockedChannels` | Third order ambiX, 16 channels, plus 2 head-locked channels. |
| `TBE_4Channels` | Hybrid TBE, 4 channels. |
| `TBE_4Channels_2HeadLockedChannels` | Hybrid TBE, 4 channels, plus 2 head-locked stereo channels. |
| `TBE_6Channels` | Hybrid TBE, 6 channels. |
| `TBE_6Channels_2HeadLockedChannels` | Hybrid TBE, 6 channels, plus 2 head-locked stereo channels. |
| `TBE_8Channels` | Hybrid TBE, 8 channels. |
| `TBE_8Channels_2HeadLockedChannels` | Hybrid TBE, 8 channels, plus 2 head-locked stereo channels. |

#### HISPlayerEvent

The `eventType` of **HISPlayerEventInfo**. Each event and its function are in the [Events](#events) table.

---

<br>

# HISPlayerDownloadManager API

**Package:** `HISPlayerAPI` (SDK package `com.hisplayer.hisplayersdk`)

```csharp
public class HISPlayerDownloadManager : MonoBehaviour
```

**HISPlayerDownloadManager** is a `MonoBehaviour` (a `partial class`) that manages the offline download of streams. You can download:

* adaptive streams (HLS/DASH),
* DRM-protected adaptive streams, with a persistable offline license,
* progressive files (for example MP4).

You can then read the state, remove, or synchronize the downloads with the files on the disk. See [Download Content](/download_content.md).

**How to use it**

1. Create a script that **inherits from `HISPlayerDownloadManager`**.
2. Set the **`licenseKey`**.
3. Call **`SetUpDownloader()`** before any other download function.
4. The functions are `protected`: to call them from a Unity button, make a `public` function in your script.

The **url** is the **identifier** of a download in every function. Use exactly the same string in all calls.

## Downloader fields

| Field | Type | Description |
|---|---|---|
| `licenseKey` | `string` | Your license key. It is used to set up the downloader. |

## Downloader summary

### Method summary

| Return type | Method |
|---|---|
| `protected void` | [**SetUpDownloader**](#setupdownloader)()<br>Initializes the downloader. |
| `protected void` | [**DownloadAdaptiveStream**](#downloadadaptivestream)(`string url, string mimeType = "", string audioLanguages = "ALL", string subtitleLanguages = "ALL", int maxWidth = 0, int maxHeight = 0`)<br>Downloads an adaptive stream (HLS/DASH). |
| `protected void` | [**DownloadAdaptiveStreamWithDRM**](#downloadadaptivestreamwithdrm)(`string url, string keyServerURI, string tokenKey = "", string tokenValue = "", bool useDRML1 = false, string mimeType = "", string audioLanguages = "ALL", string subtitleLanguages = "ALL", int maxWidth = 0, int maxHeight = 0`)<br>Downloads a DRM-protected adaptive stream. |
| `protected void` | [**DownloadProgressive**](#downloadprogressive)(`string url`)<br>Downloads a progressive file. |
| `protected HISPlayerDownloadState` | [**GetDownloadState**](#getdownloadstate)(`string url`)<br>Gets the state of a download. |
| `protected float` | [**GetDownloadPercent**](#getdownloadpercent)(`string url`)<br>Gets the progress of a download. |
| `protected string[]` | [**GetCompletedDownloadIds**](#getcompleteddownloadids)()<br>Gets the completed downloads. |
| `protected void` | [**RemoveDownload**](#removedownload)(`string url`)<br>Deletes one download. |
| `protected void` | [**ClearAllDownloads**](#clearalldownloads)()<br>Deletes all downloads. |
| `protected string[]` | [**SyncDownloads**](#syncdownloads)()<br>Syncs the database with the disk. |

## Downloader methods

The methods are in alphabetical order. In every method, `playerIndex` is the index of the stream in **Multi Stream Properties** (see [How to use the API](#how-to-use-the-api)).

### ClearAllDownloads

```csharp
protected void ClearAllDownloads();
```

Deletes every download and resets the download database.

### DownloadAdaptiveStream

```csharp
protected void DownloadAdaptiveStream(string url, string mimeType = "", string audioLanguages = "ALL", string subtitleLanguages = "ALL", int maxWidth = 0, int maxHeight = 0);
```

Downloads an adaptive stream (HLS/DASH) for offline playback. The `url` is also the identifier that the other download functions use, so pass the same string in all calls.

**Parameters**

| Name | Description |
|---|---|
| `url` | The URL of the content. It is also the identifier of the download. |
| `mimeType` | Optional. If empty, the MIME type comes from the URL. |
| `audioLanguages` | A comma-separated list of language tags, or `"ALL"` (default) to download every audio language. |
| `subtitleLanguages` | A comma-separated list of language tags, or `"ALL"` (default) to download every subtitle language. |
| `maxWidth, maxHeight` | Limit the resolution of the downloaded video. `0` or less selects the highest one. |

### DownloadAdaptiveStreamWithDRM

```csharp
protected void DownloadAdaptiveStreamWithDRM(string url, string keyServerURI, string tokenKey = "", string tokenValue = "", bool useDRML1 = false, string mimeType = "", string audioLanguages = "ALL", string subtitleLanguages = "ALL", int maxWidth = 0, int maxHeight = 0);
```

Downloads a DRM-protected adaptive stream together with a persistable offline license, so offline playback does not need a license server. The `url` is also the identifier of the download, as in **DownloadAdaptiveStream**.

* The security level is stored with the download. Offline playback uses it automatically, whatever the playback settings.
* Content downloaded with **L1** plays offline only in the **External Surface** render mode.
* Content downloaded with **L3** plays offline in every render mode, including **External Surface**.
* If you download the same `url` again, the new download replaces the old one, with its offline license and security level.

**Parameters**

| Name | Description |
|---|---|
| `url` | The URL of the content. It is also the identifier of the download. |
| `keyServerURI` | The DRM license server of the URL. |
| `tokenKey, tokenValue` | Optional. The token for the license server. |
| `useDRML1` | The Widevine security level of the offline license: `true` for **L1**, `false` (default) for **L3**. |
| `mimeType, audioLanguages, subtitleLanguages, maxWidth, maxHeight` | The same as in **DownloadAdaptiveStream**. |

### DownloadProgressive

```csharp
protected void DownloadProgressive(string url);
```

Downloads a progressive file (for example MP4) for offline playback.

**Parameters**

| Name | Description |
|---|---|
| `url` | The URL of the file. It is also the identifier of the download. |

### GetCompletedDownloadIds

```csharp
protected string[] GetCompletedDownloadIds();
```

Gets the identifiers (URLs) of the completed downloads.

**Returns:** The identifiers. `null` if the downloader was not created.

### GetDownloadPercent

```csharp
protected float GetDownloadPercent(string url);
```

Gets the progress of a download.

**Parameters**

| Name | Description |
|---|---|
| `url` | The identifier of the download. |

**Returns:** The progress, from `0` to `100`. `-1` if the progress is unknown (for example, the downloader was not created).

### GetDownloadState

```csharp
protected HISPlayerDownloadState GetDownloadState(string url);
```

Gets the state of a download.

**Parameters**

| Name | Description |
|---|---|
| `url` | The identifier of the download. |

**Returns:** A [HISPlayerDownloadState](#hisplayerdownloadstate) value. `NOT_FOUND` if the downloader was not created or the URL has no download record.

### RemoveDownload

```csharp
protected void RemoveDownload(string url);
```

Deletes one download. If it has an offline DRM license, the license is released first.

**Parameters**

| Name | Description |
|---|---|
| `url` | The identifier of the download. |

### SetUpDownloader

```csharp
protected void SetUpDownloader();
```

Initializes the video stream downloader. **Call it before any other download function.**

### SyncDownloads

```csharp
protected string[] SyncDownloads();
```

Compares the download database with the files on the disk and removes the records whose files are missing.

**Returns:** The identifiers that it removed. `null` if the downloader was not created.
## Download enums

### HISPlayerDownloadState

The value that **GetDownloadState** returns.

| Value | Number |
|---|---|
| `QUEUED` | 0 |
| `STOPPED` | 1 |
| `DOWNLOADING` | 2 |
| `COMPLETED` | 3 |
| `FAILED` | 4 |
| `REMOVING` | 5 |
| `RESTARTING` | 7 |
| `NOT_FOUND` | -1 |
