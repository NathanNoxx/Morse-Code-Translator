MORSE CONVERTER - README
========================

A small offline tool: type text, get Morse code, play it as sound, save it
as an audio file. Nothing is installed, nothing connects to the internet,
nothing is saved anywhere.


QUICK START
-----------

1. Unzip this folder anywhere (the Desktop is fine).
2. Double-click "Start Morse Converter.bat".
3. Your browser opens with the tool. That's it.

Keep the black console window open while you use the tool - closing it
stops the server. Nothing bad happens when you close it, just start the
.bat again next time.

If Windows shows "Windows protected your PC" when you run the .bat: that is
the standard warning for files that arrived from another computer. Click
"More info" and then "Run anyway". The tool has no internet access at all,
and all of its code is in this folder if you want to check.


WHAT IT DOES
------------

- Converts up to 1000 words into Morse code, live as you type.
- Letters with no Morse equivalent (emoji and such) are skipped and listed
  under the text box.
- Plays the Morse audio with the speed, tone, volume and spacing you pick.
- Exports the audio as WAV, MP3, FLAC or OGG.


THE AUDIO FORMATS
-----------------

WAV    The exact sound the tool plays. Big, but plays everywhere.

MP3    Much smaller, plays everywhere. Encoded with the lamejs library,
       which is the only third-party piece of code in this project.

FLAC   Lossless like WAV, but typically half the size for this kind of
       audio (much less for long texts with lots of silence).

OGG    The same FLAC audio inside an Ogg container. Plays in Chrome,
       Firefox, VLC, foobar2000 and most modern players. If some player
       refuses it, use WAV or MP3 instead.

All audio is mono, 44100 Hz. Long texts make long files - the tool shows
the expected audio length before you play or download anything.

One small note on MP3: players add about 25 ms of silence at the start.
That's normal MP3 behavior, not a bug in the audio.


SETTINGS
--------

Speed    Words per minute, 5 to 40 (the PARIS standard).

Tone     The beep frequency in Hz, 300 to 1200. 600 is the usual choice.

Volume   Loudness of playback and exported files.

Spacing  Extra room between letters and words - useful while learning.
         1x is standard spacing.

Buttons:
- Clear        empties the text box.
- Reset        puts the sliders back to their defaults.
- Copy         copies the Morse code to the clipboard.
- Play         generates and plays the audio. The player that appears
               underneath has the usual pause / seek controls.


HOW IT WORKS
------------

"Start Morse Converter.bat"
    Runs server.ps1 with PowerShell (built into Windows since forever).

server.ps1
    A minimal web server. It listens on 127.0.0.1 - your own machine only,
    nothing on your network or the internet can reach it - and hands the
    files in the "site" folder to your browser. It serves nothing outside
    that folder, and it keeps no logs.

site/
    The actual application: plain HTML, CSS and JavaScript. Everything
    happens in your browser, in memory.

    site/index.html        the page
    site/style.css         the looks
    site/js/morse.js       Morse table, text conversion, timing
    site/js/audio.js       sound generation, WAV and MP3 writing
    site/js/flac.js        FLAC and OGG writing (hand written, no library)
    site/js/app.js         buttons, sliders, downloads
    site/lib/lame.min.js   the MP3 encoder (third party, see below)

The app refuses to load anything from the network - there's a content
security policy in index.html that blocks it, so it can't "phone home"
even by accident.


PRIVACY
-------

- No internet access. No cloud, no accounts, no update checks, no
  analytics, no tracking, no telemetry.
- No logs of any kind. The server doesn't record requests.
- Nothing is written to disk - not your text, not settings, not audio.
  If two people share a computer, one cannot see what the other typed.
  Close the tab and everything is gone.
- The server only answers your own browser, on your own machine.


SHARING
-------

Zip the whole folder (or pass along the zip you received) and the other
person unzips it and double-clicks the .bat. No installation, no setup,
works offline.

Made for Windows 7 and newer. On a Mac or Linux, any static file server on
the "site" folder works too (for example: cd site && python3 -m
http.server 8177).


TROUBLESHOOTING
---------------

"The browser didn't open"
    Open http://127.0.0.1:8177 yourself (the console window shows the
    exact address; the server also tries 8178, 8179 and so on if a port
    is busy).

"PowerShell is disabled"
    Some company laptops block scripts. Your IT department can allow it.
    Or run any static file server on the "site" folder - the app itself
    doesn't care how the files reach the browser.

"Audio doesn't play"
    Check the volume slider isn't at 0, and that your browser isn't muted.

"Nothing happens when I click Play"
    If the text contains no Morse-encodable characters, there is nothing
    to play. The tool tells you so under the text box.


CREDITS AND LICENSES
--------------------

The MP3 encoder is lamejs (https://github.com/zhuker/lamejs), the JavaScript
port of LAME, used under the LGPL. It is included unmodified as a separate
file (site/lib/lame.min.js) so it can be swapped out or removed; its license
notes are in site/lib/lamejs-LICENSE.txt.

The FLAC and OGG encoders were written for this project from the public
format documentation (https://xiph.org/flac/documentation.html).

Everything else is plain, dependency-free code. Do whatever you like with
it.
