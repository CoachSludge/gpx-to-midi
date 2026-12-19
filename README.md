# Guitar Pro to MIDI Converter

A standalone, offline-capable HTML page that converts Guitar Pro tablature to Standard MIDI File (SMF) Type 1. Conversion happens entirely in the browser.

## Usage

1. Download [index.html](https://raw.githubusercontent.com/CoachSludge/gpx-to-midi/main/index.html) (save the file, rather than copying the displayed source), or clone/download this repository.
2. Open `index.html` in a current desktop browser. No installation, build, server, API key or internet connection is necessary. For VS Code Live Server, open the repository root and use **Go Live**; the same file also works when opened directly.
3. Choose or drag in a Guitar Pro file.
4. Click **Convert & download MIDI**. The resulting `.mid` file downloads under the original filename.
5. Import the MIDI into your DAW (for example FL Studio, REAPER, Ableton Live or Logic Pro) and assign instruments to its tracks.

The MIDI includes the original score track names and instrument-name metadata, note and timing data, tempo/time signatures, instrument program changes and supported performance effects. Reconvert older exports to include the new names. In FL Studio, use the Piano roll MIDI import dialog to select the track. Display of embedded names depends on the DAW/import mode; if your version still displays numbers, the converter lists names in MIDI track order. MIDI does not contain recorded audio, guitar amp settings or the original instrument sounds. Not every Guitar Pro articulation can be represented exactly in standard MIDI.

### Input formats

| Extension | Guitar Pro version |
| --- | --- |
| `.gp3` | 3 |
| `.gp4` | 4 |
| `.gp5` | 5 |
| `.gpx` | 6 |
| `.gp` | 7 and 8 |
| `.gp6`, `.gp7`, `.gp8` | Accepted alternate extensions; actual file contents must be a supported Guitar Pro format |

Extensions are case-insensitive. Renaming a file does not convert it to another file format.

## Hosting

Copy **only `index.html`** to any static web directory (e.g. `/apps/gpx-to-midi/index.html` on your Caddy site). It uses no external scripts, fonts or runtime services. It can also be hosted using GitHub Pages (branch `main`, root directory); `.nojekyll` is included. There is no need for Vercel.

## Implementation and credits

The original SvelteKit/Vercel project is retained under [legacy/](legacy/) for reference. It is not needed to run the new page. The old extension allowlist also now includes `.gp3` and `.gpx`; its remote API is not part of this repository, and its behavior has not been verified.

The new page embeds the UMD build of [alphaTab 1.7.1](https://github.com/CoderLine/alphaTab/tree/v1.7.1), which reads the score and generates Standard MIDI File Type 1 without a backend. The library is licensed under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). The corresponding library source is available at the version tag linked above. Copyright and license notices are preserved in the embedded script. Three HTML closing tags inside an embedded JavaScript string are escaped (without changing the string value) to prevent Live Server and similar tools from injecting their reload scripts into the library. The application code is covered by this repository's MIT license.
