# OSD skins: the media OSD and buttons

This page describes what a skin (`OSD Skins\<name>\Skin.xml`) can do for the media OSD, which shows the playing track when
the media keys are pressed, for Volume²'s notifications, and how an element of a skin can be made a button. All coordinates are in skin pixels; the
OSD stretches them with its size setting.

## The Media element

The media OSD is one element next to `<OSD>`, with all its parts inside it. A skin has a media OSD when it has an enabled
`<Media>`; the media keys show it unless the user turns off Media keys in Settings, System, Notifications.

```xml
<OSD>
  ...the volume OSD...
</OSD>
<Media Enable="true" Image="Media.svg">
  <AppIcon Enable="true" X="42" Y="29" Size="16"/>
  <Text Enable="true" X="64" Y="36" Alignment="0" MaxWidth="352" Format="%n"> <Font .../> </Text>
  <Cover Enable="true" X="264" Y="18" Size="36" Radius="4"/>
  <Text Enable="true" X="54" Y="28" Alignment="0" MaxWidth="256" Format="%t">
    <Font Size="13" Color="#E4000000" ColorDark="#FFFFFFFF" Name="Segoe UI" Bold="false" Italic="false"/>
  </Text>
  <Text Enable="true" X="54" Y="45" Alignment="0" MaxWidth="256" Format="%a"> <Font .../> </Text>
  <PlayPause Enable="true" X="28" Y="29" Image="Media_PlayPause.svg">
    <Click Grow="7" HoverColor="System" PressedColor="AccentDark2"/>
  </PlayPause>
  <Previous Enable="true" X="23" Y="57" Image="Media_Previous.svg"> <Click Grow="3"/> </Previous>
  <Next Enable="true" X="41" Y="57" Image="Media_Next.svg"> <Click Grow="3"/> </Next>
  <Progress Enable="true" X="64" Y="62" Width="166" Height="3" TrackColor="#1F000000" FillColor="Colorization"
            TrackColorDark="#33FFFFFF">
    <Click Grow="6"/>
  </Progress>
  <Text Enable="true" X="296" Y="64" Alignment="2" MaxWidth="0" Format="%e/%d"> <Font .../> </Text>
</Media>
<Layers>
  <Layer Enable="true" Image="Media_Glow.svg" X="0" Y="0" LayerIndex="0" Osd="Media"/>
</Layers>
```

* `Media Image`: the picture the media OSD is drawn on, two frames side by side: the left one shown while the track plays,
  the right one while it is paused. The OSD is as big as one frame. Without `Image` the media OSD is drawn on the skin's
  background (`Back.png` / `Back.svg`), so give it a picture of its own only when the background shows things of the
  volume OSD. Parts of the volume OSD that the background would otherwise carry, such as the empty track of the volume
  bar or a speaker icon, can be layers of the volume OSD (`<Layers>` next to `<OSD>`): those are not drawn on the media OSD.
  A layer with `HideOnMute="true"` is not drawn while the sound is muted, for a skin whose mute background (`Mute.svg`)
  shows its own version of it, such as a crossed-out speaker. Give the layer with the empty track the `X`, `Y` and size of
  the `Meter`: every picture is placed on whole pixels on its own, so a track in the background or at another place can be
  a pixel off the bar at sizes such as 125%.
* `Cover`: the album art, a rounded square. `Radius="0"` is a plain square.
* `AppIcon`: the icon of the player, such as Chrome or Media Player, in a square of `Size` at `X`, `Y`. Its name is the
  `%n` of a text.
* `Text`: a text of the media OSD, as many as the skin needs, like the texts of the volume OSD. `X`, `Y` is the point the
  text is aligned to (the vertical center); for `Alignment="2"` (right) it is the right edge. A text is cut with an
  ellipsis at `MaxWidth` (an absolute x in the frame, 0 for none). The media OSD does not react to mute: its texts look
  the same while the sound is muted.
