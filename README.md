# Useless Gadgets

A collection of small, independent projects, included here as Git submodules.

## Projects

| Project | Description |
| --- | --- |
| [MenuClocks](https://github.com/vincy-cheng/menuclocks) | A native macOS menu bar world clock built with SwiftUI and AppKit. Requires macOS 13 or newer. |
| [Command Copier](https://github.com/vincy-cheng/command-copier) | A desktop app for organizing, searching, and copying shell commands. |
| [Media Fetcher](https://github.com/vincy-cheng/media-fetcher) | A desktop app, web UI, and CLI for downloading audio and video in multiple formats. |
| [Photos Backup](https://github.com/vincy-cheng/photos-backup) | A macOS app that backs up original photos and videos from Apple Photos to a folder you choose. Requires macOS 26 or newer. |

See each project’s README for usage, build instructions, and requirements.

## Clone

```sh
git clone --recurse-submodules https://github.com/vincy-cheng/useless-gadgets.git
cd useless-gadgets
```

If you already cloned this repository:

```sh
git submodule update --init --recursive
```

## Update a submodule

Each submodule is pinned to a specific commit. To use the latest commit from MenuClocks' default branch:

```sh
git submodule update --remote menuclocks
git add menuclocks
git commit -m "chore: update menuclocks"
```

Make code changes and commits in the individual project repository, then update the submodule reference here.

## License

[MIT](LICENSE) covers this collection’s own files. See each project repository for its license.
