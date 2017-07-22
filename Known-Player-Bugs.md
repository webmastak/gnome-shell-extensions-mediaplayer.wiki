## Players without MPRISv2 support

  * Nightingale 1.11 – no native MPRIS support, only a third-party v1 plugin.

  * Musique has no MPRIS support and the developer has no plans to add it.

    [Forum Post](http://flavio.tordini.org/forums/topic/mpris-support) 

## Player Bugs
### Track position is not updated correctly

Some players do not send the MPRIS "Seeked" signal so the extension can't update
the position slider when the song is seeked from the extension or the player.

  * Banshee ([bug report](https://bugzilla.gnome.org/show_bug.cgi?id=654524), issue #34, issue #183)
  * Exaile – fixed in 3.3.0 ([bug report](https://bugs.launchpad.net/exaile/+bug/1021645))
  * VLC – fixed in 2.x? ([bug report](https://trac.videolan.org/vlc/ticket/6802))
  * Spotify

### GNOME Music

Crashes if the GoTo method on the Tracklist interface is called.
  * Until this is fixed users will not be able to switch songs via the track list with GNOME Music, since GNOME music is blacklisted from the GoTo method.
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=779052)

Does not provide complete metadata for the Tracklist interface.(No cover art for upcoming songs)
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=779215)

### Clementine

Clementine's TrackList interface is broken.
  * Clementine is blacklisted from the TrackList widget.
  * [bug report](https://github.com/clementine-player/Clementine/issues/5794)
  * [bug report](https://github.com/clementine-player/Clementine/issues/5795)

Cover art flickers at track change.
  * [bug report](https://github.com/clementine-player/Clementine/issues/5796)

Clementine's PlayList interface sends PlaylistCount prop change signals with a string value instead of a UInt32 as it should be.
  * Clementine is blacklisted from the PlayList widget.
  * [bug report](https://github.com/clementine-player/Clementine/issues/5797)


### gmusicbrowser

Sends invalid/mangled album cover uri's. Resulting in no album art in the extension more often than not.
  * [bug report](https://github.com/squentin/gmusicbrowser/issues/138)

### RhythmBox

Does not implement the PlaylistChanged signal. Changing a playlist's name in RhythmBox is not reflected in the extension.
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=775207)

### Quod Libet

Does not update it's metadata when song ratings change. This results in the new rating not showing up in the extension if set outside of the extension(the player or from the command line) in version 3.8.1 or older. The bug has since been fixed in 3.9. 
  * [bug report](https://github.com/quodlibet/quodlibet/issues/2358)

Doesn't send a linear volume value as it should to MPRIS but instead a cubic value. This would result in their volume slider and ours not being in sync.
  * We workaround this by properly scaling the volume for them making it a linear value.
  * [bug report](https://github.com/quodlibet/quodlibet/issues/2439)

Shuffle and LoopStatus is broken.
  * Quod Libet is blacklisted from the shuffle and repeat widget.
  * [bug report](https://github.com/quodlibet/quodlibet/issues/2482)

### Spotify

The Linux client's MPRIS Implementation is basically borked. Volume doesn't work. The Position slider always resets back to 0 at any state change and so on... Don't file bug reports about Spotify. They will be closed. 
  * [bug report](https://community.spotify.com/t5/Desktop-Linux-Windows-Web-Player/MPRIS-Implementation-is-severely-broken-in-the-Linux-client/td-p/1661880)

Can't Raise player via MPRIS in the flatpak app. 
  * [bug report](https://github.com/flathub/com.spotify.Client/issues/4)

### Banshee

Banshee is dead. It hasn't been updated in <b>years</b>. Don't file bug reports about Banshee. They will be closed.