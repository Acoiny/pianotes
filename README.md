# pianotes

![running pianotes](./images/pianotes.gif)

Piano visualizer that runs in the terminal. Written in `rust`.

> [!NOTE]
> This project is heavily inspired by [pianoroll](https://github.com/bahamas10/pianoroll),
> made by the incredible [Dave Eddy](https://github.com/bahamas10).

# Playing a midi-file
Currently midi-files can be played using `aplaymidi` which is part of the
alsa-utils.
```sh
# list available ports
$ aplaymidi -l
# play a midi file on port 14:0
$ aplaymidi -p 14:0 music.mid
```

If you want to be able to hear the midi-file as well, you need a separate
program. On Arch-Linux you can simply install [vmpk](https://vmpk.sourceforge.io/)
with `sudo pacman -S vmpk`.

# TODO
- [x] Finish midi reading
    - [x] Check actual midi messages for note on/off type
- [ ] Allow reading from midi files with [midly](https://docs.rs/midly/latest/midly/)
- [x] Color configuration via a config file
- [ ] More GUI elements to control (e.g. recording to file)
- [ ] option, to pass midi through
    - maybe unneeded, as the other device/program can simply listen to the same midi port
- [ ] save to midi file (also midly)
- [/] Color pressed keys on the keyboard as well
    - [ ] Add color to bottom of accidentals

## Cli flags
What cli flags should pianotes support?
- colors
    - color config file for reading from
<!-- - passthrough -->
<!--     - to pass midi to output after receiving it -->
