# Configuration
## How to configure cTiVo operation

Although cTiVo should be easy to approach and use, it is also intended to be very configurable, letting you set things up just the way you want.

The two most important configuration parameters are on top of the screen: the video Format to create and the Download Directory location (where cTiVo should store the resulting videos). The [choice of Formats](Video-Formats) decision can be complicated, so we've created a [separate page](Video-Formats) for it.

## Options

In addition to the Format/Download directory choices above, you can set many other options. The "Options" menu lets you change several  quickly. These can also be set in the "Preferences" screen. )

![](Images/cTiVoOptionsMenu.png)

These are presented in two main groups: the first controls which shows are displayed in the Now Playing table, the second controls the Recording/Metadata options, which apply to each individual download:

### Now Playing Settings

These are the preferences that control which shows are displayed in the Now Playing table. These are also available in the Preferences screen.

- **Show Protected Shows** will display those shows that are marked as "copy-protected" on the TiVo. See [I have shows on my TiVo that are not listed on cTiVo](FAQ). While these shows CANNOT be downloaded, for completeness, you may see them if you wish.
- **Show TiVo Suggestions** TiVo will record shows that it thinks you may like. This option lets you see, or not see, those shows as you wish. Note that each subscription also has the same option.
- **Show in Folders** If this is selected, episodes of a series are displayed grouped in folders, and you can show/hide the individual shows inside that folder.

### Recording/Metadatas Preferences

These are options that affect the individual downloads. Each of these can also be set/changed for each individual download or subscription. Metadata is the information that TiVo provides about the video, such as Series name, episode number, recording date, etc. cTiVo can deliver that information in a variety of ways depending on what you would intend to do with it. Again, each of these can be set/changed for each individual download or subscription.

