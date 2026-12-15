# HISPlayer API

## Public API
The following public APIs are provided by **HISPlayerManager**:

* **public string licenseKey**: License key for making the SDK works. License key is not required for Unity Editor usage.

* **public List <StreamProperties> multiStreamProperties**: List of properties for multi stream. Please, don't modify this list directly, use the **AddStream** or **RemoveStream** functions instead.
  
* **public class StreamProperties**:
    * **public StreamProperties(bool isLoopPlaybackEnabled = true, bool isAutoTransitionEnabled = false, bool isUnityAudioEnabled = false, HISPlayerAmbisonicAudio ambisonic = HISPlayerAmbisonicAudio.NONE)**: Constructor of the class. The received parameters will set the value of **LoopPlayback**, **AutoTransition**, **UnityAudio** and **AmbisonicAudio** properties respectively. 
    * **public HISPlayerRenderMode renderMode**: Type of texture for rendering. **HISPlayerRenderMode.NONE** by default.
    * **public Material material**: Reference to the Unity Material.
    * **public RawImage rawImage**: Reference to the Unity Raw Image.
    * **public RenderTexture renderTexture**: Reference to the Unity Render Texture.
    * **public IntPtr externalSurface**: Reference to the external surface object.
    * **public XRLayerProperties xrLayer**: Property for **ExternalSurface** render mode on an XR device when OpenXR composition layer is used to render the video.
    * **public List \<string\> url**: List of the URLs for the stream.
    * **public List \<HISPlayerMimeTypes\> urlMimeTypes**: List of the HISPlayerMimeTypes attached to each URL from the url list.
    * **public List \<ExternalSubtitleList\> ExternalSubtitles (Read-only)**: List of the external subtitles attached to each URL from the url list, one **ExternalSubtitleList** per URL. Each subtitle is added as a caption track with its language: it appears in **GetCaptionTrackList** and can be selected with **SelectCaptionTrack**. Only supported on Android. The property has no setter: add to the returned list instead of assigning a new list.
    * **public bool autoPlay**: If true, the players will start playing automatically after set-up.
    * **public bool EnableRendering**: Determines if the stream will be rendered or not. The value can change in every moment for toggling between render or non-render mode. If true, the player will be rendered. It only can change in runtime.
    * **public bool FlipTextureVertically**: Flip the texture of the stream vertically. This applies for Material, RenderTexture and RawImage. This value should be called before **SetUpPlayer**  or **AddStream** functions. Only supported on Android.
    * **public bool LoopPlayback (Read-only)**: Loop the current playback. It's true by default. To modify this value, please, use the Editor or the constructor **StreamProperties(isLoopPlaybackEnabled, isAutoTransitionEnabled, isUnityAudioEnabled, ambisonic)**.
    * **public bool AutoTransition (Read-only)**: Change the playback to the next video in the playlist. This action won't have effect when loopPlayback is true. It's false by default. To modify this value, please use the Editor or the constructor **StreamProperties(isLoopPlaybackEnabled, isAutoTransitionEnabled, isUnityAudioEnabled, ambisonic)**.
    * **public bool UnityAudio (Read-only)**: Retrieves the audio data that can be connected to Unity AudioSource through OnAudioFilterRead() instead of direct device speaker output. Calling SetVolume API to control the audio volume will not work, please control the corresponding Unity Audio Source volume instead. It's false by default. To modify this value, please use the Editor or the constructor **StreamProperties(isLoopPlaybackEnabled, isAutoTransitionEnabled, isUnityAudioEnabled, ambisonic)**.
    * **public HISPlayerAmbisonicAudio AmbisonicAudio (Read-only)**: Ambisonics audio supporting ambiX format from first order to 3rd order, and TBE format. Enabling Ambisonic will disable Unity Audio. It's set to None or disabled by default. To modify this value, please use the Editor.
    * **public List \<string\> keyServerURI**: List of the DRM license key for each URL.
    * **public List \<DRM_Token\> DRMTokens**: List of the DRM tokens for each URL.   
    * **public List \<HTTPHeaderList\> CustomHTTPHeaders (Read-only)**: List of the custom HTTP headers attached to each URL from the url list, one **HTTPHeaderList** per URL. See [Custom HTTP Headers](/custom-http-headers.md) for more details. The property has no setter: add to the returned list instead of assigning a new list.
    * **public bool EnableCustomHTTPHeaders (Read-only)**: True if custom HTTP headers are enabled for this stream. It is set in the Editor.
    * **public void SynchronizeCustomHTTPHeaders()**: Updates the internal custom HTTP header data after the **CustomHTTPHeaders** list was changed.
    * **public bool enableDRM**: Enables DRM for this stream. Set it to true before using the DRM overloads of **AddVideoContent** and **ChangeVideoContent**.
    * **public List \<AdsProperties\> adsProperties**: Properties for advertisements (not used on XR headsets).
    * **public int startingBitrate**: Initial bitrate in bps: the first track is chosen with a bitrate up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). It is shown in the Inspector as **Initial Bitrate (Android, bps)**. Android only.
    * **public int manifestTimeout**: Timeout of the manifest request.
    * **public int segmentsTimeout**: Timeout of the segment requests.
    * **public StreamProperties()**: Constructor without parameters. The default values are the same as the ones of the constructor above.

* **public struct DRM_Token**: Information for the DRM token:
    * **public string tokenKey**: Key of the token associated with the URL.
    * **public string tokenValue**: Value of the token associated with the key.

* **public enum HISPlayerRenderMode**: Type of texture for rendering:
    * **RenderTexture**
    * **Material**
    * **RawImage**
    * **NONE**
    * **ExternalSurface**

* **public class XRLayerProperties**: Property for **ExternalSurface** render mode on an XR device when OpenXR composition layer is used to render the video:
    * **public GameObject videoScreen**: Attach the Unity GameObject (an empty one is enough) where video will be rendered. Its Transform sets the position, rotation and scale of the video (Platforms: Android OpenXR).
    * **public int order**: Order of the rendered video relative to the whole Unity scene: 1 or higher will render the video over everything the camera renders. -1 or lower will render the video behind everything. Never put 0 which is the order of Unity's own Default Scene Layer. Set unique value across multiple streams to avoid multiple video rendering order conflict. Stereo layer takes two orders - this one and the next. (Platforms: Android OpenXR)
    * **public HISPlayerXRLayerProjection projection**: Select the projection type. Quad is a flat/rectilinear screen placed by the VideoScreen above. Equirect360 and Equirect180 wrap it around the viewer for 360/180° video. (Platforms: Android OpenXR)
    * **public HISPlayerStereoMode stereoMode**: Select stereoscopic mode. None for Monoscopic video. Left Right or Top Bottom for stereoscopic video. A stereo layer occupies two composition orders - the one above and the next one up. (Platforms: Android OpenXR)
    * **public bool matchVideoAspect**: Match the render surface quad to the video's aspect ratio. For example a 21:9 film is not stretched to fill a 16:9 quad. The quad never grows past the VideoScreen's scale. For Quad projection only. (Platforms: Android OpenXR)
    * **public float radius**: Radius in metres of the equirect sphere. 0 is default for 360 video to make it infinite. For Equirect360 and Equirect180 projection only. (Platforms: Android OpenXR)   

