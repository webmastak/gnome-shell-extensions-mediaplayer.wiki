### Track position is not updated correctly

Some players do not send the MPRIS "Seeked" signal so the extension can't update
the position slider when the song is seeked from the extension or the player.

  * Banshee ([bug report](https://bugzilla.gnome.org/show_bug.cgi?id=654524), issue #34, issue #183)
  * Exaile – fixed in 3.3.0 ([bug report](https://bugs.launchpad.net/exaile/+bug/1021645))
  * VLC – fixed in 2.x? ([bug report](https://trac.videolan.org/vlc/ticket/6802))
  * Spotify

### GNOME Music crashes if the GoTo method on the Tracklist interface is called.
  * Until this is fixed users will not be able to switch songs via the track list with GNOME Music, since the GoTo method has been blacklisted for GNOME music.
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=779052)

### GNOME Music does not provide complete metadata for the Tracklist interface.(No cover art for upcoming songs)
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=779215)

### Clementine *claims* to support the  Tracklist interface but due to internal errors always returns an empty tracklist.

### gmusicbrowser sends invalid/mangled album cover uri's. Resulting in no album art in the extension more often than not.
  * [bug report](https://github.com/squentin/gmusicbrowser/issues/138)

### RhythmBox does not implement the PlaylistChanged signal. Changing a playlist's name in RhythmBox is not reflected in the extension.
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=775207)

### Quod Libet does not update it's metadata when song ratings change. This results in the new rating not showing up in the extension if set outside of the extension(the player or from the command line) in version 3.8.1 or older. The bug has since been fixed for newer versions. 
  * [bug report](https://github.com/quodlibet/quodlibet/issues/2358)

### The Spotify Linux client's MPRIS Implementation is basically borked. Volume doesn't work. The Position slider always resets back to 0 at any state change and so on...  
  * [bug report](https://community.spotify.com/t5/Desktop-Linux-Windows-Web-Player/MPRIS-Implementation-is-severely-broken-in-the-Linux-client/td-p/1661880)

## *Not* supported players

  * Nightingale 1.11 – no native MPRIS support, only a third-party v1 plugin