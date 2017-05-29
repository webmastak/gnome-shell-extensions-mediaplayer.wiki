gnome-shell-extensions-mediaplayer can be easily configured through
http://extensions.gnome.org, Tweak Tool, or the command-line `gnome-shell-extension-prefs` tool.

 * **Indicator status text template:**

    The status template text can be formatted with the [Pango markup](https://developer.gnome.org/pango/stable/PangoMarkupFormat.html)
    syntax. Placeholders will be replaced with the actual value of the playing track.

    <b>Placeholders:</b> {playerName} {trackAlbum} {trackArtist} {trackNumber} {trackTitle}