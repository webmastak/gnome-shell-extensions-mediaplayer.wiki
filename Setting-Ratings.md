The ability to set ratings is a glaring omission in the MPRIS spec. The easiest way to enable the ability for this extension to set ratings in your player of choice is to ask them to implement this simple non-standard ratings interface:

### Interface

- org.mpris.MediaPlayer2.ExtensionSetRatings

### Methods

- SetRating(TrackId, Rating) (o, d) -> nothing

- Rating will be in the range of 0.0 to 1.0.

### Properties

- HasRatingsExtension() () -> Boolean

- Should always return True so that a client can tell that the interface exists at player discovery. 

```
<node>\
    <interface name="org.mpris.MediaPlayer2.ExtensionSetRatings">\
        <method name="SetRating">\
            <arg type="o" direction="in" />\
            <arg type="d" direction="in" />\
        </method>\
        <property name="HasRatingsExtension" type="b" access="read" />\
    </interface>\
</node>
```

### Note:

Players <b>MUST</b> include ```"mpris:trackid"``` in each track's metadata(they should already be doing that as per spec). 
