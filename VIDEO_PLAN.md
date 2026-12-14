# Video plan

> **How-to videos for the codbex products.** Each video shows one task from the first click to the
> result. The list is [`VIDEO_CATALOG.md`](./VIDEO_CATALOG.md): 66 videos in 9 series, one YouTube
> playlist per product on the codbex channel.

## 1. Decisions

| # | Decision | Date |
|---|---|---|
| 1 | **Method:** the same as the BusinessIntents user guide - one task per video, scripted scenes, recorded and composed by tools, captions always | 2026-12-14 |
| 2 | **Record once, on the home product.** Every video belongs to the one product that owns the feature and is recorded on that product's image, so the viewer sees that product's header | 2026-12-14 |
| 3 | **One playlist per product.** A product's playlist = its own series + *Platform basics*. **Atlas's playlist = every video**, plus two of its own | 2026-12-14 |
| 4 | **Helios is the Java pro-code product.** No JavaScript or TypeScript videos anywhere: server-side JS/TS is deprecated upstream in 15.x and removed in 16.0 | 2026-12-14 |
| 5 | **Phoebe and Kronos are out of scope for now.** Both run their own stacks and need their own recording setup | 2026-12-14 |
| 6 | **Hosting:** the codbex YouTube channel, not the BusinessIntents one | 2026-12-14 |
| 7 | **One release for all products before recording.** A scene that is shared across products only replays on the same platform version | 2026-12-14 |
| 8 | **Gaia has no playlist:** it has no user interface | 2026-12-14 |

## 2. What one video is

- **One task, one outcome, 1 to 4 minutes.** A product overview may run to 5.
- **A task a person actually has:** "connect a PostgreSQL database", "model a leave request
  process", "call a REST API on a schedule". Not one video per view or per menu item.
- **A shared mechanic gets one video**, in *Platform basics*, and every playlist reuses it.
- **Demo data only,** 1920x1080, fresh instance, one named demo project per series.
- **Captions always** (an `.srt` beside the video), English.

A feature that is not in the catalogue is not owed a video.

## 3. Playlists

| Playlist | Videos | Contents |
|---|---:|---|
| Atlas | 66 | all series |
| Helios | 18 | Platform basics + Pro-code Java |
| Hades | 13 | Platform basics + Databases |
| Oceanus | 10 | Platform basics + Documents |
| Hyperion | 16 | Platform basics + Processes |
| Iapetus | 15 | Platform basics + Integrations |
| Rhea | 20 | Platform basics + Model and generate |

Hades and Oceanus have no Workbench, so the Workbench-specific basics (B2, B3, B4, B6) are left out of
those two playlists. See the "In" column of the catalogue.

## 4. How a video is made

The toolchain is the BusinessIntents one (`businessintents-user-guide/videos/`): a scene file says
what happens on screen and what the voice says, `studio.js` plays it on a fresh instance and
records it, `tts.py` speaks the lines (local Kokoro voice), `compose.js` builds the video, the
silent version and the subtitles, and `describe.js` writes the storyboard and the YouTube texts.
Nothing is clicked by hand, so any video can be recorded again and comes out the same.

What changes for codbex:

- **The instance under the recorder is a product image** (`ghcr.io/codbex/codbex-<product>`) at the
  common release, not a BusinessIntents solution.
- **The scenes drive the IDE**, not a generated application: perspectives, editors, Publish. The
  selectors are the IDE's, so the scene helpers for the Workbench are new.
- **Fixture projects** (a small Java project, a sample `.bpmn`, a sample route, a sample
  `app.intent`) live beside the scenes and are imported by the scene's setup, never typed live
  unless typing is the point of the video.

The scenes, tools, subtitles and texts are committed; the video files live on the codbex Drive and
on YouTube, never in git. One current version of every video: a re-recording replaces it in place.

## 5. Order of work

| Step | Content | State |
|---|---|---|
| P0 | Unify all products on one release; Helios ships the Java engine and drops JavaScript | in progress |
| P1 | Toolchain: Workbench scene helpers, product image switch, fixture projects | |
| P2 | Platform basics (8) + Atlas overview (2) | |
| P3 | Databases / Hades (9) + Model and generate / Rhea (12) | |
| P4 | Processes / Hyperion (8) + Integrations / Iapetus (7) | |
| P5 | Pro-code Java / Helios (10) + Documents / Oceanus (6) + Operate (4) | |

Uploads are limited to 10 a day until the channel has its advanced features enabled.

## 6. Status

Status (`to do`, `described`, `recorded`, `published`) is kept in the catalogue row.
