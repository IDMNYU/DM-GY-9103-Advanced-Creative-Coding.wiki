Tips and tricks for ffmpeg:

Subtitling requires the addition of the libass library
by default ffmpeg doesn't come with this library but if you follow these steps it should work:
In a terminal type the folowing:
```brew uninstall ffmpeg```
(edited)
this will uninstall your current version of ffmpeg
then re-install it using a special "tap":

```
brew tap justinmayer/tap
brew tap-pin justinmayer/tap
brew install ffmpeg --with-aom --with-chromaprint --with-fdk-aac --with-libass --with-srt
```

Once homebrew finishes re-installing ffmpeg, you can test that subtitles work with an srt file. I've had good experience with finding srt files to download here: https://www.podnapisi.net/
podnapisi.net
Podnapisi.NET
Search through our huge collection of subtitles.
and the ffmpeg command is:
```ffmpeg -i input.mov -vf subtitles=my_subtitle_fle.srt output_w_titles.mov```

podnapisi.net
Podnapisi.NET
Search through our huge collection of subtitles.