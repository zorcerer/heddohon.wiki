# What "high-resolution" can and cannot mean in a browser

Heddohon does the parts it controls properly: the original bytes are streamed
end to end with no transcoding unless you ask for it, and playback runs through
a plain `HTMLAudioElement` rather than a Web Audio graph, unless the equaliser
is switched on (see [Equaliser and audio processing](#equaliser-and-audio-processing)).
An `AudioContext` opened at a fixed rate would convert every track to that rate.

What no browser-based player can do is claim bit-perfect output. The browser
hands decoded audio to the operating system mixer, which resamples to whatever
rate the output device is currently set to. There is no exclusive-mode or
WASAPI-style path from a web page. If you want true bit-perfect playback, you
need a native client with exclusive device access; Heddohon will get you the
untouched file and an honest label of what it is, which is the most a browser
can offer.

Similarly, "gapless" here means a **tight handoff**, not true gapless decoding.
The next track is buffered into a second audio element while the current one
plays, so the join does not wait on the network. The switch still happens at
the `ended` event, and `HTMLAudioElement` cannot decode across a track boundary
sample-accurately. A continuous DJ mix may still show a seam. An earlier version
started the second element a fraction of a second early to close that seam; what
that actually produced was two tracks at full volume at once, which is why it is
gone.

## Transcoding

The default is the file as it sits on disk. Settings can ask the music server to
convert it instead, to MP3, Opus or AAC at a chosen bitrate, and the quality
badge in the player turns that on and off. What arrives is then what the music
server produced: the badge stops reporting the file's own depth and rate and
names the codec and bitrate instead, since a `FLAC 24/96` label over a 192kbps
MP3 would be the one part of the interface that lies.

The conversion happens on the music server. Navidrome needs a converter
configured for the format asked for, and Jellyfin needs ffmpeg; a server that
cannot produce what was asked for answers with an error rather than with the
original, and the player reports that it could not load the track. The bitrate
is a ceiling rather than a promise, because a server configured lower will send
less.

From 0.6.0 one thing in a transcode is rewritten on the way. ffmpeg
gives each Ogg stream it writes a random serial number, carried in every page
under a checksum, so two conversions of one track to Opus differ in those
bytes. A browser keeps the part of a track it has fetched and asks for the
rest by range, and a track whose rest came from a second conversion ended
there or restarted. Heddohon writes a fixed serial into each page and
recomputes its checksum. The audio packets are passed on as they came.

Switching either way re-opens the current track at the position it had reached,
which means a short gap while the new stream is fetched. The URL carries the
mode for a reason: a browser caches a stream response per URL, so without it the
original file, already fetched and held, would answer the first request made
after transcoding was switched on. The server decides what to send from the
account's stored settings and never from that value.

**Crossfade** is the mode that does overlap them, and it is opt-in. The two gains
are `cos` and `sin` of the same quarter turn, so the sum of their squares is
constant across the fade: a linear pair would sum to one in *amplitude* instead,
which dips about 3 dB in the middle and is heard as a hole rather than a join.
The ramp runs on an interval rather than `requestAnimationFrame`, which is
throttled to a stop in a background tab, which is where an unattended queue
does its crossfading. The ramp only moves the two gains; advancing the queue
stays the job of the outgoing element's `ended` event, so the two cannot race.
With the equaliser switched on, the same two curves are scheduled as gains in
the Web Audio graph instead, and run on the audio thread.

Two tracks that follow each other on the same album (the next track on the
same disc, or track 1 of the next disc) get the tight handoff rather than the
fade, so a live album or a mix runs on as it was recorded. **Crossfade within
an album**, under the crossfade length, fades those too. It is off by default.

On an iPhone or iPad there is no crossfade unless the equaliser is switched
on. iOS leaves the level to the hardware buttons and ignores a volume set by
the page, so a ramp would start the next track at full level over the end of
the current one. The player detects this and makes the tight handoff instead,
and Settings says so under the crossfade length. Volume normalisation and the
sleep timer's fade work through the same volume, and do nothing there either.

## Karaoke

After 0.10.0 (on `dev` until the next release). A song played with its
vocals turned down to a tenth, made on your own server: nothing is sent
anywhere, and nothing needs a GPU. It is off until the server turns it on,
with `HEDDOHON_KARAOKE=true` or under Settings, Server, Features.

**Playing it.** A song's menu has **Play as karaoke**. The song plays with
its vocals turned down, and so does every track after it, until karaoke is
switched off. While it is on, the player shows **Karaoke** where the quality
badge is; pressing it plays the song as it is again, from the same point.
The menu of the song playing has **Karaoke** or **Stop karaoke**. It is
for the tab it was switched on in, and a reload plays songs as they are.

**How it is made.** The server reads the song with your own login, as
playback does, and never transcoded. ffmpeg decodes it to stereo at 44.1kHz,
the rate the model was trained at, so a file at another rate is resampled on
the server. The vocals are found by [Open-Unmix](https://github.com/sigsep/open-unmix-pytorch)'s
`umxhq` model (MIT), trained on MUSDB18-HQ, run in ONNX Runtime's
WebAssembly build in a worker thread. The model gives the vocals'
loudness at each frequency, in 93ms windows every 23ms; the vocals take the song's own
phase, and what is played is the song less 90 percent of them. The result
is a 16-bit WAV in the server's memory, sent in ranges, so seeking works as
it does on a file.

**How long it takes.** On one core of a desktop processor (measured
2026-12-08), about a sixteenth of the song's length: 15 seconds for a
4-minute song. The first song waits for that before it starts. Each next
track is started as the one before begins, so it is ready by its turn. One
song is made at a time for the whole server; a slower processor, such as a
Raspberry Pi's, takes several times as long.

**What it costs.**

| | |
| --- | --- |
| Processor | one core while a song is made |
| Memory while a song is made | about 95MB for the worker thread, plus the song as decoded, put together and made into karaoke (about 32MB a minute of song); all of it is given back 30 seconds after the last song |
| Songs held | 10.6MB a minute; each listener's two most recent, for 30 minutes after they were last played, 192MB in all |
| Longest song | 10 minutes |
| Network to the browser | 1411kbps, the WAV's rate, whatever transcoding is set to |
| Image size | 9MB for the model and 15MB for ONNX Runtime |

**What it finds.** The vocals as far as one model finds them. On four
60-second excerpts measured on 2026-12-08, it took 43 and 54 percent of the
sound of the two sung ones for vocals, and 1 and 5 percent of the two
instrumentals. It has not yet been judged by ear across a library. The level
is fixed at a tenth, so a singer still has a guide.

**Where it does not apply.** Radio stations, and a song cast to a
Chromecast or an AirPlay speaker, which is sent the file as it is.

## Equaliser and audio processing

Off by default. **Process audio in this browser**, under Settings, Playback,
Equaliser, routes both audio elements through a Web Audio graph:

- a gain for each element, which carries the track's ReplayGain and the
  crossfade;
- a preamp, lowered by the largest boost so a boosted band cannot push a
  full-scale track past full scale;
- a headphone correction, where one is chosen: one filter per line of its
  ParametricEQ.txt (see below);
- ten peaking bands at 31, 62, 125, 250, 500 Hz and 1, 2, 4, 8 and 16 kHz,
  one octave wide, each set within 12 dB either way, with the presets Flat,
  Bass, Treble, Vocal and Loudness;
- one gain for the volume, mute and the sleep timer's fade;
- one gain that goes to silence and back around a pause, a skip and a seek.

The switch and the bands are kept in the browser (`localStorage`), not on the
account: an equaliser is set for the headphones or speakers of one device.

### Visualiser

With audio processing on, **Visualiser** under the same heading draws a
spectrum of what is playing, from 40 Hz to 16 kHz on a log scale, at the foot of
the artwork in the player and along the foot of the living-room screen
(`/screen`). It reads an analyser on the graph after the bands and before the
volume, so it follows the equaliser and not the volume, and it adds nothing to
what is heard. Each theme draws it its own way: Terminal in block characters,
Phosphor as the segments of a dot-matrix display with peaks that hold, Liquid
as bars and Paper as a line. Off by default and kept in the browser with the
rest. It is not drawn while the system asks for reduced motion, and draws only
while it is on screen, the page is in front and something plays. With audio
processing off there is no graph to read, so it does not appear: a graph of its
own would resample the tracks as the equaliser's does.

What changes with it on:

- **The rate.** The graph runs at the output device's rate, the rate the
  browser converts a playing element to on its way to the system mixer in
  any case. The file is still streamed and decoded as it is.
- **Volume normalisation raises quiet tracks** as far as their peak value
  allows, where the element's `volume` can only lower them. A track without a
  peak value is not raised.
- **A pause, a skip and a seek fade.** The output goes to silence over 150 ms
  before the element is paused, moved or given the next track, and a track
  picked up mid-way comes back over 150 ms. An element stopped or moved
  mid-cycle cuts its waveform there, which is heard as a click. The seek bar
  moves at once and the sound follows 150 ms later; a track that ends by
  itself is not faded, so an album still runs on without a gap.
- **iPhone and iPad** apply the graph's gains, so the crossfade, normalisation
  and the sleep timer's fade work there. In the background they have a
  condition. iOS takes sound from a Web Audio graph for ambient sound, as a
  game's is, and suspends the graph when the page is no longer in front: up
  to 0.6.1, with the equaliser switched on, playback fell silent as soon as
  the installed app lost the screen or the phone locked, while the track's
  position went on. From 0.6.1-hotfix1 the page
  declares itself as playback (`navigator.audioSession.type`), with which the
  graph runs on in the background from iOS 17.5. Before 17.5 iOS suspends it
  all the same ([WebKit bug 261554](https://bugs.webkit.org/show_bug.cgi?id=261554)),
  and the sound comes back when the app is brought to the front. With the
  equaliser off the tracks play straight from the audio elements, which iOS
  has kept playing in the background since 15.4. Checked against WebKit's
  bug reports, and not yet on a device.
- **The audio output.** Chrome and Edge move the graph with
  `AudioContext.setSinkId`. Firefox has no such call, so with an output chosen
  the graph plays into a stream that a separate audio element sends to the
  output.
- **Casting** sends the receiver the stream itself, so a speaker or TV plays
  it without the equaliser. Casting with the graph on has not been tested on
  a Chromecast or an AirPlay speaker yet.

### Headphone correction

A correction is a preamp and up to 20 parametric filters that bring one
headphone's measured response to a target curve. The AutoEq project publishes
one for each of about 8,850 measurements, as a ParametricEQ.txt:

```
Preamp: -6.1 dB
Filter 1: ON LSC Fc 105 Hz Gain 6.4 dB Q 0.70
Filter 2: ON PK Fc 8800 Hz Gain 5.1 dB Q 1.42
```

`PK` becomes a `peaking` biquad, `LSC` a `lowshelf` and `HSC` a `highshelf`,
ahead of the ten bands, and the preamp is added to the graph's. A line marked
`OFF` is left out. A shelf has the slope the Web Audio API gives every shelf,
which is the Q of 0.71 AutoEq writes; a shelf written with another Q is built
with that slope all the same.

- **Import ParametricEQ.txt** reads a file in the browser. It contacts
  nothing, and takes a file from AutoEq, from Squiglink or written by hand in
  Equalizer APO's format.
- **Search headphones** is shown where the operator has set
  `HEDDOHON_AUTOEQ=true`. The server holds AutoEq's index and fetches it again
  once a day, so a headphone measured after this version was built is found
  without an update. One headphone is listed once per measurement, with who
  measured it and on which rig.
- A correction chosen from the database is asked for again once a day, so a
  measurement revised upstream replaces the copy in the browser.

While a correction is in use the ten bands and the preset are greyed and held
flat. A correction and its preamp are worked out for a flat signal ahead of
them, so bands on top would move the result off its target and could take it
past full scale. The bands keep their values and come back when the
correction is removed.

The correction is kept in the browser beside the bands. The published
profiles use one target per measurement; choosing another target is not
offered.

Measured on 1 October 2026 in Chromium 153, Firefox 155 and WebKit 26.6 with
`OfflineAudioContext` at 44.1 and 48 kHz: the graph with every band flat is
bit-exact against its input, and a 3 second crossfade changes the level by at
most 1.2e-5 between two samples (-98 dBFS), where the element path's 20 writes
a second change it by up to 0.026 (-32 dBFS).

Switching it off takes effect when the page is next loaded. Chrome and Safari
let an audio element join a graph only once (measured, issue #32), so until
then the page keeps playing through the graph with the bands flat. The graph
is suspended 30 seconds after a pause, and resumes on play. Ten bands cost
0.3% to 0.45% of one core for stereo at 48 kHz, measured on a desktop CPU in
Chromium, Firefox and WebKit.

Codec support is the browser's: Chromium and Firefox decode FLAC and ALAC
natively; DSD is not supported by any browser and will not play.

## Audio output

The speaker button to the right of the volume slider sends the sound to
another output: a USB DAC, headphones, a second sound card. It moves the
browser's stream to that device (`setSinkId`); the operating system's mixer
still sits in between, as described above, so it is a choice of device, not an
exclusive or bit-perfect path.

| Browser | How the output is chosen |
| --- | --- |
| Firefox | The button opens Firefox's own device picker. |
| Chrome, Edge | The button lists the outputs. The browser names them only once Heddohon may use the microphone, so "List outputs" asks for it; the stream is closed as soon as it opens and nothing is recorded. |
| Safari, iPhone, iPad | Not offered; the output follows the system. |

The control appears only over https or on localhost, which browsers require
for it. The choice is kept in that browser, since an output's id is different
on every computer, and a device that is missing at the next visit leaves the
sound on the system default. Firefox asks again after a reload.

In Chrome and Edge the list needs a microphone to ask about. A computer with
none connected cannot grant the permission, and the panel says so; the output
then stays on the system default, which the operating system's sound settings
choose. The panel also names the other two reasons the request fails: the
microphone blocked for the site in the browser's site settings, and a
`Permissions-Policy` header that disallows it (a reverse proxy may add its own,
which can replace the `microphone=(self)` Heddohon sends).

## Casting

"Cast…" at the end of the list of outputs the speaker button opens, or in
Safari and on iOS, which list no outputs, a cast button beside it, sends what
is playing to a speaker
or a TV on the network. It shows only where the browser offers one:

| Browser | What it casts to |
| --- | --- |
| Chrome on Android | Chromecast and Cast-enabled speakers, through the Remote Playback API |
| Safari on macOS, iPhone and iPad | AirPlay speakers and Apple TV |
| Chrome and Edge on the desktop, Firefox | nothing; the button is not shown |

The receiver fetches each track from Heddohon itself, from a signed address
that works without a cookie (`/cast/<token>`, described in `SECURITY.md`). It
fetches it from the address the page was opened at, so a Heddohon opened as
`http://localhost:3000` cannot be cast to a speaker: open it by an address the
speaker can reach, such as the machine's LAN address or the public one.

While casting, one audio element plays every track, since the receiver
follows the element it was chosen from. The next track is not buffered ahead
and there is no crossfade; each track starts when the receiver has fetched
it. What the receiver can decode is its own: a Chromecast plays FLAC up to
24-bit/96kHz, MP3, AAC and Opus; an AirPlay speaker plays what Safari hands
it. With transcoding on in Settings, the receiver is sent the transcode.

Casting was checked against a stand-in for the browser API in the test suite,
not against a Chromecast or an AirPlay speaker.