* **public enum HISPlayerXRLayerProjection**: Type of layer projection for external surface rendering:
    * **Quad**: Use this for flat/rectilinear video.
    * **Equirect360**: Use this for 360° video.
    * **Equirect180**: Use this for 180° video

* **public enum HISPlayerStereoMode**: Type of stereoscopic mode for external surface rendering:
    * **None**
    * **LeftRight**
    * **TopBottom**

* **public enum HISPlayerMimeTypes**: The list of the supported MIME Types:
   * **URL_EXTENSION**: The MIME type will be extracted from the URL extension
   * **HLS**: The "application/x-mpegURL" MIME type will be used
   * **DASH**: The "application/dash+xml" MIME type will be used. Not supported for iOS and macOS      

* **public enum HISPlayerEvent**: The list of events provided by HISPlayer SDK. The events can be used with the virtual functions in the next section:
    * **HISPLAYER_EVENT_PLAYBACK_READY**
    * **HISPLAYER_EVENT_PLAYLIST_CHANGE**
    * **HISPLAYER_EVENT_VIDEO_SIZE_CHANGE**
    * **HISPLAYER_EVENT_PLAYBACK_PLAY**
    * **HISPLAYER_EVENT_PLAYBACK_PAUSE**
    * **HISPLAYER_EVENT_PLAYBACK_STOP**
    * **HISPLAYER_EVENT_PLAYBACK_SEEK**
    * **HISPLAYER_EVENT_VOLUME_CHANGE**
    * **HISPLAYER_EVENT_END_OF_PLAYLIST**
    * **HISPLAYER_EVENT_ON_TRACK_CHANGE**
    * **HISPLAYER_EVENT_VIDEO_TRACK_CHANGE**
    * **HISPLAYER_EVENT_ON_STREAM_RELEASE**
    * **HISPLAYER_EVENT_TEXT_RENDER**
    * **HISPLAYER_EVENT_AUTO_TRANSITION**
    * **HISPLAYER_EVENT_PLAYBACK_BUFFERING**
    * **HISPLAYER_EVENT_NETWORK_CONNECTED**
    * **HISPLAYER_EVENT_END_OF_CONTENT**
    * **HISPLAYER_EVENT_TIMELINE_UPDATED**
    * **HISPLAYER_EVENT_AD_BLOCK_STARTED** (not used on XR headsets)
    * **HISPLAYER_EVENT_AD_BLOCK_END** (not used on XR headsets)
    * **HISPLAYER_EVENT_AD_STARTED** (not used on XR headsets)
    * **HISPLAYER_EVENT_AD_STOPPED** (not used on XR headsets)
    * **HISPLAYER_EVENT_AD_PODS_INFO** (not used on XR headsets)
    * **HISPLAYER_EVENT_ID3_METADATA** (not used on XR headsets)

* **public enum HISPlayerError**: The list of errors provided by HISPlayer SDK. The errors can be used with the virtual functions in the next section:
   * **HISPLAYER_ERROR_LICENSE_EXPIRED** = 0 (no function on this)
   * **HISPLAYER_ERROR_NOT_VALID_APPID** = 1 (no function on this)
   * **HISPLAYER_ERROR_GENERAL_LICENSE_ERROR** = 2 (no function on this)
   * **HISPLAYER_ERROR_ANDROID_API_NOT_SUPPORTED** = 3 (no function on this)
   * **HISPLAYER_ERROR_IOS_API_NOT_REGISTERED** = 4 (no function on this)
   * **HISPLAYER_ERROR_LICENSE_DISABLED** = 5 (no function on this)
   * **HISPLAYER_ERROR_BAD_REQUEST_MALFORMED** = 6 (no function on this)
   * **HISPLAYER_ERROR_NOT_VALID_DEVICE** = 8 (no function on this)
   * **HISPLAYER_ERROR_IMPRESSIONS_LIMIT_REACHED** = 12 (no function on this)
   * **HISPLAYER_ERROR_PLAYBACK_DURATION_LIMIT_REACHED** = 13 (no function on this)
   * **HISPLAYER_ERROR_PLATFORM_NOT_REGISTERED** = 18 (no function on this)
   * **HISPLAYER_ERROR_LICENSE_SERVICE_ERROR** = 19 (no function on this)
   * **HISPLAYER_ERROR_NETWORK_FAILED** = 11

 * **public enum LogLevel**: The current logging level to filter which log messages are output.
   * **DEBUG** (Level 0): Logs messages useful for debugging and troubleshooting purposes, typically only visible during development.
   * **INFO** (Level 1): Provides general informational messages about the application’s execution.
   * **WARNING** (Level 2): Indicates potential issues or situations that may require attention.
   * **ERROR** (Level 3): Indicates critical errors that may prevent the application from functioning correctly.
   * **NONE** (Level 4): No log messages will appear.

 * **public enum HISPlayerAmbisonicAudio**: Type of ambisonics audio format:
   * **NONE**: No ambisonics audio
   * **AMBIX_4Channels**: 4 channels of first order ambiX
   * **AMBIX_4Channels_2HeadLockedChannels**: 4 channels of first order ambiX with 2 channels of head-locked audio
   * **AMBIX_9Channels**: 9 channels of second order ambiX
   * **AMBIX_9Channels_2HeadLockedChannels**: 9 channels of second order ambiX with 2 channels of head-locked audio
   * **AMBIX_16Channels**: 16 channels of third order ambiX
   * **AMBIX_16Channels_2HeadLockedChannels**: 16 channels of third order ambiX with 2 channels of head-locked audio
   * **TBE_4Channels**: 4 channels of hybrid TBE ambisonics
   * **TBE_4Channels_2HeadLockedChannels**: 4 channels of hybrid TBE ambisonics and 2 channels of head-locked stereo audio
   * **TBE_6Channels**: 6 channels of hybrid TBE ambisonics
   * **TBE_6Channels_2HeadLockedChannels**: 6 channels of hybrid TBE ambisonics and 2 channels of head-locked stereo audio
   * **TBE_8Channels**: 8 channels of hybrid TBE ambisonics
   * **TBE_8Channels_2HeadLockedChannels**: 8 channels of hybrid TBE ambisonics and 2 channels of head-locked stereo audio