* `Text Format`: what the text shows. `%t` the title, `%a` the artist, `%n` the player, `%e` elapsed time, `%d` length of
  the track, `%r` time left, `%p` percent played, `%%` a percent sign. The codes of the volume OSD's texts work too: `%V`
  the volume, `%A` the volume from 0 to 65535, `%S` on or off, `%D` the device (or the apps whose volume changed), `%DF`
  the device's full name, `%NL` a new line; the tooltip's `%dB` the volume in decibels, `%ChN` the channel; and `%Date`,
  `%Time`, `%DateTime` the date and time the OSD was shown, in the system's format. On the
  media OSD the codes are case-sensitive: `%a` is the artist and `%A` the volume, `%d` the length and `%D` the device. One text can hold several, such as the track on one line,
  `%t (%a)`, or the times, `%e/%d` (`00:12/02:00`); the elapsed time and the length can also be two texts of their own.
  A text with a time is not shown for a player that reports no length (a live stream).
* `Text WordWrap`: with `WordWrap="true"` a long text, such as the title of a podcast episode or an audiobook, goes on
  over more lines instead of being cut. It breaks between words at `MaxWidth` (at the right edge of the frame without
  it). The first line stays where the text is without `WordWrap`, centered on `Y`; the next lines go down to
  `MaxHeight` (an absolute y in the frame, like `MaxWidth`; 0 for the bottom of the frame), and the last line that fits
  ends with an ellipsis. The OSD does not grow and the elements under the text stay where they are, so leave room for
  the lines below it. A right-aligned text wraps between the left edge of the frame and its `X`, a centered one as wide
  on both sides of `X` as `MaxWidth` and the frame allow. Any text of a skin takes `WordWrap`, not only the media OSD's.

  ```xml
  <Text Enable="true" X="54" Y="24" Alignment="0" MaxWidth="256" WordWrap="true" MaxHeight="50" Format="%t">
    <Font Size="13" Color="#E4000000" ColorDark="#FFFFFFFF" Name="Segoe UI"/>
  </Text>
  ```

* `PlayPause`, `Previous`, `Next`: the buttons, each an image at `X`, `Y` (its top left corner). The play/pause image
  holds two frames side by side, play on the left and pause on the right; like a player, it shows what a click does: play
  while the track is paused, pause while it plays. A button
  always runs its action; the `Click` inside it only gives its look.
* `Progress`: a thin bar with rounded ends. The colors take the forms of the skin's colorization: `#AARRGGBB` (with the
  alpha digits), `System` (the accent shade of the Windows 11 flyout), an accent shade name (`AccentLight3` ...
  `AccentDark3`), `Colorization` (the color a colorized meter is drawn in: the Windows accent or the color picked in
  the skin settings, so the bar matches the volume bar), or a number (`-1` is the same as `Colorization`).
  `TrackColorDark` and `FillColorDark` are used in a dark Windows color scheme. With a `Click` inside it, a click on
  the bar goes to that part of the track, and a drag along it shows the place and goes there on release (a player that
  does not allow seeking ignores it). The bar grows under the pointer.
* `Levels`: the sound playing now, as `Count` thin bars with round ends across the box `X`, `Y`, `Width`, `Height`,
  each `BarWidth` wide and centred on the middle of the box. Every 100 ms the loudest peak of the output device in that
  time comes in on the right and the bars move left; a bar is as tall as its peak against the loudest of the last
  3 seconds (on a decibel scale), so a quiet song moves them as a loud one does, and silence is a row of dots. While
  the track is paused every bar is a dot in `ColorPaused`. `Color` and `ColorPaused` take the same forms as the colors
  of `Progress`, with `ColorDark` and `ColorPausedDark` for a dark Windows color scheme. Defaults: `Count="6"`,
  `BarWidth="2"`. `Align="Bottom"` grows the bars up from the bottom of the box and `Align="Top"` down from its top,
  like an equalizer; without it (or `Align="Center"`) they grow both ways from the middle, and the dots of silence and
  pause sit on that line.

  With `Orientation="Horizontal"` or `Orientation="Vertical"`, `Levels` is a peak meter instead: one bar `BarWidth`
  thick with round ends, as long as the peak of the output device now (on a linear scale, as the peak meter of the
  volume OSD), growing from the left edge of the box across its middle, or up from its bottom across its centre.
  `Count` is not used, silence and pause show a dot.

  ```xml
  <Levels Enable="true" X="333" Y="31" Width="20" Height="14" Count="6" BarWidth="2" Color="#8CFFFFFF"
          ColorPaused="#59FFFFFF"/>
  <Levels Enable="true" X="300" Y="40" Width="60" Height="4" BarWidth="4" Orientation="Horizontal"/>
  ```

