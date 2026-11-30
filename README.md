# lbt — LibreTranslate CLI

A small command-line translator backed by a self-hosted [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) server running in Docker. Translation runs locally, so your text never leaves your machine. Two optional extras use online services: the Norwegian dictionary lookup (`lbtw`) queries [ordbokene.no](https://ordbokene.no), and the grammar check (`lbtc`) uses Claude through your Claude Code login. See below.

The CLI is pure Python standard library (no dependencies).

## Install

Requirements: Docker (Docker Desktop, OrbStack or Colima on macOS). The image runs natively on both Intel and Apple Silicon. Every method below puts `lbt`, `lbtn`, `lbte`, `lbtw` and `lbtc` on your PATH, so `lbtn God morgen` works from any folder.

**macOS / Linux (Homebrew)**

```bash
brew install nikolavetnic/tap/lbt
```

To upgrade, run `brew upgrade lbt`. To remove, run `brew uninstall lbt`.

**Windows (or anywhere with Python 3.9+): pipx**

```bash
python -m pip install --user pipx
python -m pipx ensurepath          # adds %USERPROFILE%\.local\bin to your user PATH
# open a new terminal, then:
pipx install git+https://github.com/NikolaVetnic/libretranslate-cli
```

To upgrade, run `pipx upgrade lbt`. To remove, run `pipx uninstall lbt`.

**From a clone (for development)**

```bash
python -m venv .venv
.venv/bin/pip install -e .         # Windows: .venv\Scripts\pip install -e .
```

Code changes take effect without reinstalling. If `pyproject.toml` changes (for example, new commands), run the install again.

**First start.** Run `lbt up` to start the container now, or let the first translation start it. The first start pulls the image (~1 GB) and downloads language models, which takes a few minutes. Models are stored in the `lt-models` Docker volume, so later starts take a few seconds.

> **Git Bash note:** `lbt` recognises Git Bash's terminal (mintty), so colors and interactive mode should work directly. If interactive mode doesn't respond, run it through `winpty`, e.g. `winpty lbtn`.

## On-demand server

The container only runs while you're using it:

1. **Starts on demand.** When a command needs the server and it's off, `lbt` starts the container. This takes about 4 seconds once models are downloaded. Later calls take about 0.5 seconds.
2. **Stops when idle.** Each use records a timestamp. A small background watcher process (`pythonw`, no window) stops the container after `LBT_IDLE_TIMEOUT` minutes (default 15) without use, then exits. A file lock ensures only one watcher runs.
3. **Uses little memory.** The server runs a single worker (`LBT_THREADS=1`) and uses about 250 MB of RAM with English and Norwegian loaded. LibreTranslate's default of 4 workers used about 1.5 GB.
4. **Never starts on its own.** The container has `restart: "no"`, so it doesn't come up when Docker starts.

`lbt status` shows whether the server is up and how long until it auto-stops. Only CLI usage counts as activity. If you use the web UI at http://localhost:5000, it may be stopped while you're still on the page.

Docker Desktop's *Resource Saver* mode (enabled by default) shuts down Docker's own Linux VM a few minutes after the last container stops. In practice, nothing keeps running between translations.

## Usage

```text
lbt "Good morning" -t nb            # translate, source language auto-detected
lbt -s en -t nb "How are you?"      # explicit source language
echo "Hei verden" | lbt -t en       # translate piped text
lbt -F notes.txt -t nb > notat.txt  # translate a file
lbt -t nb                           # interactive mode (:q to quit)
lbt "Hello" -t nb -a 3              # show up to 3 alternative translations
lbt "Hei" -t en -v                  # show the detected source language
lbt detect "God morgen"             # detect the language
lbt languages                       # list loaded languages and their targets
lbt status                          # is the server up? when will it auto-stop?
lbt up                              # start now (otherwise starts on first use)
lbt down                            # stop now
lbt logs -f                         # follow container logs
```

Running `lbt ...` without a subcommand is the same as `lbt translate ...`. Add `--json` to any command to get the raw API response.

If every argument is an existing file, `lbt` translates the files' contents. Each file's result is printed under a `==> name <==` header. Otherwise the arguments are joined and translated as text.

### Norwegian ↔ English shortcuts

| Command | Equivalent to          |
| ------- | ---------------------- |
| `lbtn`  | `lbt -s nb -t en ...` |
| `lbte`  | `lbt -s en -t nb ...` |

```text
lbtn God morgen, hvordan har du det?   # text (quotes optional)
lbte "Where is the train station?"
lbtn brev.txt                          # one or more files
lbte -F report.txt > rapport.txt       # explicit file
Get-Content brev.txt | lbtn            # piped text
lbtn                                   # interactive mode
```

All `translate` options still work, e.g. `lbtn --json ...` or `lbtn -a 2 ...`.

### Norwegian dictionary: `lbtw`

`lbtw WORD` (or `lbt word WORD`) looks a word up in **Bokmålsordboka**, the official dictionary from Språkrådet and the University of Bergen. It shows the word's grammar and meanings, with English translations from your local LibreTranslate. You can enter any inflected form: `mennesker`, `skrev`, `gikk`, `større`.

```text
$ lbtw skrev
...
skrive  (verb)  ≈ to write
  infinitiv       å skrive
  presens         skriver
  preteritum      skrev / skreiv
  perfektum       har skrevet
  imperativ       skriv
  passiv          skrives
  pres. partisipp skrivende

  1. frambringe skrift på papir eller skjerm ved hjelp av penn, blyant, tastatur eller lignende
     → typeface on paper or screen using pen, pencil, keyboard or the like
       «skrive navnet sitt»  → write your name
```

- **Nouns** show gender and article (`en`/`ei`/`et`), with singular and plural in indefinite and definite form.
- **Verbs** show infinitive, present, past (preteritum), perfect participle (with `har`), imperative, passive and present participle.
- **Adjectives** show positive (`stor · stort · store`), comparative and superlative.
- **Alternative forms** that are officially correct appear side by side, e.g. `skrev / skreiv`.
- **Ambiguous words** show every matching entry. For example, `skrev` is the noun *skrev*, the verb *skreve* and a form of *skrive*.

```text
lbtw mennesker            # full entry: forms, meanings, examples, English
lbtw -b gikk              # brief: forms + English headword only
lbtw --all gå             # all meanings (default shows 5)
lbtw -e 0 hus             # no examples (default 2 per meaning)
lbtw -n bok               # no English translations
lbtw --nn eg              # Nynorskordboka instead
lbtw write                # English word -> looks up its Norwegian translation
lbtw                      # interactive: type words at the ord> prompt
```

**Pretty output:** in a terminal, `lbtw` uses colors and emoji:
- Nouns are color-coded by gender: masculine blue, feminine magenta, neuter green.
- Irregular verbs are tagged `⚡ uregelrett`, with their irregular past forms highlighted.
- English translations are green and examples yellow.

Set `LBT_PRETTY=0` in `.env` (or pass `--color never`) for plain text, or `LBT_EMOJI=0` to keep colors without emoji. When output is piped or redirected, it's always plain text, so `lbtw hus > hus.txt` gives a clean file. `NO_COLOR` and `FORCE_COLOR` are also respected.

**Privacy:** `lbtw` sends only the looked-up word to the public ordbokene.no API (`ord.uib.no`). All translation is still done locally.

**English glosses** (the `≈ …` after the headword) are machine translations. `lbtw` translates each gloss back to Norwegian, and hides it if the result isn't the original word. This filters out wrong guesses for rarer words. Translated definitions and examples are meant as a reading aid. The Norwegian text is the authoritative version.

### Norwegian grammar check: `lbtc`

`lbtc TEXT` (or `lbt check TEXT`) checks Norwegian you've written. It returns the corrected text, an English translation, and an explanation of each correction in English:

```text
$ lbtc "Jeg har skrivet et brev til min venn igår."
✏️ Corrected:
   Jeg har skrevet et brev til vennen min i går.
   → I wrote a letter to my friend yesterday.

🔍 3 corrections
  1. skrivet → skrevet  [spelling]
     The past participle of «skrive» is «skrevet», not «skrivet».
  2. min venn → vennen min  [word order]
     In Norwegian, the possessive normally comes after a definite noun: «vennen min». …
  3. igår → i går  [spelling]
     «I går» is written as two words.
📋 Copied to clipboard.
```

The corrected text (or your original, if there were no mistakes) is copied to the clipboard automatically, so you can paste it straight back where you were writing. With several files, their corrected texts are joined with blank lines. This uses `pbcopy` on macOS, `clip` on Windows and `wl-copy`, `xclip` or `xsel` on Linux. Pass `--no-copy` to turn it off.

```text
lbtc "Jeg liker å spiser fisk."      # check a sentence
lbtc brev.txt                        # check a file (or several)
Get-Content brev.txt | lbtc           # piped text
lbtc -o "..." > rettet.txt            # only the corrected text
lbtc --nn "..."                      # Nynorsk
lbtc -m opus "..."                   # a different model (default: sonnet)
lbtc --no-copy "..."                 # don't copy the result to the clipboard
lbtc                                 # interactive: type sentences at the sjekk> prompt
```

**How it works:** `lbtc` runs your installed [Claude Code](https://claude.com/claude-code) CLI in non-interactive mode (`claude -p`). It disables all tools and MCP servers and saves no session, so Claude can only read the text and reply. It uses the same login as Claude Code, so a Claude Pro or Max subscription works and no API key is needed. Checks count toward your normal Claude usage limits.

- **Requirements:** Claude Code installed and signed in (run `claude` once). `LBT_CLAUDE_BIN` can point to it if it isn't on your PATH.
- **Speed:** a check takes roughly 3–10 seconds.
- **Privacy:** the checked text is sent to Anthropic, the same as anything you type into Claude Code.
- **Reliability:** it catches the large majority of learner mistakes, such as verb forms, gender and agreement, V2 word order, and words written together or apart. It can occasionally miss something or suggest a style change rather than a strict error. Use it as a very good tutor, not an official authority. `lbtw` shows the dictionary's official forms.

## Configuration

| Env var            | Default                      | Purpose                                             |
| ------------------ | ---------------------------- | --------------------------------------------------- |
| `LBT_URL`          | `http://localhost:$LBT_PORT` | Server the CLI talks to                             |
| `LBT_AUTOSTART`    | `1`                          | Start the local container when a command needs it   |
| `LBT_IDLE_TIMEOUT` | `15`                         | Minutes without use before auto-stop (`0` = never)  |
| `LBT_PRETTY`       | `1`                          | Colors + emoji in the terminal (`0` = plain text)   |
| `LBT_CHECK_MODEL`  | `sonnet`                     | Claude model for `lbtc` (`haiku`, `sonnet`, `opus`) |
| `LBT_CHECK_EFFORT` | –                            | Effort for `lbtc` (`low` … `max`; empty = default)  |
| `LBT_CLAUDE_BIN`   | `claude` on PATH             | Path to the Claude Code CLI used by `lbtc`          |
| `LBT_EMOJI`        | `1`                          | Emoji in pretty output (`0` = colors only)          |
| `LBT_TARGET`       | `en`                         | Default target language                             |
| `LBT_SOURCE`       | `auto`                       | Default source language                             |
| `LBT_API_KEY`      | –                            | API key, if the server requires one                 |
| `LBT_CONFIG`       | `~/.config/lbt/.env`         | Settings file (see below)                           |
| `LBT_COMPOSE_FILE` | bundled with `lbt`           | Use your own compose file for `lbt up/down/logs`    |

All settings can also go in a settings file: `~/.config/lbt/.env` on macOS and Linux, `%APPDATA%\lbt\.env` on Windows (start from [.env.example](.env.example)). `lbt` reads it for its own defaults and passes the server settings on to Docker Compose. Real environment variables take precedence. Server settings:

- `LBT_LOAD_ONLY` — comma-separated languages to load (default `en,nb`, English and Norwegian Bokmål; for example, add `,de,fr` for German and French). Leave it empty to load every language. That download is several GB. LibreTranslate downloads models only when the model volume is empty. After changing this setting, run `lbt down -v`, then `lbt up`, to delete the cached models and download the new set.
- `LBT_PORT` — host port (default `5000`).
- `LBT_THREADS` — worker processes (default `1`). Each one holds its own copy of the models, so raise this only if many requests arrive at the same time.
- `LBT_IMAGE_TAG` — pin a specific image version instead of `latest`.

The LibreTranslate web UI is also available at http://localhost:5000.

## Exit codes

`0` success · `1` API or input error · `2` bad arguments · `3` server unreachable
