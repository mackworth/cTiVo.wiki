# Alternative Formats
## User-contributed Alternative Video Formats

This page is intended to act as a resource for folks wishing to share their video formats exported from cTiVo.


Notes on modifying the Default Format:

The Default Format uses a script (ffmpeg_edl_ac3.sh) to drive ffmpeg. This extra level adds Edit Decision List capability (e.g. comskip) and dual stereo/5.1 audio tracks capabilities.

First it calls ffmpeg to get duration and audio stream information about the input file.
If a 5.1 audio stream exists, both it and a derived AAC-stereo stream will be copied through.
To avoid AC3 passthrough, just add "-noAC3" to calling line
To avoid stereo creation, just add "-noStereo" to calling line (note: single dash, not -- as it says in script)!
For EDL, use the "-edl filename.edl" option

Other parameters will be passed through from calling program, with a few Limitations:
* If -edl is provided, the video will be encoded in several chunks, so don't assume anything about duration. 
* In particular, don't use -ss, -to or any filters that select or cut segments as these are likely to conflict with the script's own ffmpeg options used to implement the -edl option
* By default, the stereo track is encoded with the aac ffmpeg codec and the 5.1 track is encoded with the ac3 ffmpeg codec, with no additional options.
* Any audio encoder options will apply to both the 5.1 and stereo streams. If a video is known to include an ac3 5.1 track, it can be assumed that the stereo stream in the output will be audio 0 and the 5.1 stream will be audio 1. For example -b:a 128k will set a bitrate of 128k on both streams, which is probably not desirable, instead if a custom bitrate is desired it should be set on both streams separately (5.1 requires a higher bitrate than stereo) i.e. -b:a:0 128k -b:a:1 396k

Obviously, you are free to modify the script, but you should then store it elsewhere in your file system. It does some complicated text processing to achieve its goals, so any changes will require advanced shell scripting knowledge.