* **public struct HISPlayerEventInfo**: The information of the triggered event.
   * **public HISPlayerEvent eventType**: The type of the event triggered.
   * **public int playerIndex**: The index of the player where the event is triggered.
   * **public float param1**: This will have different meanings depending on the event. If there is no information about the parameter, it will have the default value -1.
   * **public float param2**: This will have different meanings depending on the event. If there is no information about the parameter, it will have the default value -1.
   * **public float param3**: This will have different meanings depending on the event. If there is no information about the parameter, it will have the default value -1.
   * **public float param4**: This will have different meanings depending on the event. If there is no information about the parameter, it will have the default value -1.
   * **public string stringInfo**: Log information about the event.

* **public struct HISPlayerErrorInfo**: The information of the triggered error.
   * **public HISPlayerError errorType**: The type of the error triggered.
   * **public int playerIndex**: The index of the player where the error is triggered.
   * **public float param1**: This will have different meanings depending on the error. If there is no information about the parameter, it will have the default value -1.
   * **public string stringInfo**: Log information about the error.

* **public struct HISPlayerTrack**:
   * **public string id**: Id of the track.
   * **public int bitrate**: Bitrate of the track in bits per second.
   * **public int width**: Width of the track.
   * **public int height**: Height of the track.
   * **public float framerate**: Framerate of the track in frames per second.

* **public struct HISPlayerAudioTrack**:
   * **public string id**: ID of the audio track.
   * **public string language**: Language of the audio.

* **public struct HISPlayerCaptionTrack**:
   * **public string id**: ID of the caption.
   * **public string language**: Language of the caption.
 
* **public enum HISPlayerCaptionAlignment**:
   * **LEFT**
   * **RIGHT**
   * **CENTER**
 
* **public struct HISPlayerCaptionElement**: The information of the triggered event turns into caption’s format.
   * **public int playerIndex**: The index of the player where the event is triggered.
   * **public string caption**: The next generated caption text.
   * **public float position**: The horizontal position of the text along the inline (left-right) axis, as a 0.0–1.0 fraction of the display.
   * **public HISPlayerCaptionAlignment alignment**: The information of how text is aligned within the cue box (left, right, center)
   * **public float line**: The vertical position of the text cue box, interpreted as either a 0.0–1.0 fraction.
 
* **public struct VideoSourceOptions**: The information of optional parameters for **AddVideoContent** and **ChangeVideoContent** APIs.
   * **public ExternalSubtitleList ExternalSubtitles**: The external subtitles of the URL. Each subtitle is added as a caption track with its language: it appears in **GetCaptionTrackList** and can be selected with **SelectCaptionTrack**. Only supported on Android.
   * **public HTTPHeaderList HTTPHeadersList**: The custom HTTP headers to be sent with the requests for the URL.
   * **public string keyServerURI**: The DRM license key for each URL.
   * **public string tokenKey**: The key of the token associated with the URL.
   * **public string tokenValue**: The value of the token associated with the key.
   * **public HISPlayerMimeTypes mimeType**: The MIME type to be used.
   * **public int startingBitrate**: Initial bitrate in bps, used by **ChangeVideoContent**. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). Android only.

* **public class ExternalSubtitle**: Information for an external subtitle file:
    * **public string url**: URL of the subtitle file. WebVTT and SRT formats are supported. Files whose path ends in **.srt** are read as SRT, any other as WebVTT.
    * **public string language**: Language of the subtitle as an ISO 639-1 code, e.g. "en" or "es". This is the language reported by **GetCaptionTrackList**. It is required, and each subtitle of the same URL must have a different language, since caption tracks are selected by language.

* **public class ExternalSubtitleList**: Wrapper class for the list of external subtitles of a URL.
    * **public List \<ExternalSubtitle\> subtitles**: List of external subtitles.
    * **public int Count (Read-only)**: Number of external subtitles.
    * **public void Add(string url, string language)**: Adds a new external subtitle given a **url** and a **language**.
    * **public void Add(ExternalSubtitle subtitle)**: Adds an existing **ExternalSubtitle**.
    * **public bool Remove(ExternalSubtitle subtitle)**: Removes a specific **ExternalSubtitle**. Returns true if the subtitle was removed.
    * **public void Clear()**: Removes all external subtitles.

* **public class HTTPHeader**: Information for a custom HTTP header:
    * **public string key**: Key of the HTTP header.
    * **public string value**: Value of the HTTP header.

* **public class HTTPHeaderList**: Wrapper class for a list of custom HTTP headers.
    * **public List \<HTTPHeader\> headers**: List of HTTP headers.
    * **public int Count (Read-only)**: Number of HTTP headers.
    * **public void Add(string key, string value)**: Adds a new HTTP header given a **key** and a **value**.
    * **public void Add(HTTPHeader header)**: Adds an existing **HTTPHeader**.
    * **public bool Remove(string key)**: Removes the first header matching the given **key**. Returns true if a header was removed.
    * **public bool Remove(HTTPHeader header)**: Removes a specific **HTTPHeader**. Returns true if the header was removed.
    * **public void Clear()**: Removes all HTTP headers.
    * **public bool Contains(string key)**: Returns true if a header with the given **key** exists.
    * **public string Get(string key)**: Returns the value of the header matching the given **key**, or null if it does not exist.

## Functions
The following functions are provided by **HISPlayerManager**. Most of them are `protected`, so it’s necessary to create a custom script which inherits from **HISPlayerManager**. A function that is `public` can also be called from other scripts: FillAudioData, GetAudioCount, GetAudioData, GetAudioID, GetAudioLanguage, GetAudioSessionId, GetAudioTrackList, SelectAudioTrack, GetCaptionID, GetCaptionLanguage, GetCaptionsCount, GetCaptionTrackList, SelectCaptionTrack, GetAvailableCodecs, GetWidevineSecurityLevel, SetLogLevel, SetExternalSurface, ReleaseExternalSurface, EnableSurfaceCopy, DisableSurfaceCopy and SetStereoscopicRendering.

### Virtual functions - These functions can be overridden

