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

# TODO
- [/] Finish midi reading
- [x] Check actual midi messages for note on/off type
- [ ] Allow reading from midi files with [midly](https://docs.rs/midly/latest/midly/)
- [x] Color configuration via a config file
- [ ] More GUI elements to control (e.g. recording to file)
- [ ] option, to pass midi through
- [ ] save to midi file (also midly)
- [ ] Color pressed keys on the keyboard as well

## Cli flags
What cli flags should pianotes support?
- colors
    - color config file for reading from
- passthrough
    - to pass midi to output after receiving it
