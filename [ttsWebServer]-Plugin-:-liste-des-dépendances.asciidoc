Pour l'utilisation du plugin TTS Web Server, voici les dépendances nécessaires : +

- smbclient (déjà installé par Sonos) ; 
- libav-tools ; 
- arp-scan ; 
- mplayer2 ; 

Le résultat des dépendances doit être (version validée par le développeur) : +
-----
smbclient      2:4.2.14+dfsg-0+deb8u7 i386         command-line SMB/CIFS clients for Unix
libav-tools    6:11.9-1~deb8u1 i386         Multimedia player, encoder and transcoder
arp-scan       1.8.1-2      i386         arp scanning and fingerprinting tool
mplayer2       2.0-728-g2c378c7-4+b1 i386         next generation movie player for Unix-like systems
-----

La librairie audio doit disposer des décodeur/encodeur suivants : +
-----
avconv version 11.9-6:11.9-1~deb8u1, Copyright (c) 2000-2017 the Libav developers
built on Apr 23 2017 22:17:08 with gcc 4.9.2 (Debian 4.9.2-10)
DEA.L. mp3                  MP3 (MPEG audio layer 3) (decoders: mp3 mp3float ) (encoders: libmp3lame )
DEA.L. opus                 Opus (Opus Interactive Audio Codec) (decoders: opus libopus ) (encoders: libopus )
DEA..S pcm_s16le            PCM signed 16-bit little-endian
-----