#### protected virtual void Awake()
MonoBehaviour function which will be called from the beginning of the scene. It can be overridden but to make the system work it’s necessary to call **base.Awake()** into the overridden function.

#### protected virtual void EventPlaybackReady(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYBACK_READY** is triggered.
This event occurs when the current playback of a stream is ready to be used.
Calling functions such as GetTracks before this event is triggered will provide null information.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Number of tracks of the playback.</td>
  </tr>
</table>

#### protected virtual void EventPlaylistChange(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYLIST_CHANGE** is triggered.
This event occurs whenever the current playlist has been modified. It could happen when an URL has been  added or deleted.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Playlist length.</td>
  </tr>
</table>

#### protected virtual void EventVideoSizeChange(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_VIDEO_SIZE_CHANGE** is triggered.
This event occurs whenever the internal video size of the current track changes.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Width of the video.</td>
  </tr>
   <tr>
    <td>param2</td>
    <td>Height of the video.</td>
  </tr>
</table>

#### protected virtual void EventVideoTrackChange(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_VIDEO_TRACK_CHANGE** is triggered.
This event occurs whenever the video track that is playing changes, for example when ABR switches to another quality. Unlike **EventVideoSizeChange**, it is also triggered between tracks that have the same resolution. Android only.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Width of the video.</td>
  </tr>
   <tr>
    <td>param2</td>
    <td>Height of the video.</td>
  </tr>
   <tr>
    <td>param3</td>
    <td>Bitrate in bps (same value as <b>HISPlayerTrack.bitrate</b>). A float is exact up to 16,777,216: the exact value is in <b>stringInfo</b>.</td>
  </tr>
</table>

#### protected virtual void EventPlaybackPlay(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYBACK_PLAY** is triggered.
This event occurs whenever an internal playback has been played.

#### protected virtual void EventPlaybackPause(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYBACK_PAUSE** is triggered.
This event occurs whenever an internal playback has been paused.

#### protected virtual void EventPlaybackStop(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYBACK_STOP** is triggered.
This event occurs whenever an internal playback has been stopped.

#### protected virtual void EventPlaybackSeek(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYBACK_SEEK** is triggered.
This event occurs whenever an internal playback has been sought to a new time position.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Value of the old track position in milliseconds.</td>
  </tr>
   <tr>
    <td>param2</td>
    <td>Value of the new track position in milliseconds.</td>
  </tr>
</table>

#### protected virtual void EventVolumeChange(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_VOLUME_CHANGE** is triggered.
This event occurs whenever the volume has been modified.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>New value for the volume.</td>
  </tr>
</table>

#### protected virtual void EventEndOfPlaylist(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_END_OF_PLAYLIST** is triggered.
This event occurs whenever an internal playlist reaches the end of the list.

#### protected virtual void EventOnTrackChange(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_ON_TRACK_CHANGE** is triggered.
This event occurs whenever the tracks of the stream have changed. This event is not triggered by the ABR feature.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Number of video tracks available.</td>
  </tr>
   <tr>
    <td>param2</td>
    <td>Number of subtitles tracks available.</td>
  </tr>
   <tr>
    <td>param3</td>
    <td>Number of audio tracks available.</td>
  </tr>
</table>

#### protected virtual void EventOnStreamRelease(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_ON_STREAM_RELEASE** is triggered.
This event occurs whenever a player/stream has been released.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>param1</td>
    <td>Number of players after releasing.</td>
  </tr>
</table>

#### protected virtual void EventTextRender(HISPlayerCaptionElement subtitlesInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_TEXT_RENDER** is triggered.
This event occurs whenever a caption's text has been generated.

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>caption</td>
    <td>The next generated caption text.</td>
  </tr>
  <tr>
    <td>position</td>
    <td>The horizontal position of the text along the inline (left-right) axis, as a 0.0–1.0 fraction of the display.</td>
  </tr>
  <tr>
    <td>alignment</td>
    <td>The information of how text is aligned within the cue box (left, right, center).</td>
  </tr>
    <tr>
    <td>line</td>
    <td>The vertical position of the text cue box, interpreted as either a 0.0–1.0 fraction.</td>
  </tr>
</table>

#### protected virtual void EventAutoTransition(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_AUTO_TRANSITION** is triggered.
This event occurs when the playback has changed to the next video in the playlist automatically.

#### protected virtual void EventPlaybackBuffering(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_PLAYBACK_BUFFERING** is triggered.
This event occurs whenever an internal playback is buffering.

#### protected virtual void EventEndOfContent(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_END_OF_CONTENT** is triggered.
This event occurs whenever an internal playback reaches the end of the video content.

#### protected virtual void EventNetworkConnected(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_NETWORK_CONNECTED** is triggered.
This event occurs whenever the network has been reconnected.

#### protected virtual void EventTimelineUpdated(HISPlayerEventInfo eventInfo)
Override this method to add custom logic when **HISPlayerEvent.HISPLAYER_EVENT_TIMELINE_UPDATED** is triggered.
This event occurs whenever the timeline of the current video has been updated. In the case of live content this may happen every certain time during the playback. This may change the current video position value from GetVideoPosition().

#### protected virtual void ErrorInfo(HISPlayerErrorInfo errorInfo)
Override this method to add custom logic when an error callback is triggered. Please, refer to the **HISPlayerError** list.

#### protected virtual void ErrorNetworkFailed(HISPlayerErrorInfo errorInfo)
Override this method to add custom logic when **HISPlayerError.HISPLAYER_ERROR_NETWORK_FAILED** is triggered.
This error occurs when the Internet connection fails.

### Non-virtual functions 
These functions can’t be overridden. A function marked `public` in the list in the **Functions** section can be called from any script; the others can be used only inside the inherited script. If it’s needed to use some of these functions into the Unity scene, for example with buttons, it is needed to create a public function which connects the button with the API.

#### void SetUpPlayer()
Initialize the player video stream system internally. It is necessary to use this function before anything else.

#### void Release()
Free all resources internally. In the SDK v4.3.0 and below, it's necessary to call this function before changing between Unity scenes or before quitting the application. In the SDK v4.4.0 and above, the release is called automatically when changing scenes or quitting the application and it's not required to call this function. 

#### void ReleaseAsync(Action onReleased)
Free all resources internally, like **Release**, and call **onReleased** when the release is done. Use this function instead of **Release** right before changing the Unity scene, and load the next scene inside **onReleased**.