* Layers of the media OSD are in the skin's `<Layers>` (next to `<OSD>`) with `Osd="Media"` on the `Layer`: only the
  media OSD draws them, and it draws no layer without `Osd`. `LayerIndex="0"` is drawn on the picture under the other
  elements, any other value over them.

## The Notification element

Volume²'s notifications (a scheduled task's message, a new default device, audio enhancements turned on or off) are shown
on the OSD when the skin has an enabled `<Notification>` with a picture; otherwise they appear in a notification of
Volume²'s own in the corner of the taskbar. Like `<Media>` it is one element next to `<OSD>`, with its texts inside it.

```xml
<Notification Enable="true" Image="Notification.svg">
  <Text Enable="true" X="60" Y="34" Alignment="0" MaxWidth="344" Format="Volume²">
    <Font Size="12" Color="#FF000000" ColorDark="#FFFFFFFF" Name="Segoe UI" Bold="false" Italic="false"/>
  </Text>
  <Text Enable="true" X="34" Y="62" Alignment="0" MaxWidth="362" MaxHeight="102" WordWrap="true" Format="%m">
    <Font Size="14" Color="#B9000000" ColorDark="#BCFFFFFF" Name="Segoe UI" Bold="false" Italic="false"/>
  </Text>
</Notification>
<Layers>
  <Layer Enable="true" Image="Notification_Logo.svg" X="34" Y="29" LayerIndex="0" Osd="Notification"/>
  <Layer Enable="true" Image="Notification_Close.svg" X="352" Y="29" LayerIndex="1" Osd="Notification">
    <Click Action="Close" Grow="7" HoverColor="System" PressedColor="AccentDark2"/>
  </Layer>
</Layers>
```

* `Notification Image`: the picture the notification is drawn on, one frame; the OSD is its size. It is colorized like
  the background. Without it the notification goes to the taskbar corner.
* A message longer than its `WordWrap` text holds, or a picture lower than Windows' notification of that message, makes the
  notification taller: the picture's middle row is repeated, the text's box across it grows by the lines it needs, texts
  and layers below the middle move down, and a layer across the middle stays centred. Keep the middle row of the picture
  plain (an icon there goes into a layer), and give the message text a `MaxHeight` past the middle.
* `Text`: a text of the notification, as many as the skin needs, with the attributes of the media OSD's texts.
* `Text Format`: `%m` the message and every code of the media OSD's texts, such as `%V` or `%t`; anything else is shown
  as written, such as the name `Volume²` as a title. A text that comes out empty is not drawn. A scheduled task's
  message takes the same codes, so `%NL` in it starts a new line.
* Layers of the notification are in `<Layers>` with `Osd="Notification"`: only the notification draws them, and it draws
  no layer without `Osd`. `LayerIndex="0"` is drawn on the picture under the texts, any other value over them. A layer
  with a `Click` is a button, such as a close button with `Action="Close"`. While the pointer is on a button the
  notification stays; its time starts again when the pointer leaves. A right click anywhere closes it too.

## Buttons

An element becomes a button with a `Click` element inside it (a click, not a drag: the OSD can still be dragged). Its area
is the element itself.

```xml
<Cover Enable="true" X="264" Y="18" Size="36" Radius="4">
  <Click Action="MediaPlayPause"/>
</Cover>
...
<Layers>
  <Layer Enable="true" Image="Mute_Button.svg" X="300" Y="20" LayerIndex="5">
    <Click Action="Mute" Osd="Volume" HoverColor="System" PressedColor="AccentDark2"/>
  </Layer>
</Layers>
```

The elements that take a `Click`: `PlayPause`, `Previous`, `Next`, `Progress`, `Cover` and a `Layer` (of the volume OSD,
the media OSD or the notification), and on the volume OSD `Meter`, `MeterEffect` and `MeterMuteEffect`.

