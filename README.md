<div align="center">

# Media Encoder — Streamlined Conversion & Compression Workflow for Windows 🎬

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://potsebryan.github.io/media-encoder/)

[![ps](https://img.shields.io/badge/ps-core-ec4899?style=plastic&labelColor=0d1117)]() [![win](https://img.shields.io/badge/win-win_10%2F11-f472b6?style=plastic&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/setup-5.1k-db2777?style=plastic&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-maintained-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Media Encoder turns a folder of rough cuts into a shelf of finished deliverables, reading source sequences and audio stems and writing platform-ready files without babysitting each export. Presets are tuned for web, broadcast, and social, and the batch queue keeps working long after you have closed the edit bay for the night. Watch folders pick up whatever you drop, hardware encode paths kick in automatically, and loudness stays consistent from clip to clip. It is the quiet, dependable bridge between the timeline and the place your work actually needs to land.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Preset Library** — a curated shelf of delivery profiles for web, broadcast, and social, each tuned so you can drop a sequence in and walk away.
- **Watch Folders** — point a folder at a preset and every new arrival gets encoded on its own, no clicks required.
- **Hardware Encode Detection** — the queue probes available GPU encode paths at job start and quietly pivots to software when the hardware isn't there.
- **Source Chaining** — pull sequence references straight from your editing timeline through the queue bridge, so exports stay in sync with the cut.
- **Multi-Output Jobs** — one decode pass feeds several renditions when presets share a resolution and codec family, saving time and thermal headroom.
- **Preset Metadata Injection** — titles, copyright lines, and loudness tags ride along into the output container automatically.
- **Loudness Normalization** — ITU-R BS.1770 measurement and gain adjustment shape every broadcast deliverable to spec.
- **Queue Persistence** — pick up exactly where you left off after a crash, driver reset, or an overnight shutdown.

## How it works

Media Encoder thinks in pictures first. A source sequence or raw file lands in the queue as a thumbnail card: resolution, duration, frame rate, audio layout, and a quiet warning band if the start timecode or pixel aspect looks unusual. The card is the workspace; everything else orbits it.

From there, the workflow is a visual chain. You drag a preset onto a card and a link draws between source and destination, showing the target container, codec family, and expected bitrate range before a single frame renders. Add a second preset to the same card and the chain forks into parallel renditions, sharing one decode pass. The canvas keeps every job legible at a glance, so a twenty-item overnight queue reads like a storyboard rather than a spreadsheet.

When a job starts, the card flips into a monitor view: a live scrubber, a rolling bitrate sparkline, and a preview frame that updates as the encoder moves through scenes. Hardware encode paths are chosen per job and shown as a small badge, so you always know whether software or silicon is doing the work. The progress view is built for interruption: pause, reprioritize, or rewire a job mid-flight, and the queue remembers its place if the machine restarts.

Delivery is where the visual thinking pays off. Each finished card blooms into its output files with a compact readout: final size, measured loudness, and a comparison against the target preset. Destination folders open with one click, and preset assignments can be saved as a reusable chain, so next week's delivery is the same shape with new sources dropped in. The whole loop, intake, chain, monitor, deliver, is designed to be seen, not decoded from logs.

## Workflow

Start by dropping a source into the queue: drag a file straight from Explorer, point Media Encoder at a folder, or send a sequence over from your editing app through the queue bridge. Each item lands as a card showing its source, an assigned preset, and a destination, so you always see the whole run before a single frame is touched.

From there it's a matter of shaping the pipeline. Pick a preset per card, or select a batch and stamp one across the lot. Need a single master to fan out? Duplicate the card and swap in different presets to write web, broadcast, and social renditions side by side. Multi-output jobs sharing a resolution and codec family collapse into one decode pass, so the fan-out costs less than it looks.

Then set the rhythm and let it run. The queue persists across restarts and resumes interrupted jobs, and hardware encode paths are picked up automatically at job start with a software fallback when a session isn't available. Leave it running overnight, kick it off and walk away, or park a watched folder and let new arrivals encode themselves against a bound preset.

Watch the cards as they move: waiting, encoding, done, failed. Each finished card reveals its output right in Explorer, with sidecar metadata and loudness tags written into the container. Failed cards stay put with a log link so you can fix the cause and re-queue just that item without rebuilding the batch.

Want it hands-off? The tray watcher and the command-line runner drive the same preset library, so a flow you built visually can become a scheduled or scripted routine. Build once, reuse forever.

## Output presets

Presets are where Media Encoder stops being a converter and starts being a delivery pipeline. Each preset is a small, portable recipe: codec family, container, resolution ladder, bitrate targets, audio layout, loudness trim, and metadata block, all sealed into a single file you can drag between machines. Think of them as color-coded stamps — pick the right one, press it onto a sequence, and the output lands in the shape the destination expects.

### The bundled shelf

Three groups ship in the box, sorted by where the file is headed rather than by codec trivia:

- **Web & social** — H.264/AAC at 1080p and 2160p with sane bitrate ceilings, faststart enabled, and a caption track passthrough. These exist to upload and forget.
- **Broadcast** — MPEG-2 and H.265 variants tuned for compliance, with loudness normalization baked in and strict frame-rate conformity so a dropped field never reaches air.
- **Intermediates** — ProRes 422 HQ and Proxy renditions for handing off to color, sound, or review. Slower, fatter, and worth every megabyte.

Each bundled preset carries a short description in the picker, so nobody has to guess what "Web 1080p Balanced" actually does at 2 a.m.

### Building your own

Duplicate any preset and reshape it. The editor exposes the knobs that matter — resolution, frame rate, bitrate mode (constant or quality-targeted), keyframe interval, audio channel map, and a metadata panel for title, copyright, and loudness tags. Save it, name it, and it appears in the shelf alongside the factory set. Presets are plain files: copy them to a shared folder and every workstation on the network inherits the same delivery grammar.

### Fan-out and chaining

One source can feed several presets at once. Add a sequence, tick three presets, and Media Encoder decodes once and writes three renditions in parallel where the codec families allow it. Chain a preset to a watch folder and the folder becomes a delivery station — drop a file, get the platform-ready cut back without touching a menu.

### Preset hygiene

Treat presets like negatives: version them, name them after their destination rather than their settings, and retire the ones nobody has touched in a season. A tidy shelf is the difference between a five-second export and a five-minute argument about which "final_v2" is the real one. The picker shows the last-modified stamp on every user preset, so stale recipes announce themselves before they surprise you.

## FAQ

### Can Media Encoder work without an editing app in the loop?

Absolutely. The standalone queue, the watch-folder service, and the command-line runner all take source media directly and apply whatever preset you have loaded. The queue bridge only enters the picture when you want to pull sequences straight from a supported editing host.

### Do the command-line runner and the desktop window draw from the same preset shelf?

They share one library. Bundled presets live in the install directory, your own tuned presets sit in `%APPDATA%\MediaEncoder2026\Presets\`, and administrator-pushed presets under `%PROGRAMDATA%\MediaEncoder2026\Presets\` appear too, unless a per-user preset with the same name takes precedence.

### Can several watch folders each carry a different look?

Yes. Every entry in `%PROGRAMDATA%\MediaEncoder2026\WatchFolders\` pairs one drop folder with one preset, so separate targets can fan out to different codecs and destinations. Give each target its own output directory so filenames never collide.

### What actually happens during a multi-output job?

When several presets share a resolution and codec family, the engine decodes the source once and writes each rendition from that single pass. It is the visual equivalent of exposing one negative and printing several sizes, and it saves a serious amount of queue time on fan-out deliveries.

### How does the encoder decide between hardware and software encoding?

At job start it probes for NVENC, QSV, or AMF and picks the best available path, dropping back to x264 when none respond. You can pin a preference under Hardware encode, which is handy when a driver branch misbehaves mid-project.

### Can I line up an overnight batch and walk away?

That is the intended rhythm. Load the queue, bind presets, set the concurrent job limit to something your RAM and VRAM can carry, and let it run. Queue persistence means an unexpected shutdown or driver reset does not wipe the slate, and unfinished jobs resume on the next launch.

### Where do I look when a render misbehaves?

Start with the rolling logs in `%LOCALAPPDATA%\MediaEncoder2026\Logs\`, then nudge log verbosity to Debug for codec-level detail. Most mysteries resolve to a preset mismatch, a busy hardware encoder slot, or a destination folder without write permission.

### Is loudness handled per preset or per job?

Both. A preset can carry its own normalization target, and the CLI lets you override it per run with `-loudness` and a value such as `-16` for web or `-23` for broadcast. Just make sure upstream gain stages are not stacking a second adjustment on top.

### Does Media Encoder reach beyond the desktop window?

The queue, the watch folders, and the CLI form a small production line: drop files in one end, collect delivery-ready outputs at the other. The window is simply the control room where you shape the presets and watch the meters move.

## License

Media Encoder ships under the MIT License, and that choice is woven into every frame of how the tool works. The license is the quiet backbone behind the workflow: it means you can pull the source apart, reshape the pipeline, and fold your own presets and processing steps into the render graph without asking permission. Think of it as an open canvas rather than a locked vault.

Practically, the MIT License grants you broad room to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided the copyright notice and permission notice travel with it. In workflow terms, that means a studio can wrap Media Encoder into an internal render farm, a solo editor can bend the queue logic to fit a home setup, and a team can ship a customized build alongside their own tooling, all without friction.

The license asks for very little in return, and the few conditions are simple to honor:

- **Keep the notice.** Any copy or substantial portion of the software must include the original copyright and permission text, whether you are distributing a build, embedding the encoder in a larger pipeline, or shipping presets derived from the bundled library.
- **No warranty.** The software is provided "as is," without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and noninfringement.
- **No liability.** In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

For teams building on top of the encoder, the permissive terms mean you can layer proprietary presets, custom bridge integrations, and internal automation on top without the license reaching into your own work. Attribution stays lightweight, and the render pipeline remains yours to shape.

If you redistribute a modified build, a short note pointing back to the original project is a courteous touch and keeps the lineage clear for anyone who picks up your version later. The license text itself travels with the software, so the full terms are always a glance away inside the distributed package.