When the **External Surface** render mode is used, the video is shown with **XR Video Layers**, and the scene usually has other XR layers as well, such as the UI panel and the controller pointer. In that case this function first hides those layers and releases a few frames later. On some XR devices, such as Android XR, changing the scene while these layers are still shown can crash the application. If the scene has no such layers, the release happens immediately.
   * **onReleased**: Called once the release is done. It can be null.

Please, don't continue playing in the same scene after calling this function. The XR layers of the scene, such as the UI panel and the controller pointer, stay hidden. To release and play again in the same scene, use **Release** instead.

Usage example: 
```
ReleaseAsync(() => SceneManager.LoadScene("NextScene"));
```

#### void Play(int playerIndex)
Play a certain stream giving a **playerIndex**. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void Pause(int playerIndex)
Pause a certain stream giving a **playerIndex**. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void Stop(int playerIndex)
Stop a certain stream giving a **playerIndex**. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void Seek(int playerIndex, long milliseconds)
Seek a certain stream to a certain time giving a **playerIndex** and the time of the video to be sought in **milliseconds**. The stream is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. Note: in the SDK, this parameter is spelled **miliseconds** (one "l"), which matters only if you use a named argument.

#### void SeekToFrame(int playerIndex, long frameNumber)
Seek a certain stream to a certain frame giving a **playerIndex** and the frame number of the video to be sought. The stream is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SetVolume(int playerIndex, float volume)
Modify the volume of a certain stream giving a **playerIndex**. The **volume** of the track value ranges between 0.0f and 1.0f. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void AddStream(StreamProperties newStream)
Add a new stream to the list multiStreamProperties. The stream must be added using this function instead of changing the list manually.

#### void AddStream(StreamProperties newStream, out int streamIndex)
Add a new stream to the list multiStreamProperties. The stream must be added using this function instead of changing the list manually.
The **streamIndex** is the index of created new multiStreamProperties. This **playerIndex** value should be used when call other APIs like **RemoveStream(int playerIndex)**.

#### void AddVideoContent(int playerIndex, string url, HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION)
Add new content to a certain player. If the **enableDRM** variable is true, a video content with an empty license will be added. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The **url** is the link to the new video. Please, make sure the string is correct. This function supports local file paths. The parameter **mimeType** is optional and indicates which MIME type will be used for the new url.

#### void AddVideoContent(int playerIndex, string url, string keyServerUri,  string tokenKey = "", string tokenValue = "", HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION)
Add new content to a certain player and its respective key server uri and tokens if needed (tokenKey and tokenValue are optional parameters). The **enableDRM** variable must be true for using this function. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The **url** is the link to the new video. The **keyServerUri** is the license key associated with the URL. Please, make sure the string is correct. This function supports local file paths. The **mimeType** parameter is optional and indicates which MIME type will be used for the new url.

#### void AddVideoContent(int playerIndex, string url, VideoSourceOptions options = default)
Add new content to a certain player with **VideoSourceOptions** which contains optional parameters. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The **url** is the link to the new video. The **VideoSourceOptions** contains the following optional parameters:
   * **public ExternalSubtitleList ExternalSubtitles**: The external subtitles of the URL. Each subtitle is added as a caption track with its language: it appears in **GetCaptionTrackList** and can be selected with **SelectCaptionTrack**. Only supported on Android.
   * **public HTTPHeaderList HTTPHeadersList**: The custom HTTP headers to be sent with the requests for the URL.
   * **public string keyServerURI**: The DRM license key for each URL.
   * **public string tokenKey**: The key of the token associated with the URL.
   * **public string tokenValue**: The value of the token associated with the key.
   * **public HISPlayerMimeTypes mimeType**: The MIME type to be used.

Usage example: 
```csharp
ExternalSubtitleList subtitles = new ExternalSubtitleList();
subtitles.Add("https://.../subtitles_en.vtt", "en");
subtitles.Add("https://.../subtitles_es.srt", "es");

AddVideoContent(playerIndex, "https://...", new VideoSourceOptions { ExternalSubtitles = subtitles, keyServerURI = "https://..."})
```

#### void AddVideoContent(int playerIndex, string url, HTTPHeaderList httpHeaderList, HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION)
Add new content to a certain player including custom HTTP headers. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The **url** is the link to the new video. Please, make sure the string is correct. This function supports local file paths. The **httpHeaderList** contains the custom HTTP headers that will be attached to the requests for this content. The parameter **mimeType** is optional and indicates which MIME type will be used for the new url.

#### void ChangeVideoContent(int playerIndex, int urlIndex)
Change the video’s URL  of a certain player. The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The **urlIndex** is associated with the index of the element in the list of URLs.

#### void ChangeVideoContent(int playerIndex, string url)
Change the video’s URL of a certain player given a new URL. The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The parameter **url** is the link to the new video. Please, make sure the new URL is correctly written. This function supports local file paths. This function will replace the Playlist with the new URL.

#### void ChangeVideoContent(int playerIndex, string url, HISPlayerMimeTypes mimeType, int startingBitrate = 0)
Change the video’s URL of a certain player given a new URL. The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The parameter **url** is the link to the new video. Please, make sure the new URL is correctly written. This function supports local file paths. This function will replace the Playlist with the new URL. The **mimeType** indicates which MIME type will be used for the new url. The optional **startingBitrate** is the initial bitrate in bps: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). Android only.

#### void ChangeVideoContent(int playerIndex, string url, HISPlayerMimeTypes mimeType, ExternalSubtitleList extSubtitles, int startingBitrate = 0)
Change the video’s URL of a certain player given a new URL, with external subtitles and an optional initial bitrate. With **startingBitrate** = 0 it works like the overload with a **mimeType**. The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**. The **extSubtitles** are the external subtitles of the URL (null for none). This function will replace the Playlist with the new URL. The optional **startingBitrate** is the initial bitrate in bps: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). Android only.

#### void ChangeVideoContent(int playerIndex, string url, string keyServerURI, string tokenKey = "", string tokenValue = "", HISPlayerMimeTypes mimeType = HISPlayerMimeTypes.URL_EXTENSION, int startingBitrate = 0)
Change the video’s URL of a certain player given a new URL with DRM protection (tokenKey and tokenValue are optional parameters). The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The parameter **url** is the link to the new video. The **keyServerURI** is the license key associated with the URL. Please, make sure the parameters are correctly written. This function supports local file paths. This function will replace the Playlist with the new element. The **mimeType** parameter is optional and indicates which MIME type will be used for the new url. The optional **startingBitrate** is the initial bitrate in bps: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). Android only.

