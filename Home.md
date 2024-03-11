Welcome to the FFMPEGUI wiki!

An ffmpeg wrapped tool for quick needed cut & convert actions upon video files.
As well, FFMPEGUI converts m3u8 file types straight from the internet (using ffmpeg oc) to a local file.

## --why and what for--
The m3u8 are basically lists for many cut pieaces of a full length video, its being used for saving computing & network bandwidth on the server side.
you can see the pieces ordered one by one if you open the m3u8 (index.m3u8 usually) using the standart notepad.
the problem comes when some of them m3u8 files contain "local URI" for the list adress, some do and some dont.
the best way is just to give it the url instead of downloading the m3u8 file.
you can convert m3u8 using VLC but it will take you as long as the video, and you have a flight tomorrow which you want to spend it's time watching a series.
this is where the ffmpegui comes in handy.

* Dont forget to extract the FFMPEG.ZIP

##  --How to retrieve the m3u8 file links--
* Enter "dev mode" or so in your favourite browser. (f12 in chrome).
* While there, Browse to the video page you want to download.
* Go to the "network" tab, Search/Filer "m3u8".
* Start the video.
* Now the m3u8 (index.m3u8 usually) should pop up on the list.
* Probably more than 1 will be listed, each one is for a different quality video.
* Right click and copy the desired m3u8 file's URL.
* Paste in the FFMPEGUI and run it.