# 🎤 Encore

**Self-hosted karaoke for a room full of phones.** Everyone scans a QR code on the TV, queues songs from
YouTube or your own library, and sings along to word-timed lyrics on the big screen.

## How it works

```
   phones ──scan QR / queue songs──▶  Encore box  ──lyrics + video──▶  TV
                                     (core + optional worker)
```

- **The box** runs Encore on your home network: one container for core, plus an optional second container,
  the worker, that turns songs into karaoke tracks (strips the vocals and times the lyrics to the music).
- **Phones** are the remote. Scan to join with a name and a colour, no signup. Search, queue, reorder,
  and send cheers to the TV.
- **The TV** opens `/tv` in a browser and shows the join QR, who's up next, and the lyrics during each song.
- **The host** opens the host link the box prints at startup to manage settings, the library and `/metrics`.
  Rotation is fair by default: everyone's first pick before anyone's second.

Encore is built for a trusted home network. Read the
[Security section](https://github.com/EncoreKaraoke/Encore#security) before you run it anywhere else.

## Repositories

| Repo                                                      | What it is                                                                               |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [Encore](https://github.com/EncoreKaraoke/Encore)         | The app: server, phone and TV web clients, and the karaoke worker. Bun, SvelteKit, Python. |
| EncoreTV-Android _(private)_                              | A client for Google TV and Android TV.                                                   |

## Status and roadmap

Encore works end to end today: joining, the phone remote, the TV stage, making karaoke tracks,
word-timed lyrics, the saved library and key shift. See
[Status & roadmap](https://github.com/EncoreKaraoke/Encore#status--roadmap) in the Encore README.

**In progress: a full UI redesign** of the phone, host and TV screens, built on a new design system.
Follow it in the
[open `redesign` issues](https://github.com/EncoreKaraoke/Encore/issues?q=is%3Aopen+label%3Aredesign).

## Getting started

- **Run it:** the [Quickstart](https://github.com/EncoreKaraoke/Encore#quickstart) in the Encore README.
  `./dev.sh compose up` starts core on port 3000; `./dev.sh compose --stems up` adds the worker.
- **Contribute:** read [CONTRIBUTING.md](https://github.com/EncoreKaraoke/Encore/blob/main/docs/CONTRIBUTING.md).
  Every change starts with an [issue](https://github.com/EncoreKaraoke/Encore/issues).

## License

Encore is **source-available, not open source**: it uses the
[PolyForm Noncommercial License 1.0.0](https://github.com/EncoreKaraoke/Encore/blob/main/LICENSE), which
allows non-commercial use, including changing and sharing it. Third-party material keeps its own licence
(see [CREDITS.md](https://github.com/EncoreKaraoke/Encore/blob/main/CREDITS.md)). The files in this
`.github` repository are under the [Apache License 2.0](https://github.com/EncoreKaraoke/.github/blob/main/LICENSE).