#### void ChangeVideoContent(int playerIndex, string url, VideoSourceOptions options = default)
Change the video’s URL of a certain player given a new URL with **VideoSourceOptions** which contains optional parameters. The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The parameter **url** is the link to the new video. The **VideoSourceOptions** contains the following optional parameters:
   * **public ExternalSubtitleList ExternalSubtitles**: The external subtitles of the URL. Each subtitle is added as a caption track with its language: it appears in **GetCaptionTrackList** and can be selected with **SelectCaptionTrack**. Only supported on Android.
   * **public HTTPHeaderList HTTPHeadersList**: The custom HTTP headers to be sent with the requests for the URL.
   * **public string keyServerURI**: The DRM license key for each URL.
   * **public string tokenKey**: The key of the token associated with the URL.
   * **public string tokenValue**: The value of the token associated with the key.
   * **public HISPlayerMimeTypes mimeType**: The MIME type to be used.
   * **public int startingBitrate**: Initial bitrate in bps: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). Android only.

Usage example: 
```csharp
ExternalSubtitleList subtitles = new ExternalSubtitleList();
subtitles.Add("https://.../subtitles_en.vtt", "en");
subtitles.Add("https://.../subtitles_es.srt", "es");

ChangeVideoContent(playerIndex, "https://...", new VideoSourceOptions { ExternalSubtitles = subtitles, keyServerURI = "https://..."})
```

#### void ChangeVideoContent(int playerIndex, string url, HTTPHeaderList httpHeaderList, int startingBitrate = 0)
Change the video's URL of a certain player given a new URL including custom HTTP headers. The next playback will start paused if **autoPlay** is disabled. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list. The parameter **url** is the link to the new video. Please, make sure the new URL is correctly written. This function supports local file paths. This function will replace the Playlist with the new URL. The **httpHeaderList** contains the custom HTTP headers that will be attached to the requests for this content. The optional **startingBitrate** is the initial bitrate in bps: the first track is chosen up to this value. Only a value greater than 0 is applied, and then the player is recreated. Default: 0 (not used). Android only.

#### void RemoveVideoContent(int playerIndex, int urlIndex)
Remove content from a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.  The **urlIndex** is associated with the index of the element in the list of URLs.

#### void RemoveStream(int playerIndex)
Remove a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SetPlaybackSpeedRate(int playerIndex, float speed)
Modify the **speed rate** of a certain stream giving a **playerIndex**. The value of the player's speed must be greater (>) than 0.0f and less than or equal (<=) to 8.0f. The default value of player's speed is 1.0f. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### float GetPlaybackSpeedRate(int playerIndex)
Obtain the **speed rate** of a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### long GetVideoPosition(int playerIndex)
Provides information about the timeline position in **milliseconds**, of the current video of a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### long GetVideoDuration(int playerIndex)
Provides information about the total duration in **milliseconds**, of the current video of a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### long GetProgramDateTimeEpoch(int playerIndex)
Get the epoch time (in seconds since 1970) of the first EXT-X-PROGRAM-DATE-TIME tag of a certain player in seconds. Only available for HLS manifests that have the tag information. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### string GetProgramDateTimeString(int playerIndex)
Get the EXT-X-PROGRAM-DATE-TIME value seen in the manifest of a certain player. Only available for HLS manifests that have the tag information. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### HISPlayerTrack[] GetTracks(int playerIndex)
Provides the list of the video tracks of the current video playing on a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetTrackBitrate(int playerIndex, int trackIndex)
Get the bitrate of a certain track of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetTrackWidth(int playerIndex, int trackIndex)
Get the width of a certain track of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetTrackHeight(int playerIndex, int trackIndex)
Get the height of a certain track of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 of the list.

#### int GetVideoWidth(int playerIndex)
Get the width of the current track of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetVideoHeight(int playerIndex)
Get the height of the current track of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### string GetTrackID(int playerIndex, int trackIndex)
Get the ID of a certain track of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetTrackCount(int playerIndex)
Get the number of tracks of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void EnableCaptions(int playerIndex, bool enabled)
Enables the captions of the stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### HISPlayerCaptionTrack[] GetCaptionTrackList(int playerIndex)
Provide information about all the captions of a certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetCaptionsCount(int playerIndex)
Obtain the number of captions of a  certain stream. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### string GetCaptionID(int playerIndex, int ccTrackIndex)
Obtain the ID of a certain caption of a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### string GetCaptionLanguage(int playerIndex, int ccTrackIndex)
Obtain the language of a certain caption of a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SelectCaptionTrack(int playerIndex, int ccTrackIndex)
Select a certain caption of a certain stream to be used. Before using this functions is recommended to use GetCaptionTrackList in order to know all the information about the captions. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SetMaxBitrate(int playerIndex, int bitrate)
Set a new maximum bitrate (in bits per second) of a specific track. This doesn't disable ABR. The possible tracks can be obtained from the tracks returned from the method GetTracks. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SetMinBitrate(int playerIndex, int bitrate)
Set a new minimum bitrate (in bits per second) of a specific track. This doesn't disable ABR. The possible tracks can be obtained from the tracks returned from the method GetTracks. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SelectTrack(int playerIndex, int trackIndex)
Select a certain track of a certain stream to be used as the main track. This action will disable ABR, to enable it again you can use **EnableABR** API. The possible tracks can be obtained from the tracks returned from the method **GetTracks**. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### int GetNetworkBandwidth()
Returns the current network bandwidth. This value is an estimation in kbps.

#### int GetCurrentVideoBitrate(int playerIndex)
Returns the bitrate in bps of the video track that is playing (same value as **HISPlayerTrack.bitrate**). It tells apart the tracks that have the same resolution and follows the ABR track switches. Use **EventVideoTrackChange** to know when it changes. Returns -1 if it is not known or not supported. Android only.

#### void SetFastStartBandwidthEstimate(bool enable)
Uses the first transfer sample as the bandwidth estimate before the bandwidth meter has measured enough data, so the player selects a measured track from the second chunk instead of using the default estimate. Disabled by default. It has no effect when **startingBitrate** is set. Call it before **SetUpPlayer**. Android only.

#### void ResetBandwidthEstimate()
Discards the bandwidth measured by previous playbacks, so the next playback starts from the initial estimate. The bandwidth meter is shared by all the players of the app, so a previous playback otherwise affects the track selected at the start of the next one. Call it while no content is loading. Android only.