```xml
<Meter X="63" Y="58" Orientation="BitMoveRight" Min="0" Max="225" HideOnMute="false" Colorize="true">
  <Click Grow="2"/>
</Meter>
<MeterEffect Enable="true" Orientation="BitStripBottom" Min="0" Max="3" LayerIndex="0" HideOnMute="true" X="16" Y="56">
  <Click Action="Mute" Grow="3" HoverColor="#FFCFE8FF" PressedColor="#FF8FC4F5"/>
</MeterEffect>
<MeterMuteEffect Enable="true" LayerIndex="0" X="16" Y="55">
  <Click Action="Mute" Grow="3" HoverColor="#FFCFE8FF" PressedColor="#FF8FC4F5"/>
</MeterMuteEffect>
```

* `Meter`: a click on the volume bar sets the volume to that place on it, and a drag along it changes the volume as it
  goes (`Volume`, its default action). The bar is
  where the meter is drawn: the path of the knob for `BitMoveRight` and `BitMoveUp` (the knob's centre is the volume),
  the picture for `Horizontal`, `Vertical` and the strips (along it from the left; `Vertical` from the bottom). A
  `Rotate` meter takes no click.
* `MeterEffect`, `MeterMuteEffect`: with `Action="Mute"` the speaker icon mutes and the muted one unmutes.
* The clicks change the device the OSD shows. An application's volume (the OSD with its icon) takes no volume clicks.

* `Action`: `MediaPlayPause`, `MediaNext`, `MediaPrevious`, `MediaStop`, `MediaSeek`, `Mute`, `Volume`, `Close`. Not
  needed inside the buttons, `MediaSeek` is the default inside `Progress` and `Volume` inside `Meter`. `Close` hides the
  OSD at once, on any OSD.
* `Osd` (on a layer of the volume OSD): the OSD the button belongs to: `Volume`, `Balance`, `Eject`, `USB`, `Brightness`,
  `Battery` or `NetDrive`. Without it the button is on every one of them.
* `Grow`: skin pixels the area reaches past the element on every side, to make a small glyph or a thin bar easy to hit.
  `MediaSeek` still goes by the place along the bar itself: a click past one of its ends is the start or the end.
* `HoverColor`, `PressedColor`: every button gets a hand cursor, and with these the image of a button or of a layer
  takes that color while the pointer is over it and while it is pressed (through the image's own transparency, so its
  soft edge is kept). They take the forms of the skin's colorization: `#AARRGGBB`, `System`, an accent shade name or a
  number. `HoverColorDark`, `PressedColorDark` are used in a dark Windows color scheme; without them the light ones are.
* `HoverImage`, `PressedImage`: a picture drawn behind the element while the pointer is over it and while it is
  pressed, such as the glass circle iOS shows behind a pressed button. It is centred on the element itself (not on the
  area `Grow` adds) and drawn on the background, under every element of the OSD. A pressed element without a
  `PressedImage` keeps its `HoverImage`. Any element that takes a `Click` can have them, alone or with the colors:

  ```xml
  <PlayPause Enable="true" X="175" Y="110" Image="Media_PlayPause.svg">
    <Click Grow="6" HoverImage="Button_Hover.svg" PressedImage="Button_Pressed.svg"/>
  </PlayPause>
  ```

* `class="glyph"`: in an SVG button image, the parts marked with this class (any shape or group) stay as they are
  drawn while the rest takes the hover or pressed color, so a button with a face of its own, a filled circle with a symbol
  on it, keeps its symbol, and a colored icon keeps its colors where they matter, such as the waves of a speaker. Without
  such parts the whole image takes the color. It works for every button image: the media buttons, the layers and the
  speaker icons (each frame of a strip).
* When buttons overlap, the media buttons come first, then the progress bar, the cover, and the layers from the top down.
  On the volume OSD the bar comes first, then the speaker icons, then the layers.
* Make a button at least about 24 x 24 pixels to hit, with `Grow` if its image is smaller.

Everything here is read from the skin's own `Skin.xml`; the copy the Skin Settings save in the user's profile only gives
the user's settings (speeds, motion, colorization).
