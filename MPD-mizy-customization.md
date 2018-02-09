# MPD music player demon - miZy - mod 

**ВНИМАНИЕ! MPD в miZy имеет свои особенности** - мы не используем ни openwrt ни другие сборки, а собираем его сами со своими патчами и прочей обвязкой - (основная цель это сохранить предельной малый обьем - не в ущерб возможностям)

добавленны многие эксперементальные возможности которых нет в стандартном MPD

* webdav 
* extra ffmpeg usage
* многое другое 

## MPD файлы и конфиги

```
root@miZy:~# mpd --version

Music Player Daemon 0.20.9

Copyright (C) 2003-2007 Warren Dukes <warren.dukes@gmail.com>
Copyright 2008-2017 Max Kellermann <max.kellermann@gmail.com>
This is free software; see the source for copying conditions.  There is NO
warranty; not even MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Database plugins:
 simple proxy

Storage plugins:
 local curl

Decoders plugins:
 [ffmpeg] 16sv 3g2 3gp 4xm 8svx aa3 aac ac3 adx afc aif aifc aiff al alaw amr anim apc ape asf atrac au aud avi avm2 avs bap bfi c93 cak cin cmv cpk daud dct divx dts dv dvd dxa dsf alac eac3 film flac flc fli fll flx flv g726 gsm gxf iss m1v m2v m2t m2ts m4a m4b m4v mad mj2 mjpeg mjpg mka mkv mlp mm mmf mov mp+ mp1 mp2 mp3 mp4 mpc mpeg mpg mpga mpp mpu mve mvi mxf nc nsv nut nuv oga ogm ogv ogx oma ogg omg opus psp pva qcp qt r3d ra ram rl2 rm rmvb roq rpl rvc shn smk snd sol son spx str swf tak tgi tgq tgv thp ts tsp tta xa xvid uv uv2 vb vid vob voc vp6 vmd wav webm wma wmv wsaud wsvga wv wve
 [pcm]

Filters:
Tag plugins:
Output plugins:
 null alsa

Input plugins:
 file alsa curl ffmpeg

Playlist plugins:
 extm3u m3u pls xspf asx rss cue embcue

Protocols:
 file:// http:// https:// http:// https:// mms:// mmsh:// mmst:// mmsu:// tcp:// udp:// gopher:// rtp:// rtsp:// rtmp:// rtmpt:// rtmps:// alsa://

Other features:
 epoll inotify ipv6 tcp un
```

`/opt/mpd_daemon` - скрипт запуска mpd 

```
root@miZy:~# cat /opt/mpd_daemon 
#!/bin/sh

## hyphop ##

. /opt/mpd.config

exec nice -n -20 mpd 
```

`/opt/mpd.config` - скрипт конфиг mpd

```
root@miZy:~# cat /opt/mpd.config
#!/bin/sh

## hyphop ##
base=/home/mpd
music=$base/music
pls=$base/playlists
unx=/tmp/mpd_socket

[ -d $music ] || mkdir -p $music
[ -d $pls ] || mkdir -p $pls

ln -s /tmp/mounts $music/mounts

cp /opt/mpd_state_1 /tmp/mpd_state
```

`/opt/mpd_state_1` - файл состояния 
пример содержимого
```
root@miZy:~# cat /opt/mpd_state_1
```

```
sw_volume: 76
audio_device_state:1:alsa default
audio_device_state:0:alsa equal
audio_device_state:1:null
state: play
current: 4
time: 0
random: 0
repeat: 1
single: 0
consume: 0
crossfade: 1
mixrampdb: 0.000000
mixrampdelay: -1.000000
playlist_begin
song_begin: http://ai-radio.org/mp3
Name: http://ai-radio.org/mp3.192
song_end
song_begin: http://ai-radio.org/ogg320
Name: http://ai-radio.org/ogg.320
song_end
song_begin: http://ai-radio.org/aac320
Name: http://ai-radio.org/aac.320
song_end
song_begin: http://ai-radio.org/flac
Name: http://ai-radio.org/flac
song_end
song_begin: http://ai-radio.org/opus128
Name: http://ai-radio.org/opus.128
song_end
playlist_end
```

ВНИМАНИЕ! формировать его руками не нужно (хотя и можно) - формирует его сам мпд a когда нам его нужно сохранить (для дальнейшего использования после перезагрузок) делаем так

```
cp /tmp/mpd_state /opt/mpd_state_1 
```
ну и сохраням изменения на spi или sd флешке

`save_changes`

теперь можно перезагружаться с востановлением нужного состояния 

MPD Плэйлисты 
 
```
root@miZy:~# ls -l1 /home/mpd/playlists/
-rw-r--r--    1       374 Jul 13  2017 ai-radio.org.m3u
-rw-r--r--    1       786 Jul 13  2017 radio.m3u
```

