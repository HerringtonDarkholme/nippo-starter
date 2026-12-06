# nippo starter

A video project for [nippo](https://herringtondarkholme.github.io/nippo/), the video library
for [hd](https://github.com/HerringtonDarkholme/hd-lang): a five-second video, a title over a
ribbon of light and a frame counter, in its own font, with tests. A video is an hd program, and
every frame is a function of time, drawn on the GPU.

## Start

You need [hd](https://github.com/HerringtonDarkholme/hd-lang) 0.0.10 or later, `ffmpeg`, and a
GPU (Metal, Vulkan or DX12).

```sh
hd new -t HerringtonDarkholme/nippo-starter my-video
cd my-video
hd fetch      # nippo, and its prebuilt renderer for this machine
hd test
hd run --release -- render hello --out hello.mp4
```

Or press **Use this template** on GitHub, clone your copy, and start from `hd fetch`.

`hd fetch` downloads nippo and the renderer built for your machine (macOS on Apple silicon and
Intel, Linux on x86_64 and arm64), checks it against the release's checksums, and records its
hash in `hd.sum`. Commit `hd.sum`: later downloads must match it.

<details>
<summary>With hd 0.0.9</summary>

hd 0.0.9 can't download the renderer, so nippo's installer does:

```sh
curl -fsSL https://raw.githubusercontent.com/HerringtonDarkholme/nippo/main/install.sh | sh -s my-video
```

</details>

## Work on it

```sh
hd run --release -- list                                     # the videos
hd run --release -- check hello                              # the video's checks and shaders
hd run --release -- still hello --at 2000 --out frame.png    # one frame, at 2 s
hd run --release -- sheet hello --every 500 --out sheet.png  # a frame every 500 ms
hd run --release -- render hello --out hello.mp4             # the video
```

Look at a frame or a sheet after each change; render when the frames are right.

| File | What |
| --- | --- |
| `src/hello.hd` | the video: its scene, its fonts, its project, and tests |
| `src/main.hd` | the command line: nippo's commands over the videos it lists |
| `hd.toml` | the nippo dependency, and what the program may reach |
| `hd.sum` | the hashes of nippo and its renderer; commit it |
| `fonts/` | Figtree, the font the text names, and its license |

To add a video, write `src/intro.hd` with its own `project()` and list it in `src/main.hd`:
`command_line!([hello.project(), intro.project()])`. Fonts, images, footage, sound and SVG are files
of the project, read once before the first frame:
[getting started](https://herringtondarkholme.github.io/nippo/docs/getting-started.html) shows how,
and the [design](https://herringtondarkholme.github.io/nippo/docs/design/index.html) covers the API.

## With an AI agent

Install the skills for hd and nippo, then ask for the video you want:

```sh
npx skills add HerringtonDarkholme/hd-skill
npx skills add HerringtonDarkholme/nippo
```

[AGENTS.md](AGENTS.md) tells an agent how to work in this project.