- **Skip Commercials** means after downloading, run a program called "comskip" that attempts to remove commercials from your shows. This process is dependent on a wide variety of parameters, so some find this a great feature, some find it frustrating as it may miss some commercials or even delete program material accidentally. Note that comskip can also fail entirely on certain recordings; when this happens, cTiVo will provide an alert, but continue other processing of the download. Note also that skipping commercials can only be done with the ffmpeg or mencoder encoders, and the menu item will disappear if you've selected an incompatible Format. More information at [comskip's website](http://www.kaashoek.com/comskip).
- **Mark Commercials** still uses comskip, but will instead add chapter information to your shows, so that you can easily skip over commercials in your player. Thus if comskip makes a mistake, you can simply back up. Also, marking commercials can be done in conjunction with any encoder, as long as output file type is MPEG-compatible (.MPG, .MP4, .MOV, or .M4V). Enabling this option will automatically disable Skip Commercials, and vice-versa.
- **Export Captions**  extracts any captions or subtitles from the video file before encoding and stores them in a standard .SRT format. If the output file is MPEG-compatible, it will also store them inside the file for a viewer to use. 
- **Add to iTunes When Complete** will launch iTunes and add the video and its metadata to your library. You can also have it [sync your devices](**Sync iTunes Devices**) after transferring a video.  See [Subscriptions](Subscriptions) for more information.



### Settings in Preferences screen

![](Images/cTiVoPreferencesScreen.png)

In addition to replicating the ones from the Options menu above, you have these additional options. The left hand side has general program behavior, the right-hand side controls what happens during the downloads.

- **Show Protected Shows**: See above.
- **Show TiVo Suggestions**: See above.
- **Show Shows in Folders**: See above.
- **Warn if Quitting during download** is just a user preference. Some folks don't like warning messages when quitting. However, if you quit during a download or encoding, you will lose any work done on that download, and cTiVo will have to restart the job when it is next run. If you enable the warning, we will give you the option to finish the current job before then quitting.
- **Drag to Select in Lists** MacOS has an inconsistency of what "click on a filename and then drag across multiple files" means.  This can either mean "drag the first file", or "select multiple files". Our default is the latter like the Finder, but that can make it difficult to drag individual files, so you can change it with this option. Note that double-click-drag will always select multiple files.
- **Log Level** controls how much information is written to the system log file. This is primarily used to provide debugging information in the case of a problem of operation. You can see the resulting log files with Help>Show logs in Finder.
- **Preferred Artwork** will attempt to download images from TiVo or theTVDB website for the shows you are downloading. For much more information on this,, see [Advanced Topics](Advanced-Topics.md#Artwork).
- **Scheduling** lets you set a period of time in the day to process your queue. As encoding video is very CPU-intensive, you might set up all your subscriptions/downloads, then all the processing could start at 1:00AM, and stop at 6AM. To avoid losing work, the currently downloading show will be completed after the stop time, but no further jobs will be started.
- **Disable Sleep during downloads** does what it says. It will attempt to delay the Mac's sleeping until processing is complete. It is strongly recommended NOT to use this option while on battery power. Note that it will not override a "hard sleep", such as very low power, selecting Sleep from the menu, or closing the lid on a MacBook.
- **Add captions to downloads**: See above.
- **Export Metadata to pyTivo** will save the metadata in a .TXT as defined by the [pyTiVo program](http://pytivo.sourceforge.net/wiki/index.php/PyTivo) (which lets your Mac act as a TiVo server over the network). This allows the information to go on a round-trip to your TiVo. Note that this option is not required if you are using MP4 files and a recent version of pyTiVo as we now store the metadata in a compatible format within the video file.
- **Prefer theTVDB episode info to TiVos** will use theTVDB's season/episode information instead of TiVo's when they conflict. Some people find theTVDB's crowd-sourced info to be more accurate. See [Advanced Topics](Advanced-Topics.md#TheTVDB) for more info
- **Save Shows** This lets you choose how to organize your videos inside your Download directory. You can choose to have them all at the top level with "in Download Dir"), divided by Series in separate subdirectories with "in Series Folders" (with Movies stored in a 'Movies' directory), in a [Plex-compatible format](https://www.plex.tv), or in a custom designed format. See [Advanced Topics](Advanced-Topics.md#Filename_Templates) for more info on the last.
- **Skip Commercials** See above.
- **Mark Commercials** See above.
- **Add to iTunes When Complete** See above.
- **Delete file after copying into iTunes** If you have enabled "Add to iTunes When Complete", and iTunes is set to copy files into its own directory, then cTiVo will normally delete the duplicate file unless you clear this option.
- **Auto Sync iTunes devices** will ask iTunes to start a device sync after cTiVo has loaded a new show. If your devices are set to automatically load the latest videos, this will ensure that your shows are available on your devices as soon as possible.

## Available Columns

By right-clicking onto the column headers of the three tables, you can hide or show any information you like. Clicking on a column header will sort the table by that column.  Here's a list of the available columns:
## Now Playing Columns

- **Art**: The image representing this show; will be added to the video file when downloaded. Choose source in Pref Artwork in Preferences. You can control size by changing width. Height of rows will adjust correspondingly, all the way down to single rows. You also can update the image by dragging a new image here (or dragging existing image from here into Trash).
- **Que'd**: Whether this show is currently in the download table. (Note that shows are boldfaced if the successfully downloaded video file is still available on the drive).
- **Status**: The TiVo icons that indicate how soon a show will be deleted. Will also show the TiVo logo for suggested shows, a red C for copy-protected, a blue ? when cTiVo doesn't know the status yet, or a red X when the show has been deleted from the TiVo.
- **TiVo**:  Which TiVo this show is recorded on.
- **Now Playing**: Also known as Show Title, this field combines the series name and the episode name into one column.
- **Series/Episode**: If you prefer the names in two separate columns, you can activate these two columns instead.
- **Episode Number**: the season/episode number of this show (or just episode number).
- **Episode ID**: a unique identifier for this particular show, good across TiVos. For example, this ID is used to determine whether a show has been downloaded for a subscription already or not. You can look up shows on theTVDB with this number.
- **Genre**: what kind of show this is.
- **Size**: The estimated size of the file to be transferred (before video encoding which will usually dramatically reduce this size).
- **Length**: The time in hours and minutes that the show lasts.
- **Date**: The date/time that the show was recorded.
- **First Air**: The date/time that the show was first aired (or for a Movie, the year that it was released).
- **HD**: whether the show was recorded in High-Definition.
- **Folder**: whether this row is a Series Folder or not (allows sorting).
- **Channel**: what channel number the show was recorded on.
- **Station**: what channel callsign the show was recorded on.
- **Genre**: which genre does TiVo believe the show belongs in.
- **TiVo ID**: a unique number for each show that identifies it to the TiVo.
- **On Disk**: Whether this show is already downloaded to this Mac's disk (and is still there). Right-click to Reveal in Finder or Play the video. Same as bold face for row.
- **Age Rating**: TiVo's' age rating for this show.
- **Star Rating**: TiVo's' star rating for this show.
- **H.264**: Whether cTiVo believes this channel has migrated to H.264.

## Download Table Columns

(Many of the Now Playing columns are also available here to identify which show is being downloaded)
- **##**: The position in the download queue. Shows with smaller numbers are downloaded first, although two TiVos can download simultaneously.
- **Download Queue**: Same as Now Playing above, but this field also shows status of current download with an orange bar showing amount downloaded or encoded so far.
- **Format**: Which format will cTiVo use to encode this show? You can change this until the encoding starts.
- **iTunes**: Will this show be added to iTunes after encoding?
- **Mark**: Will this show have its commercials marked?
- **Skip**: Will this show have its commercials removed?
- **Subtitles**: Should cTiVo generate subtitles for this show?
- **pyTiVo**: Will this show have its metadata exported for use by pyTiVo?
- **DL Stage**: What stage in download cycle have we reached? BTW, Waiting is due to need to delay between downloads to avoid stressing TiVo's download processing.'

## Subscription Table Columns

In addition to the Format/iTunes/Mark/Skp/Subtitles/pyTivo columns as above (which are simply copied into the download table item when a subscription is triggered), the subscription table has the following columns:
- **Subscriptions**: The show name subscribed to.
- **Last Recorded**: The latest downloaded episode.
- **TiVo**: Allows you to restrict which TiVo this subscription applies to.
- **HD only/SD only**:  Whether this subscription applies to HD or SD shows only.
- **Suggestions**: Whether this subscription will include TiVo suggestions.
