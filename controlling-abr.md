# Controlling ABR

There are 3 ways to work with ABR (Adaptive Bitrate) : 
1. Automatic ABR
2. ABR with maximum and minimum resolution
3. No ABR, one track selected only

## Automatic ABR
The player automatically takes the highest video quality from the available resolutions based on the network condition. Automatic ABR is enabled by default.

## ABR with Maximum and Minimum Resolution
Given the *maximum* and *minimum* bitrate values, the player automatically adjusts the video quality from the available resolutions within the range of *minimum* and *maximum* bitrates.

To set the maximum bitrate to be used, please refer to the following API : 

[**void SetMaxBitrate(int playerIndex, int bitrate)**](./hisplayer-api.md#void-setmaxbitrateint-playerindex-int-bitrate)

To set the minimum bitrate to be used, please refer to the following API : 

[**void SetMinBitrate(int playerIndex, int bitrate)**](./hisplayer-api.md#void-setminbitrateint-playerindex-int-bitrate)

## No ABR
ABR is disabled and the player selects single resolution. To disable ABR and select specific resolution, please refer to the following API : 

[**void SelectTrack(int playerIndex, int trackIndex)**](./hisplayer-api.md#void-selecttrackint-playerindex-int-trackindex)

The **trackIndex** is the index of a track in the list that **GetTracks(playerIndex)** returns. Call **GetTracks** after **EventPlaybackReady**: before that event the list is not available.

To disable ABR without selecting a track, you can also use [**DisableABR(int playerIndex)**](./hisplayer-api.md#void-disableabrint-playerindex).

If you need to re-enable ABR after disabling it, call [**EnableABR(int playerIndex)**](./hisplayer-api.md#void-enableabrint-playerindex). You can also set the minimum and maximum bitrate values by calling [SetMinBitrate(int playerIndex, int bitrate)](./hisplayer-api.md#void-setminbitrateint-playerindex-int-bitrate) and [SetMaxBitrate(int playerIndex, int bitrate)](./hisplayer-api.md#void-setmaxbitrateint-playerindex-int-bitrate) . 
Please refer to the previous section :  [ABR with Maximum and Minimum Resolution](controlling-abr.md#abr-with-maximum-and-minimum-resolution)

## Tuning ABR (Android)

These APIs are only available on Android. Call the ones marked *before SetUpPlayer* before [SetUpPlayer](./hisplayer-api.md#void-setupplayer).

|Goal|API|
|-|-|
|Start with a given bitrate: the first track is chosen up to this bitrate (bps)|**startingBitrate** in **StreamProperties** (Inspector: *Initial Bitrate (Android, bps)*), or the **startingBitrate** parameter of [**ChangeVideoContent**](./hisplayer-api.md#void-changevideocontentint-playerindex-string-url-hisplayermimetypes-mimetype-int-startingbitrate--0). Only a value greater than 0 is applied, and then the player is recreated.|
|Use the first transfer sample as the bandwidth estimate (before SetUpPlayer). No effect when **startingBitrate** is set|[**SetFastStartBandwidthEstimate(bool enable)**](./hisplayer-api.md#void-setfaststartbandwidthestimatebool-enable)|
|Forget the bandwidth of the previous playbacks. Call it while no content is loading|[**ResetBandwidthEstimate()**](./hisplayer-api.md#void-resetbandwidthestimate)|
|Change how long ABR waits before it goes up or down in quality (before SetUpPlayer)|[**SetQualityChangeDurationsInMs(...)**](./hisplayer-api.md#void-setqualitychangedurationsinmsint-mindurationforqualityincreasems-int-maxdurationforqualitydecreasems-int-mindurationtoretainafterdiscardms)|
|Know the bitrate that is playing|[**GetCurrentVideoBitrate(int playerIndex)**](./hisplayer-api.md#int-getcurrentvideobitrateint-playerindex)|
|Know when ABR changes the video track, even between tracks with the same resolution|**EventVideoTrackChange** (**HISPLAYER_EVENT_VIDEO_TRACK_CHANGE**)|

## Buffer configuration (Android)

Call these APIs before [SetUpPlayer](./hisplayer-api.md#void-setupplayer). All values are optional: if you do not call them, the default buffer is used.

* [**SetBufferConfiguration(int minBufferDurationInMs, int maxBufferDurationInMs, int targetBufferSize, bool prioritizeTimeOverSize)**](./hisplayer-api.md#void-setbufferconfigurationint-minbufferdurationinms-int-maxbufferdurationinms-int-targetbuffersize-bool-prioritizetimeoversize): sets the whole configuration at once. Nothing changes when the durations are not valid (negative, or the maximum lower than the minimum).
* [**SetTargetBufferSize(int targetBufferSize)**](./hisplayer-api.md#void-settargetbuffersizeint-targetbuffersize): target buffer size in bytes. 0 or less restores the default.
* [**SetPrioritizeTimeOverBufferSize(bool enable)**](./hisplayer-api.md#void-setprioritizetimeoverbuffersizebool-enable): the buffer durations have priority over the buffer size.
