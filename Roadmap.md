What's planned, what's in progress, and what's built but still needs a person to try it. The board moves left to right. The source of truth is [`docs/roadmap.md`](https://github.com/thevrus/couchjet/blob/main/docs/roadmap.md). For what Couchjet already does, see the [README](https://github.com/thevrus/couchjet#readme).

<table>
<tr>
<th width="25%" align="left">⚪ Later <sup>4</sup></th>
<th width="25%" align="left">🔵 Next <sup>10</sup></th>
<th width="25%" align="left">🟠 Now <sup>5</sup></th>
<th width="25%" align="left">🟣 Needs testing <sup>9</sup></th>
</tr>
<tr>
<td valign="top">

<table><tr><td>
<b>Apple TV app</b><br>
<code>tvOS</code>
</td></tr></table>

<table><tr><td>
<b>Windows app</b><br>
<sub>With frame generation on NVIDIA graphics cards.</sub><br>
<code>Windows</code>
</td></tr></table>

<table><tr><td>
<b>Linux app</b><br>
<code>Linux</code>
</td></tr></table>

<table><tr><td>
<b>Turn the console off</b><br>
<sub>Automatically, when you stop playing.</sub><br>
<code>All</code>
</td></tr></table>

</td>
<td valign="top">

<table><tr><td>
<sub>#1</sub> <b>Testing on real devices</b><br>
<sub>Many recent features pass automated checks but haven't been tried by hand yet.</sub><br>
<code>All</code>
</td></tr></table>

<table><tr><td>
<sub>#2</sub> <b>Lag test against Sony's app</b><br>
<sub>A 240 fps camera, measured the same way on both.</sub><br>
<code>Mac</code>
</td></tr></table>

<table><tr><td>
<sub>#3</sub> <b>First public release</b><br>
<sub>Notarized Mac app, TestFlight on iPad and iPhone, Obtainium on Android.</sub><br>
<code>Mac</code> <code>iPad</code> <code>iPhone</code> <code>Android</code>
</td></tr></table>

<table><tr><td>
<sub>#4</sub> <b>Play over the internet</b><br>
<sub>Built everywhere. First real run: 1080p60, no dropped frames. Next: mobile data, and starting a game from the apps.</sub><br>
<code>Mac</code> <code>iPad</code> <code>iPhone</code> <code>Android</code>
</td></tr></table>

<table><tr><td>
<sub>#5</sub> <b>Save a screenshot</b><br>
<sub>From the apps. The <code>rp</code> command line can already.</sub><br>
<code>All</code>
</td></tr></table>

<table><tr><td>
<sub>#6</sub> <b>Android catches up</b><br>
<sub>Microphone and the Play widget.</sub><br>
<code>Android</code>
</td></tr></table>

<table><tr><td>
<sub>#7</sub> <b>Android TV</b><br>
<sub>Older 32-bit boxes, and leaving a game with only a controller.</sub><br>
<code>Android TV</code>
</td></tr></table>

<table><tr><td>
<sub>#8</sub> <b>Smoother picture on iPad</b><br>
<sub>Fewer dropped frames.</sub><br>
<code>iPad</code>
</td></tr></table>

<table><tr><td>
<sub>#9</sub> <b>Couch co-op</b><br>
<sub>A second controller as a second player on the same stream.</sub><br>
<code>All</code>
</td></tr></table>

<table><tr><td>
<sub>#10</sub> <b>Pair from your phone</b><br>
<sub>Scan a code and sign in on a phone instead of typing a password on a TV.</sub><br>
<code>Android TV</code> <code>Apple TV</code>
</td></tr></table>

</td>
<td valign="top">

<table><tr><td>
<b>Picture in Picture</b><br>
<sub>Keep the game in a small window while you use other apps.</sub><br>
<code>iPad</code>
</td></tr></table>

<table><tr><td>
<b>Picture in Picture fix</b><br>
<sub>A freeze when leaving full screen.</sub><br>
<code>Mac</code>
</td></tr></table>

<table><tr><td>
<b>Keyboard and mouse</b><br>
<sub>On and off with ⌘K, with a guide that shows which key is which PS5 button.</sub><br>
<code>Mac</code>
</td></tr></table>

<table><tr><td>
<b>Button remapping</b><br>
<sub>Matching Mac and iPad.</sub><br>
<code>Android</code>
</td></tr></table>

<table><tr><td>
<b>Fewer lost button presses</b><br>
<sub>A protocol fix for fast taps, waiting on a test with the console.</sub><br>
<code>All</code>
</td></tr></table>

</td>
<td valign="top">

<table><tr><td>
<b>Mac</b><br>
<sub>Keyboard and mouse in a game, Picture in Picture, the Play widget.</sub>
</td></tr></table>

<table><tr><td>
<b>iPad</b><br>
<sub>Button remapping, holding Menu as the PS button, the microphone.</sub>
</td></tr></table>

<table><tr><td>
<b>iPhone</b><br>
<sub>The iPad app on iPhone, locked to landscape while you play. Only tried in the simulator.</sub>
</td></tr></table>

<table><tr><td>
<b>Android</b><br>
<sub>Smoother motion, stream stats, a DualSense controller, even pacing on 90 and 120 Hz screens.</sub>
</td></tr></table>

<table><tr><td>
<b>Android TV</b><br>
<sub>Installing and playing on a real TV or SHIELD.</sub>
</td></tr></table>

<table><tr><td>
<b>Diagnostics report</b><br>
<sub>Settings › Help on every app, with the last crash.</sub>
</td></tr></table>

<table><tr><td>
<b>PS4</b><br>
<sub>Everything. Only a PS5 has been tested.</sub>
</td></tr></table>

<table><tr><td>
<b>Internet play in the apps</b><br>
<sub>On any device, and over mobile data. So far only the <code>rp</code> command line on a Mac.</sub>
</td></tr></table>

<table><tr><td>
<b>Passkey sign-in</b><br>
<sub>A PlayStation account that uses a passkey instead of a password.</sub>
</td></tr></table>

</td>
</tr>
</table>

### Want to help?

Pick a card in **Needs testing**, try it on your device, and [open an issue](https://github.com/thevrus/couchjet/issues/new) with what happened. A diagnostics report from Settings › Help makes it much easier to fix.