#### void SetQualityChangeDurationsInMs(int minDurationForQualityIncreaseMs, int maxDurationForQualityDecreaseMs, int minDurationToRetainAfterDiscardMs)
Sets how long the adaptive track selection waits before changing the quality, in milliseconds. A lower **minDurationForQualityIncreaseMs** makes the quality go up sooner after the playback starts, and a higher **maxDurationForQualityDecreaseMs** makes the player lower the quality sooner. A lower **minDurationToRetainAfterDiscardMs** replaces the buffered low quality chunks sooner. A value of 0 means the default value. Nothing changes when a value is negative. Call it before **SetUpPlayer**. Android only.
   * **minDurationForQualityIncreaseMs**: Minimum buffered duration, in milliseconds, required to switch to a higher quality. 0 = default (10000).
   * **maxDurationForQualityDecreaseMs**: The quality is only lowered when the buffered duration is below this value, in milliseconds. 0 = default (25000).
   * **minDurationToRetainAfterDiscardMs**: When the quality can go up, the buffered lower quality chunks (up to 1279x719) that start after this duration from the playback position are discarded and downloaded again in the higher quality. A lower value makes the quality go up sooner but downloads more data. It only has effect when the buffered duration is longer than this value, in milliseconds. 0 = default (25000).
   
#### HISPlayerAudioTrack[] GetAudioTrackList(int playerIndex)
Provide information about all the audio tracks of a certain stream. The playerIndex is associated with the index of the element of Multi Stream Properties, e.g. the index 0 is the element 0 in the list.

#### int GetAudioCount(int playerIndex)
Obtain the number of audio of a  certain stream. The playerIndex is associated with the index of the element of Multi Stream Properties, e.g. the index 0 is the element 0 in the list.
   
#### string GetAudioID(int playerIndex, int audioTrackIndex)
Obtain the ID of a certain audio of a certain player. The playerIndex is associated with the index of the element of Multi Stream Properties, e.g. the index 0 is the element 0 in the list.

#### string GetAudioLanguage(int playerIndex, int audioTrackIndex)
Obtain the language of a certain audio of a certain player. The playerIndex is associated with the index of the element of Multi Stream Properties, e.g. the index 0 is the element 0 in the list.

#### void SelectAudioTrack(int playerIndex, int audioTrackIndex)
Select a certain audio-track of a certain stream to be used. Before using this functions is recommended to use GetAudioTrackList in order to know all the information about the audio-tracks. The playerIndex is associated with the index of the element of Multi Stream Properties, e.g. the index 0 is the element 0 in the list.

#### void EnableABR(int playerIndex)
Enables the ABR to change automatically between tracks. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void DisableABR(int playerIndex)
Disables the ABR to prevent the player from changing tracks regardless of bandwidth. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### bool IsPlaying(int playerIndex)
Check whether the certain player is playing. Returns True if the player is playing. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### bool IsMuted(int playerIndex)
Check whether the certain player is muted. Returns True if the player is muted. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### float GetVolume(int playerIndex)
Get the current audio volume of a certain player. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### string GetWidevineSecurityLevel(int playerIndex)
Get the security level of the loaded Widevine DRM protected content as a string. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### float[][] GetAudioData(int playerIndex, int sampleSizePerChannel)
Get the audio PCM data of each channel in float array. The order of the channel is the same as the order of the stream's audio channel layout, e.g. C L R Ls Rs. The **playerIndex** is the index of the player in multistream properties, the **sampleSizePerChannel** is the requested data size of each audio channel. Please use this API when **UnityAudio** is set to true. Android only.

#### void FillAudioData(int playerIndex, float[] audioData, int inputChannelIndex, List&lt;int&gt; speakerChannelIndexes)
Fill the audio buffer with new audio PCM data. The **playerIndex** is the index of the player in multistream properties. The **audioData** is the audio buffer that will be filled with new audio data. The **inputChannelIndex** is the index of the audio channel. The order of the channel index must be the same as the order of the stream's audio channel layout, e.g. C=0, L=1, R=2, Ls=3, Rs=4. The **speakerChannelIndexes** is a list of speaker output channel indices (e.g., L=0, R=1 for Stereo speaker mode). Please use this API when **UnityAudio** is set to true. Android only. Call it only inside **OnAudioFilterRead()**: anywhere else the buffer stays empty (all zero). The sound that is written there does not get Unity 3D processing (distance attenuation, panning).

#### int GetAudioSessionId(int playerIndex)
Provide the audio session identifier. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**, e.g. the index 0 is the element 0 in the list.

#### void SynchronizeMultiStreams(int primaryPlayerIndex, int secondaryPlayerIndex, long offsetMs = 0)
Synchronizes the playback of secondary stream following the primary stream. The **primaryPlayerIndex** is the index of the main stream, the **secondaryPlayerIndex** is the index of the second stream that will be synchronized following the main stream. The **offsetMs** (Optional) is the time offset of the secondary player to synchronize with main player in milliseconds. Default value is 0 means both players playback are synchronized to the same timestamp. Put positive value if the secondary player should be played from a point ahead the main player’s current position. Put negative value if the secondary player should be played from a point behind the main player’s current position. The secondary stream will automatically seek following the main stream current time plus the offset. You may call this API after calling **SetUpPlayer**.

#### void SetLogLevel(LogLevel logLevel)
Establishes the amount of logs to be shown. The log levels are represented as an enum of integers. Every type of log whose representative integer is greater or equal to the established log level will be shown. This API should be called before **SetUpPlayer** or **AddStream** APIs.

#### string[] GetAvailableCodecs()
Get the available codecs list on the device. You may call this API before or after **SetUpPlayer**.

#### void SetExternalSurface(int playerIndex, IntPtr surface)
Set the external surface of a certain player to be used. This API will change the internal external surface if it already has been set before. Use this API when you change the overlay shape by passing the new surface. Please call this API after **SetUpPlayer** and you have a valid new surface.

#### void ReleaseExternalSurface(int playerIndex)
Release the external surface from a certain player. This API is optional, only call it before destroying the surface during runtime. Please call this API after **SetUpPlayer**.

#### void EnableSurfaceCopy(int playerIndex, RenderTexture targetTexture)
Enable copy video output frame to RenderTexture. External surface is copied to **targetTexture**. The targetTexture can be applied to any Unity mesh (e.g., a Cube, Quad). Please call this API after **SetUpPlayer**.

#### void DisableSurfaceCopy(int playerIndex, RenderTexture targetTexture)
Disable the copy of the video output frame to **targetTexture** that was enabled with **EnableSurfaceCopy**. This function is `public`.

