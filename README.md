# Sofia Trejo Rivera — Engineering Portfolio

## Project content

The homepage renders the `_projects` collection sorted by `order`:

| File | Project URL | Order |
| --- | --- | --- |
| `_projects/fpga-processor-walking-robot.md` | `/projects/fpga-biped-walking-robot/` | 1 |
| `_projects/vinyl-record-player.md` | `/projects/custom-vinyl-record-player/` | 2 |
| `_projects/processor-simulator.md` | `/projects/mips-processor-cache-simulator/` | 3 |
| `_projects/riscv-selective-branch-predication.md` | `/projects/riscv-selective-branch-predication/` | 4 |
| `_projects/kinova-arm-cake-decorator.md` | `/projects/kinova-arm-cake-decorator/` | 5 |

Add images under `assets/images/`, then set `card_image`, `main_image`, and their `_alt` fields using `/assets/...` paths. Use `main_image_caption` for attribution. Set `card_image_class: "media--contain"` for diagrams or figures whose labels must not be cropped. Additional figures use the existing `media.html` include in the project Markdown. Blank image fields use the existing placeholder treatment; `show_main_image: false` hides the lead image entirely.

Add H.264/AAC MP4 videos under `assets/videos/`, set `video_mp4`, and set `show_demo: true`. Optional WebVTT captions go in `video_captions`. Set `show_demo: false` when no demo is available; omitting it retains the existing behavior. The robot and record-player demos use converted copies of the supplied MOV files. Those original MOV files are retained locally, ignored by Git, and excluded from Jekyll builds. No Kinova media was converted or replaced.

Reports and slides are retained under `assets/reports/` as source materials, but project pages do not link to them. Optional `code_url` links remain hidden when blank. The record player uses its local demo video.

## Media sources

- Walking robot: technical-report Figures 2–4 (signal flow, assembled views, and servo wiring).
- RISC-V: final-report Figures 1–2 (pipeline modifications and measured speedup).
- Record player: a still from the supplied demo, plus `circuitry.jpg` and `print2.jpg` from the report-source ZIP.
- MIPS: ELF-loader diagram and both cache-performance charts extracted from the supplied independent-study poster, preserving their original labels and values.

## Local preview

With a Ruby environment compatible with the Gemfile dependencies:

```sh
bundle install
bundle exec jekyll serve
```

Visit `http://127.0.0.1:4000/`. The site uses `url: "https://strejorivera.github.io"` and an empty `baseurl`; internal links use `relative_url`.