#### void SetStereoscopicRendering(int playerIndex, HISPlayerStereoMode stereoMode, bool overrideRect, Rect srcRectLeft, Rect srcRectRight, Rect destRectLeft, Rect destRectRight)
Sets the stereoscopic rendering of a stream that uses a RenderTexture, a Material or a RawImage. This is an old API. For **ExternalSurface** use **XRLayerProperties.stereoMode** instead. This function is `public`.

#### bool IsLive(int playerIndex)
Returns True if the content of the player is live content. The **playerIndex** is associated with the index of the element of **Multi Stream Properties**.

#### void SetMinBufferDurationInMs(int minBufferDurationInMs)
#### void SetMaxBufferDurationInMs(int maxBufferDurationInMs)
#### void SetPlaybackBufferInMs(int playbackBufferInMs)
Buffer settings of the players, in milliseconds.

#### void SetTargetBufferSize(int targetBufferSize)
Sets the target buffer size in bytes. A value of 0 or less restores the default size. Call it before **SetUpPlayer**. Android only.

#### void SetPrioritizeTimeOverBufferSize(bool enable)
Sets whether the buffer duration limits have priority over the buffer size limit. Call it before **SetUpPlayer**. Android only.

#### void SetBufferConfiguration(int minBufferDurationInMs, int maxBufferDurationInMs, int targetBufferSize, bool prioritizeTimeOverSize)
Sets the whole buffer configuration at once. Nothing changes when the durations are not valid (negative, or the maximum lower than the minimum). The **targetBufferSize** is in bytes (0 or less = default). Call it before **SetUpPlayer**. Android only.

#### void SetDecodedFrameBufferEnabled(bool enabled, int playerIndex = 0)
#### Task&lt;Texture2D&gt; GetDecodedFrameAtTimestamp(int msec, bool deletePreviousFrames = true)
#### Vector2Int GetDecodedFramesBufferRange()
Access to the buffer of decoded frames. This is an advanced feature.

<br><br><br>

# HISPlayerDownloadManager API

## Overview
**HISPlayerDownloadManager** is a `MonoBehaviour` (defined as a `partial class`) that manages the offline-download lifecycle of streams handled by the HISPlayer SDK. It lets an application download adaptive streams (HLS/DASH), DRM-protected adaptive streams with a persistable offline licence, and progressive files (e.g. MP4), and then query, remove, or synchronize those downloads against what is actually on disk.

## Public API
The following field is exposed by **HISPlayerDownloadManager**:

* **public string licenseKey**: Customer's license key used to set up the downloader.

## Functions
The following functions are provided by **HISPlayerDownloadManager**. As with **HISPlayerManager**, most of them are not public, so a custom script inheriting from **HISPlayerDownloadManager** is necessary to call them; to trigger them from the Unity scene (e.g. with UI buttons) a public wrapper function must be added in that inherited script.

### Non-virtual functions
These functions can't be overridden and can only be used inside the inherited script. If they need to be triggered from the Unity scene, for example with buttons, a public function connecting the button to the API must be created.

#### void SetUpDownloader()
Initializes the video stream downloader internally. It is necessary to call this function before using any other download function. 

#### string[] GetCompletedDownloadIds()
Returns the identifiers (URLs) of the downloads that have completed. Returns `null` if the downloader has not been created.

#### void DownloadAdaptiveStream(string url, string mimeType = "", string audioLanguages = "ALL", string subtitleLanguages = "ALL", int maxWidth = 0, int maxHeight = 0)
Downloads an adaptive stream (HLS/DASH) for offline playback. The **url** doubles as the download identifier used by the other download functions (**GetDownloadState**, **GetDownloadPercent**, **RemoveDownload**, etc.), so it must be passed consistently across calls. The **mimeType** parameter is optional; when left empty, the MIME type is inferred from the URL. The **audioLanguages** and **subtitleLanguages** parameters accept a comma-separated list of language tags, or the literal string `"ALL"` to download every available language track. The **maxWidth** and **maxHeight** parameters cap the resolution of the downloaded video rendition; a value of 0 or less selects the highest available rendition.

#### void DownloadAdaptiveStreamWithDRM(string url, string keyServerURI, string tokenKey = "", string tokenValue = "", bool useDRML1 = false, string mimeType = "", string audioLanguages = "ALL", string subtitleLanguages = "ALL", int maxWidth = 0, int maxHeight = 0)
Downloads a DRM-protected adaptive stream together with a persistable offline licence, so that subsequent offline playback does not require a licence server. The **url** doubles as the download identifier, as in **DownloadAdaptiveStream**. The **keyServerURI** is the DRM license server URI associated with the URL, and **tokenKey**/**tokenValue** are the optional token credentials for that server. The **useDRML1** parameter selects the Widevine security level to request for the offline licence: `true` for L1, `false` to force L3. The selected level is stored with the download, and offline playback of the content automatically uses it, whatever the playback settings. Content downloaded with L1 can be played offline only in **External Surface** render mode; content downloaded with L3 can be played offline in every render mode, including **External Surface**. Downloading the same **url** again replaces the existing download, including its offline licence and security level. The **mimeType**, **audioLanguages**, **subtitleLanguages**, **maxWidth**, and **maxHeight** parameters behave the same as in **DownloadAdaptiveStream**.

#### void DownloadProgressive(string url)
Downloads a progressive file (for example, an MP4) for offline playback. The **url** doubles as the download identifier used by the other download functions.

#### void RemoveDownload(string url)
Deletes a single download identified by **url**. If the download has an associated offline DRM licence, that licence is released before the download is removed.

#### void ClearAllDownloads()
Deletes every existing download and resets the download database.

#### string[] SyncDownloads()
Reconciles the download database against the files actually present on disk, pruning any download records whose underlying files are missing. Returns the identifiers of the downloads that were pruned as a result, or `null` if the downloader has not been created.

#### HISPlayerDownloadState GetDownloadState(string url)
Returns the current state of the download identified by **url**, as a value of the **HISPlayerDownloadState** enum. Returns **HISPlayerDownloadState.NOT_FOUND** if the downloader has not been created or if there is no download record for the given URL. The possible states are the values of the **HISPlayerDownloadState** enum:

| Value | Number |
|---|---|
| **QUEUED** | 0 |
| **STOPPED** | 1 |
| **DOWNLOADING** | 2 |
| **COMPLETED** | 3 |
| **FAILED** | 4 |
| **REMOVING** | 5 |
| **RESTARTING** | 7 |
| **NOT_FOUND** | -1 |

#### float GetDownloadPercent(string url)
Returns the download progress for **url** as a percentage in the range **[0, 100]**, or **-1** if the progress is unknown (for example, if the downloader has not been created).
