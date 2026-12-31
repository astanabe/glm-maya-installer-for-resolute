# glm-maya-installer-for-resolute

GLM-5.3-Flash installer script for Ubuntu 26.04 LTS Resolute Raccoon (Server or Desktop), using the [Project Maya](https://github.com/mw00/project-maya) inference engine

The installer sets up Project Maya v1.2.48 and GLM-5.3-Flash as a systemd service behind nginx, for web browsers (PC and smartphone) and coding agents on an intranet. Compiling the engine, downloading the model and writing the engine configuration are left to Maya's own setup (`maya.sh`); this installer adds the CUDA toolkit and the other apt packages, the service user, the systemd unit, the nginx site, ufw rules, the selection of GPUs and network interfaces, and an uninstaller.

> **Status**: the installer `install-glm-maya.sh` has been run on real hardware once, on one machine and with one set of settings (2026-12-31: two GeForce RTX 3060 12 GB, `Maya-M-Derisked`, 1M context): an installation and a re-run finished with every test at the end passed, and the web chat answered. Everything else (one GPU, the other quantizations and context sizes, coding agents, pictures, the DFlash2 drafter, `--uninstall`, ...) has been tested with stand-ins on the development machine only, or not at all. What this README says about Maya comes from reading the documentation and the source of Maya v1.2.48 unless [Verification](#verification) says that it was seen.

## Prerequisites

- Ubuntu 26.04 LTS (Resolute Raccoon), x86_64, Server or Desktop, with the `universe` and `multiverse` components enabled. Ubuntu on WSL is not supported (the installer detects it and stops).
  - On Desktop, the display also uses GPU memory, and the service stops while the machine is suspended.
- A CPU with AVX2
- Root privileges (`sudo`)
- Internet access to GitHub (Maya, llama.cpp source), Hugging Face (models), PyPI (Maya's Python packages) and the Ubuntu apt repositories
- One or more NVIDIA GPUs of the RTX 20 series or newer (compute capability 7.5 or higher). Maya has no CPU-only engine. 12 GB of GPU memory or more is recommended. Several GPUs are used together (see GPU selection under [Options](#options)). AMD GPUs and Intel Arc are not supported by this installer.
- **NVIDIA driver 580 or later, installed in advance**. The installer never installs GPU drivers. Install the driver and reboot (e.g. `sudo ubuntu-drivers install`), so that `nvidia-smi` works. The installer stops with an older driver, because the engine is compiled with CUDA 13.
- A fast NVMe SSD with room for the selected quantization, and enough memory for it (see [Quantization](#quantization)); the installer checks both and warns if they look insufficient. What the GPU memory and the RAM do not hold is read from the disk while the model answers, so a hard disk is not suitable.

The CUDA toolkit is not a prerequisite: the installer installs `cuda-toolkit-13` from the Ubuntu repository.

## Usage

```
sudo bash install-glm-maya.sh                            # interactive install
sudo bash install-glm-maya.sh \
    --destdir /opt/glm-maya --quant Maya-S ...           # non-interactive install
sudo bash install-glm-maya.sh --uninstall                # uninstall
```

- Run as root. The installer is a single file and needs nothing else from this repository.
- Every prompt has a corresponding command-line option and environment variable. Only values that are not given are asked. When standard input is not a terminal, the defaults are used without prompting.
- Values are taken in this order: command-line option, environment variable, the previous installation (`/etc/glm-maya/install.conf`), default.
- Re-running the installer updates the existing installation in place: the systemd unit, the nginx site and the other generated files are overwritten; Maya's source tree and the compiled engine are reused when the pinned version is already installed; the model files already downloaded are checked and reused by Maya; the generated API key is kept. If the quantization changed, the installer removes the engine configurations of the other quantizations and offers to delete their model files (only when run interactively).
- `--uninstall` stops and disables the service and removes the systemd unit, the nginx site configuration, `/etc/glm-maya`, the ufw rules added by the installer and destdir (with Maya and all downloaded files). apt packages (including the CUDA toolkit), nginx itself and the service user are kept.

### Options

Asked interactively when not given:

| Option | Environment variable | Default |
|---|---|---|
| `--destdir DIR` | `GLMMAYA_DESTDIR` | `/opt/glm-maya` |
| `--user NAME` | `GLMMAYA_USER` | `glmmaya` |
| `--quant Maya-XS\|Maya-S24\|Maya-S\|Maya-M\|Maya-M-Derisked\|Maya-L` | `GLMMAYA_QUANT` | `Maya-S` |
| `--gpu PCI[,PCI...]\|auto\|all` | `GLMMAYA_GPU` | `auto`: every usable GPU, as described below (asked when two or more GPUs are usable) |
| `--ctx-size 262144\|524288\|786432\|1048576` | `GLMMAYA_CTX_SIZE` | `524288` |
| `--thinking none\|low\|high\|max` | `GLMMAYA_THINKING` | `max` |
| `--drafting skip\|measure\|on` | `GLMMAYA_DRAFTING` | `skip` |
| `--web-port PORT` | `GLMMAYA_WEB_PORT` | `48080` |
| `--interfaces all\|IF[,IF...]` | `GLMMAYA_INTERFACES` | `all` (asked when two or more interfaces have addresses) |
| `--open-ports` / `--no-open-ports` | `GLMMAYA_OPEN_PORTS` (`yes`/`no`) | ask when ufw is active |

Never asked (option or environment variable only):

| Option | Environment variable | Default |
|---|---|---|
| `--parallel N` | `GLMMAYA_PARALLEL` | `1` (1 to 8) |
| `--vision` / `--no-vision` | `GLMMAYA_VISION` (`yes`/`no`) | `yes` |
| `--calibrate` / `--no-calibrate` | `GLMMAYA_CALIBRATE` (`yes`/`no`) | `yes`; for this run only, not saved |
| `--maya-port PORT` | `GLMMAYA_MAYA_PORT` | `48081` |

Actions:

| Option | |
|---|---|
| `--yes` | answer yes to warnings, opening ufw ports and uninstalling |
| `--uninstall` | uninstall |
| `--help` | show the help |

GPU selection: the model runs on one GPU, or on several, across which Maya splits the layers of the model. Each GPU then keeps the experts of its own layers, so together they hold more of the model, and the model's own draft block is used (see Drafting below).

- Usable are the NVIDIA GPUs that answer to `nvidia-smi` and that CUDA 13 can compile for (compute capability 7.5 or higher: the RTX 20 series or newer). They may be of different generations: Maya compiles its engine for the compute capabilities of the selected GPUs.
- By default the installer uses all of them. Only a GPU with less than a quarter of the memory of the largest one is left out of the default (Maya's own setup leaves such a card out too: it gets whole layers like the others and runs out of memory), and with more than 16 usable GPUs all but the 16 largest (Maya's limit).
- When two or more GPUs are usable, the installer lists all of them with numbers, their PCI addresses, total memory, memory in use and compute capability, and asks which ones to use: numbers such as `1,2`, or `all`. The default answer is the default selection, e.g. `1,2,4` when the third of four is a small card. Any of the listed GPUs can be selected, alone or together. NVIDIA GPUs that are too old are named below the list without a number.
- `--gpu` takes PCI addresses as shown by `lspci -D`, separated by commas (e.g. `0000:03:00.0,0000:04:00.0`), `auto` for the default selection, or `all` for every usable GPU, the small ones included.
- The default does not look at whether a GPU is already in use. To keep a GPU for something else (e.g. the llama-server of plamo-3-translate-installer-for-resolute, or the display), name the others with `--gpu`, or leave it out when asked.
- The selection is saved like the other settings, so a re-run keeps it, also after a GPU was added; `--gpu auto` selects again.
- The PCI addresses are converted to the `nvidia-smi` numbers Maya takes (`--gpu N` for one GPU, `--gpus N,M,...` for several, the GPU with the most memory first as in Maya's own order) at installation. Re-run the installer after GPUs were added, removed or moved to other slots.
- For one GPU, Maya's setup estimates before the download whether the selected quantization can start on it and stops when it cannot; the installer then stops too, and Maya's message says what is short. Maya's `--force-fit`, which goes on regardless, is not used. With two GPUs or more Maya makes no such estimate.

Context size: the maximum context length in tokens, one of four choices.

| `--ctx-size` | | RAM for the context, per conversation |
|---|---|---:|
| `262144` | 256K | about 1.6 GB |
| `524288` | 512K (default) | about 3.2 GB |
| `786432` | 768K. **Not mentioned anywhere by the Maya project.** | about 4.8 GB |
| `1048576` | 1M, the model's own maximum | about 6.4 GB |

Unlike the other engines of Maya, the GLM engine keeps a long context in RAM, not in GPU memory: each attention layer's cache lives in pinned RAM, and only a window of its 32768 most recently used positions is held on the GPU (Maya's "KV streaming", which its setup turns on in every configuration). The figures are estimates from Maya's own numbers (about 6 KB a token with the 8-bit cache that is Maya's default); the RAM is taken from what would otherwise hold experts. Maya's own setup offers 8K to 128K only (32K is its default), but passes any other number on unchecked, and its documentation reports 256K, 512K and 1M in use. Maya's smaller choices are not offered by this installer.

Thinking: the thinking level a request gets when it names none. Users can still choose another level in the web page or per request.

| `--thinking` | |
|---|---|
| `none` | no thinking (Off in the page). This is Maya's doing: the model itself always thinks, and Z.ai's own service does not let thinking be turned off. |
| `low` | Low |
| `high` | High |
| `max` | Max (default; the model's own default, and what Z.ai recommends) |

The levels are GLM's own (`Reasoning Effort: Low`, `High` or `Max` in its prompt). Maya's limit on the thinking in tokens (`thinking_budget`: 32768, or 8192 with `Maya-XS`) is left at Maya's default, so with `max` an answer can be preceded by a long wait. Maya also accepts `medium` (the same as `high`), `xhigh` and `auto` (both the same as `max`); they are not offered.

Whoever holds the API key can save a thinking level for all users in the settings of the web page. Maya keeps it beside its configuration (`maya-<name>.shared-settings.json`), and it then takes the place of `--thinking` for requests that name no level, also after a re-run of the installer, until it is cleared in the page. The installer warns at the end of an installation when it finds such a level that differs from `--thinking`, and also when it cannot read the saved settings (`GET /settings`).

Drafting: a drafter proposes several tokens ahead and the model checks them, so the answers stay the same and may come faster.

| `--drafting` | |
|---|---|
| `skip` | (default) The DFlash2 drafter is not downloaded and nothing is measured. Maya is set to the model's own MTP block, which drafts when the model is split across two or more GPUs; on one GPU the model answers without drafting. |
| `measure` | Maya downloads the DFlash2 drafter (0.7 GB) and its speed calibration measures it during the installation, against the MTP block or, on one GPU, against no drafting (5 to 20 minutes, the model is loaded twice); the drafter is kept only if answers are more than 5% faster with it. |
| `on` | Maya downloads the DFlash2 drafter and uses it without measuring. |

- **The DFlash2 drafter ([Anbeeld/GLM-5.3-Flash-DFlash2-GGUF](https://huggingface.co/Anbeeld/GLM-5.3-Flash-DFlash2-GGUF)) is licensed under CC BY-NC-ND 4.0: non-commercial use only.** It is downloaded only with `measure` or `on`; the installer shows the license where it asks and in the summary.
- It needs compute capability 8.0 or higher (RTX 30 series or newer) on every selected GPU; with `measure` or `on` and an older GPU in the selection the installer stops. Maya does not offer it on older GPUs, where it measured slower.
- It works for one request at a time: `measure` and `on` cannot be combined with `--parallel` above 1 (the installer stops).
- Whether it is faster depends on the machine. Where most of the model is read from RAM, checking the drafts can cost more than they save. A typical use is to install with `skip` first and to re-run with `--drafting measure` later.
- `measure` needs the selected GPUs to themselves: when one of them has more than 1.5 GiB of its memory in use (more than a display takes, by Maya's reckoning) or holds another model of Maya, Maya does not measure, leaves the drafter switched on and still ends without an error. The same happens when the measurement breaks off. The installer therefore looks at the GPUs before Maya's setup (it warns and asks whether to continue), and after it at what Maya recorded: without a result it stops and asks for a re-run with `measure` when the GPUs are free, with `on`, or with `skip`.
- `--drafting` is remembered like the other settings, so a later re-run without the option measures again after `measure`.

Parallel requests: `--parallel N` lets Maya answer up to N requests at once. Each conversation keeps a context of its own: the RAM in the table above times N, and for each extra conversation GPU memory for its window and its states, which is taken from the experts.

Pictures and video: GLM-5.3-Flash also reads pictures, video and files. With `--vision` (default), Maya compiles a second program, the image encoder (`maya-vision`; 1 to 10 minutes at the first installation), and downloads its files (1.14 GB), so that pictures can be attached in the chat and sent through the APIs. The encoder runs only while a request's pictures are read, in GPU memory the model lends it for that time. The installer also installs `ffmpeg` from apt, which Maya needs to read video (4 frames a second, up to one minute). `--no-vision` leaves all of it out: no image encoder, no download, no `ffmpeg`.

Tuning: Maya's setup tunes the engine for the machine after the model is set up (Maya's `--calibrate`): it measures the real output speed with several splits of the work between the CPU and the GPUs' PCIe links and with different numbers of CPU threads (10 to 15 minutes, most of it loading the model).

- It is on by default and is done in every run of the installer. `--no-calibrate` leaves it out of that run; the option is not remembered, so the next run tunes again.
- Maya keeps the result (in the engine configuration and in `<destdir>/.config/project-maya/calibration.json`) and applies it in runs without the tuning, but only for the same GPUs, CPU, amount of RAM and quantization, the same `--vision` setting and the same use of the drafter (a result for another context size is taken when there is none for the selected one).
- Like `--drafting measure`, the tuning needs the selected GPUs to themselves (no more than 1.5 GiB of memory in use on each, and no other model of Maya on them): otherwise Maya only warns and tunes nothing, and the engine works with its own settings. The installer says so before Maya's setup when it finds such a GPU, and warns after it when Maya wrote no result. Neither stops the installation; to tune later, re-run the installer when the GPUs are free.
- When the NVIDIA driver or the slots of the GPUs change later, Maya leaves the tuned settings out at the next start of the service. Re-run the installer to tune again.

Prompt chunks: the engine reads a prompt in chunks, whose size is `--prefill` in the engine configuration (which is what the systemd unit starts the service with). The installer always sets `auto`, and there is no option for it.

- With `auto` the engine takes the largest chunk the GPUs can hold: up to 32768 tokens on one GPU and up to 8192 when the model is split across GPUs.
- Maya's setup writes `auto` into a new configuration but keeps what the configuration before had, e.g. a number saved in the Models page of the web page. The installer puts `auto` back after every run of Maya's setup and says so.
- Where the model is split across GPUs and the machine has 96 GB of RAM or more, Maya's setup prints the tip that `--prefill 32768` read prompts 21 to 35% faster in community benchmarks. The installer does not follow it: it is a rule of thumb, not a measurement on the machine, and with larger chunks more of the GPUs' memory is taken from the experts while a prompt is read. The tuning does not measure how prompts are read; it measures how answers are written, and Maya writes that result into the configuration by itself.
- The tips and warnings of Maya's setup that nothing acts on (this tip, and lines marked `[!]`, e.g. about `systemd-oomd` or a hard disk) are repeated after the installer's final message, because hours of output can lie in between.

Network interfaces: when two or more network interfaces have global addresses (container/VM bridges such as `docker0`, `virbr0` and `lxdbr0` are ignored), the installer asks on which of them the web server accepts connections from other hosts (`all` or numbers). With selected interfaces, nginx listens on their current addresses plus `127.0.0.1` (and `::1`), and the ufw rules are limited to them (`ufw allow in on IF to any port PORT proto tcp`). The interface names are saved and the addresses are looked up at installation, so re-run the installer if an address changes. ufw rules added by an earlier run that are no longer wanted are removed.

API key: the web chat page and coding agents always need the API key, and there is no option or question for it; see [API key](#api-key).

### Files

```
<destdir>/                                  default /opt/glm-maya; home directory of the service user
  .glm-maya-installation                    marker checked by --uninstall
  .config/project-maya/calibration.json     result of --calibrate, kept by Maya
  project-maya/                             Maya's source tree (extracted release archive)
    .venv/                                  Maya's Python environment
    third_party/                            llama.cpp source at Maya's pinned commit
    build/maya                              the compiled GLM engine
    build-vision/bin/maya-vision            the compiled image encoder (with --vision)
    maya-<name>.json                        engine configuration written by Maya's setup, named after the quantization
    maya-<name>.shared-settings.json        settings saved in the web page for all users, kept by Maya (if any)
    maya-<name>.json.bak-<date>             the configuration as it was before a run of Maya's setup changed it, kept by Maya
    maya-<name>.log                         engine log
    maya-setup.log                          output of the last run of Maya's setup (kept by the installer)
  models/
    <folder>/                               the model files of one quantization
      pack/                                 Maya's index of them; pack/slots holds kept conversations
      vision/                               files of the image encoder (with --vision)
    GLM-5.3-Flash-DFlash2/                  the DFlash2 drafter (with --drafting measure or on)
    refusal-directions/                     a small file Maya's setup downloads by itself (see Engine)
/etc/glm-maya/
  install.conf                              settings of the installation
  maya.env                                  API key (MAYA_API_KEY) and Maya's switches (root and the service user only)
/etc/systemd/system/glm-maya.service        maya.sh --config .../maya-<name>.json (127.0.0.1:48081)
/etc/nginx/sites-available/glm-maya         (linked from sites-enabled)
/etc/logrotate.d/glm-maya                   rotation of the engine log
```

`<name>` and `<folder>` depend on the quantization; see the table under [Quantization](#quantization).

Maya's release archive (the archive of the tag v1.2.48) is downloaded from GitHub over HTTPS with `curl`; `git` is not needed. The installer does not verify the archive with a checksum. Everything else is downloaded and verified by Maya's setup: the llama.cpp source at a pinned commit, its Python packages from PyPI, and the model files, the image encoder's files and the drafter from Hugging Face, each checked against a SHA-256 checksum that is fixed in Maya's source. The one exception is the small "refusal direction" file (see [Engine](#engine)): Maya's setup fetches it again in every run from the `main` branch of Maya's model repository and checks only its format.

## Models

- GLM-5.3-Flash
  - https://huggingface.co/zai-org/GLM-5.3-Flash
  - https://docs.z.ai/guides/vlm/glm-5.3-flash
  - Quantized by Project Maya, with the files of the image encoder: https://huggingface.co/peasantsmith/GLM-5.3-Flash-Maya-GGUF
  - `Maya-M-Derisked`, in a repository of its own: https://huggingface.co/peasantsmith/GLM-5.3-Flash-Maya-M-Derisked-IQ2_S-GGUF
- DFlash2 drafter for GLM-5.3-Flash (optional, non-commercial)
  - https://huggingface.co/Anbeeld/GLM-5.3-Flash-DFlash2-GGUF

## License

### License of this repository

The files in this repository (the installer and the documentation) are distributed under the MIT License. See [LICENSE](LICENSE).

### License of GLM-5.3-Flash

The model files downloaded through the installer are not part of this repository. GLM-5.3-Flash is distributed by Z.ai under the MIT License, and so are the quantized files and the image encoder's files of Project Maya that the installer offers (its two repositories on Hugging Face, the one of `Maya-M-Derisked` included, are marked MIT). The installer therefore does not ask for a license confirmation.

- **The DFlash2 drafter is distributed by Anbeeld under CC BY-NC-ND 4.0, for non-commercial use only.** It is downloaded only when `--drafting measure` or `--drafting on` is selected.
- Project Maya itself is distributed under the MIT License; it is built on ggml / llama.cpp (MIT License).
- The CUDA toolkit installed from the Ubuntu `multiverse` component is NVIDIA's proprietary software under NVIDIA's own license.
- `ffmpeg`, installed from the Ubuntu `universe` component with `--vision`, is distributed under its own licenses (LGPL / GPL).

## Engine

- Project Maya v1.2.48
  - https://github.com/mw00/project-maya/releases/tag/v1.2.48
- Maya publishes source only. The installer downloads the archive of the tag, and Maya's setup compiles the GLM engine (`build/maya`) on the machine with `cuda-toolkit-13` (CUDA 13.1) and the default `g++` (15.2) of Ubuntu 26.04, for the compute capabilities of the selected GPUs. This takes from a few minutes to half an hour at the first installation, depending on the CPU; the image encoder takes 1 to 10 minutes more.
- The version is pinned: Maya's update check is disabled (`MAYA_UPDATE_CHECK=0`), and the Update button of Maya's page cannot work without a git checkout. Updating Maya means updating this installer and re-running it.
- Maya's setup and `maya.sh` are always run as the service user, with destdir as its home directory.
- Maya's setup is run without starting the server (`--no-start`); the service is started by systemd afterwards. The tuning (default) and `--drafting measure` load the model during Maya's setup as well: these loads run inside the installer's session, not inside the systemd unit, so the installer lifts the limit on locked memory for Maya's setup itself (the unit has `LimitMEMLOCK=infinity`). With `--no-calibrate` and without `measure` the model is loaded only once, by the service.
- With several GPUs, Maya's server shows the engine the GPUs of the configuration (their `nvidia-smi` numbers, in PCI bus order) and the engine shares out the layers by itself (`--layer-split auto`).
- Maya uses the sampling of the model's own configuration for requests that set none (temperature 1.0, top-p 0.95; with `Maya-XS` temperature 0.7, top-p 0.95, min-p 0.05).
- Conversations are kept: the GLM engine sets aside the conversations it is not working on (four of them by default, under the model folder's `pack/slots`, up to 16 GB, besides checkpoints in RAM), so that a web chat and a coding agent can take turns without the whole prompt being read again. The installer adds `MAYA_GLM_SLOT_KEEP=1`, with which they also survive a restart of the service; a conversation that is not used for seven days is removed.
- Downloading models through the page, the Ollama-style API (`/api/tags`, `/api/pull`, `/api/delete`, `/api/chat`, ...) and llama.cpp's `/models/load` and `/models/unload` are turned off (`MAYA_MODEL_MANAGEMENT=0`). The model is selected by the installer only.
- That switch does not cover the Models page of Maya's web page itself, which a holder of the API key can still use (see [API key](#api-key) for what such a person can do). As the source reads, it cannot remove the installed model here: the model that is running can only be deleted after a switch to another configuration, and the installer leaves no other one; and Maya deletes model files only from a models folder outside the home directory of the user it runs as, while this installer's `models/` is inside it.
- Maya's setup also downloads a small file of its own, a "refusal direction" for GLM-5.3-Flash: one direction in the model's internal state (4096 numbers, a few KB) that goes with the model declining a request. The engine loads it switched off, and answers are then the same as without the file. A request can switch it on for itself (`"ablate": true`), and the web chat has a switch for it per chat: while such a request is answered, that direction is taken out of every layer's output, so the model also answers requests it would otherwise refuse. Other users' requests are not affected. The installer leaves this as Maya sets it up, off by default: a quantized model sometimes declines a harmless request by mistake, and this is the way around it. It is there with every quantization, `Maya-M-Derisked` included, whose weights are changed to the same end (see [Quantization](#quantization)).
- At start, the engine pins most of the free RAM (all but about 6 GB) and warms its caches; a start takes minutes.

## Quantization

Selected with `--quant`. All of them are Project Maya's own quantizations of Z.ai's FP8 release; `Maya-M-Derisked` is one of them with some of its weights edited. The installer passes the setup id to Maya's setup (`--model <setup id>`).

| `--quant` | Maya's setup id | `<folder>` under `models/` | Engine configuration | Download | Memory for the whole model |
|---|---|---|---|---:|---:|
| `Maya-XS` | `glm-maya-xs` | `Maya-XS-IQ1_S` | `maya-maya-xs-iq1_s.json` | 73.4 GB | about 80 GB |
| `Maya-S24` | `glm-maya-s24` | `Maya-S24` | `maya-maya-s24.json` | 94.7 GB | about 102 GB |
| `Maya-S` (default) | `glm-maya-s` | `Maya-S-v2-IQ2_XXS` | `maya-maya-s-v2-iq2_xxs.json` | 96.5 GB | about 104 GB |
| `Maya-M` | `glm-maya-m` | `Maya-M` | `maya-maya-m.json` | 116.0 GB | about 124 GB |
| `Maya-M-Derisked` | `glm-maya-m-derisked` | `Maya-M-Derisked` | `maya-maya-m-derisked.json` | 116.0 GB | about 124 GB |
| `Maya-L` | `glm-maya-l` | `Maya-L` | `maya-maya-l.json` | 156.3 GB | about 164 GB |

- The figures are from Maya v1.2.48 (`maya.py`, `docs/MODELS.md`, `docs/MEMORY.md`).
- Download: the model files. Maya also downloads, with `--vision`, the image encoder's files (1.14 GB) and, with `--drafting measure` or `on`, the drafter (0.7 GB), and builds its pack (about 1 GB) inside the model folder. Kept conversations take up to 16 GB more. The installer checks for the download size plus about 20 GB of free disk space.
- Memory for the whole model: GPU memory and RAM together that hold every expert, the context aside (see the table under [Options](#options)). With less, Maya keeps as many experts as fit and reads the rest from the SSD, which is much slower. The installer says so when the RAM and the memory of the selected GPUs together are less than this figure plus the RAM for the context, and warns and asks whether to continue when the machine has less than 32 GB of RAM, the minimum Maya names.
- `Maya-S` keeps 97.9% of the zero-shot accuracy of the FP8 model and picks the same next token 83% of the time, as measured by the Maya project; `Maya-S24` 97.7% and 83%, `Maya-M` 97.9% and 86%, `Maya-L` 99.2% and 90%. Maya's documentation gives no figures for `Maya-XS` and says of `Maya-M-Derisked` that it is not measured yet.
- `Maya-S24` is `Maya-S` with 4-bit attention, which leaves about 1.5 GB more of the GPU memory for experts. Maya's own setup recommends it instead of `Maya-S` when no GPU in use has more than 24 GB, where it answers about 14% faster; the installer says so where it asks.
- `Maya-XS` is made for machines with 64 GB of RAM and a 24 GB GPU. Maya gives it a smaller limit on the thinking (8192 tokens) and a sampling of its own.
- `Maya-M-Derisked` is `Maya-M` (the same quantization, files of the same size) with a directional weight edit by Blackfrost_AI that reduces blanket refusals. The Maya project calls it experimental. It is another set of weights, not a setting: it cannot be switched off for a request, and its answers can differ from `Maya-M`'s also where nothing would be declined. For declining less on request only, the other quantizations have Maya's refusal ablation (see [Engine](#engine)).
- Not offered, although Maya's setup knows them: turboderp's EXL3 quantizations.
- Unsloth's GGUF files of GLM-5.3-Flash are not offered: Maya's setup cannot download them. It only accepts such files when they are already on the disk, treats them as experimental and has no checksums for them.

## Architecture

```
web browser / coding agent
  → nginx (TCP 48080, on the selected network interfaces)
    → Maya server (127.0.0.1:48081; systemd unit glm-maya.service, service user)
      → Project Maya engine maya (child process of the server; one GPU or several)
        → image encoder maya-vision (started by the server while pictures are read)
```

- Maya's server provides the web chat page with its monitor (`/`), the OpenAI-compatible API (`/v1/chat/completions`, `/v1/responses`, `/v1/models`) and the Anthropic-compatible API (`/v1/messages`) on one port. There is no `/v1/completions`, no `/v1/messages/count_tokens` and no embeddings endpoint.
- nginx (`nginx-full` from apt) is the only part reachable from other hosts. It passes every request on to Maya as it is and never holds the API key; it only refuses a change of Maya's port (see [API key](#api-key)). The site `glm-maya` does not use `default_server`, so it can live beside other sites (e.g. those of plamo-3-translate-installer-for-resolute and qwen-strata-installer-for-resolute, whose default is TCP 8080, and deepseek-maya-installer-for-resolute on TCP 58080); the ports of this installer, TCP 48080 and 48081, are the defaults of none of them. Responses are not buffered (streaming), the timeouts are 3660 seconds and request bodies may be up to 256 MiB (pictures, video and files are sent inline).
- The service runs as the user given at installation (default `glmmaya`). If the user does not exist, it is created as a system user without login and with destdir as its home directory. An existing user is used only if its home directory is destdir.
- systemd unit: `Type=simple`, `maya.sh --config <destdir>/project-maya/maya-<name>.json --port 48081 --plain`, `EnvironmentFile=/etc/glm-maya/maya.env`, `LimitMEMLOCK=infinity` (the engine pins the experts and the context in RAM), `TimeoutStartSec=infinity`, `TimeoutStopSec=600` (the engine saves its conversations and frees the GPU), `KillMode=mixed`, `Restart=on-failure`, `RestartSec=30`, `After=plamo-3-translate-llama.service plamo-3-translate-uwsgi.service` and `Conflicts=deepseek-maya.service qwen-strata.service` (see [Coexistence with other services](#coexistence-with-other-services)). Sandboxing is light (`NoNewPrivileges`, `ProtectSystem=full`) until the service has been tested on real hardware.
- Logs: `journalctl -u glm-maya` (server) and `<destdir>/project-maya/maya-<name>.log` (engine; rotated weekly by logrotate with `copytruncate`).
- TLS is out of scope. The service is meant for an intranet, not for the internet.

### Coexistence with other services

- **[deepseek-maya-installer-for-resolute](https://github.com/astanabe/deepseek-maya-installer-for-resolute)** (`deepseek-maya.service`, TCP 58080 and 58081) and **[qwen-strata-installer-for-resolute](https://github.com/astanabe/qwen-strata-installer-for-resolute)** (`qwen-strata.service`, TCP 8080 and 8081 by default): all three can be installed on one host, but only one of them runs at a time, because each needs a GPU and most of the RAM.
  - The unit declares `Conflicts=deepseek-maya.service qwen-strata.service` and the units of the other two installers name `glm-maya.service` in the same way, so starting one stops the one that is running.
  - If `deepseek-maya.service` or `qwen-strata.service` is running or enabled, the installer stops and disables it before Maya's setup (the summary shown before the installation says so). Maya's setup is not a unit start, so `Conflicts=` alone would leave the other service holding its GPU and RAM at that point. The installers of the other two do the same with `glm-maya.service`. The service installed or re-installed last is therefore the one that runs and that starts at boot.
  - Switch by hand with `sudo systemctl disable --now deepseek-maya qwen-strata && sudo systemctl enable --now glm-maya`, or likewise for one of the others. Keep only one of the three enabled: with more than one enabled, systemd starts only one of them at boot, and which one is not defined.
  - `--uninstall` does not enable `deepseek-maya.service` or `qwen-strata.service` again; it prints the commands to do so.
- **[plamo-3-translate-installer-for-resolute](https://github.com/astanabe/plamo-3-translate-installer-for-resolute)** (`plamo-3-translate-llama.service`, `plamo-3-translate-uwsgi.service`, TCP 8080 and 8081 by default): can run at the same time, on another GPU. Because Maya pins most of the RAM that is free when it starts, the unit is ordered after the two plamo services.
  - By default this installer takes every usable GPU, also the one that the llama-server of plamo-3-translate uses. Give `--gpu` with the other GPUs (or leave that GPU out when asked) to keep it for plamo-3-translate.
  - `plamo-3-translate-llama.service` counts as started only when its model is loaded (it waits for the `/health` of its llama-server), so at boot Maya starts after llama-server has taken its memory.
  - The same wait applies to `systemctl start glm-maya` or `restart`, and to the start at the end of this installer, while `plamo-3-translate-llama.service` is still loading its model: the command returns when Maya has been started after that. There is no time limit on the plamo side.
  - If llama-server exits while it loads its model, `glm-maya` is started when that first attempt has failed; it does not wait for the retries.
  - Restarting the plamo services while Maya runs leaves them only the few GB Maya left free; restart `glm-maya` afterwards in that case.

### API key

The web chat page, coding agents and the management functions all need the API key, always. There is no option to change that and the installer does not ask.

- Maya has a single API key that is either required for everything except the web page itself and `/health`, or not set at all. Without a key, Maya trusts requests from `127.0.0.1` for its management functions, and behind nginx every request comes from `127.0.0.1`. The installer therefore always sets a key in Maya (`MAYA_API_KEY` in `/etc/glm-maya/maya.env`, generated at the first installation, kept afterwards).
- Maya checks the key itself. nginx passes every request on with the client's own headers; it does not add the key for anybody and does not hold it.
- Without the key, only the page itself (`/`, `/web/`, `/fonts/`) and `/health` answer. `/health` says the model's name, the context size and Maya's version.
- Web chat: the page opens without the key and says "API key needed". Enter the key under Settings › Connect your tools; it is kept in that browser, so this is needed once in each browser (PC and smartphone).
- Coding agents: give them the key as their API key (`Authorization: Bearer <key>` or `x-api-key: <key>`).
- Show the key: `sudo sed -n 's/^MAYA_API_KEY=//p' /etc/glm-maya/maya.env`
- Replace the key: delete the `MAYA_API_KEY=` line from `/etc/glm-maya/maya.env` and re-run the installer, which generates a new one and restarts the service. Every browser and agent then needs the new key.
- The service is plain HTTP: the key crosses the network unencrypted with every request.

Maya knows only one kind of key: **whoever has it can also use Maya's management functions**, through the page or with the same requests.

- What such a person can change for all users: the context size (the model is loaded again), the engine settings of the Models page (GPUs, pictures, parallel requests, drafting, cache and environment settings, and whether the refusal ablation is on for requests that do not say; the engine starts again), Turbo (faster answers that are no longer exactly the model's), the thinking budget, the Chat settings saved for all users, and the counters and prices of the token usage. Such a person can also read the state of the server and a report of the machine, the engine settings and lines of the log.
- **A change of Maya's port is refused by nginx** (any request to `/api/port` but a `GET`: HTTP 403), with or without the key: Maya would move away from the port that the nginx site and the systemd unit name, and the service would be gone until the installer is re-run. The port is set with `--maya-port` only.
- Not possible, as the source reads: downloading or deleting model files, switching to another model, updating Maya, and settings that change which programs the engine loads (see [Engine](#engine)).
- So give the key only to people who may do the above. There is no second password for the management functions.

## Client

- Web browser (PC and smartphone): `http://<server>:48080/`
- Coding agent, OpenAI-compatible: base URL `http://<server>:48080/v1`
- Coding agent, Anthropic-compatible: base URL `http://<server>:48080` (e.g. Claude Code: `ANTHROPIC_BASE_URL=http://<server>:48080`)
- Both need the API key: the web page asks for it once in each browser (Settings › Connect your tools), coding agents take it as their API key (see [API key](#api-key) for how to show it).

The model name (`glm-5.3-flash`) is reported by `/v1/models`, together with the context size (`context_length`). Thinking can be set to Off, Low, High or Max, in the page or per request; without that, the level given with `--thinking` applies. Files (PDF, office documents, text) can be attached in the page or sent inline through either API, and with `--vision` pictures and video as well.

The reasoning is returned as `reasoning_content` (Chat Completions), as reasoning items (Responses) and as thinking blocks (Messages). When a client sends it back with the conversation, the model reads it again in the next turn; `"chat_template_kwargs": {"clear_thinking": true}` leaves the reasoning of past turns out, which is what Z.ai recommends for chat.

When the model declines a request it should not have declined, the request can be sent again with `"ablate": true` (both APIs), or with the Refusal ablation switch of the chat's settings in the web page; see [Engine](#engine).

## Procedure

1. Ask the user for destdir (default `/opt/glm-maya`), user name (default `glmmaya`), quantization (default `Maya-S`), GPUs (only if two or more are usable; default: all of them but those with less than a quarter of the memory of the largest one), context size (default 524288), thinking level (default `max`), drafting (default `skip`), web server port (default 48080), network interfaces to listen on (only if two or more have addresses), and whether to open the port in ufw (only if ufw is active and the port is not allowed yet); show a summary
2. Check prerequisites: Ubuntu 26.04 on x86_64 and not WSL, AVX2, the NVIDIA driver (580 or later) and the selected GPUs (compute capability 7.5 or higher, which the GPUs offered for selection have; 8.0 or higher on every one of them with `--drafting measure` or `on`), the ports are not in use, destdir is empty or a previous installation, the service user's home directory, free disk space and memory (warn and ask to continue if insufficient)
3. Install missing dependencies via apt: `cuda-toolkit-13 build-essential python3 python3-venv nginx-full curl ca-certificates tar pciutils`, and `ffmpeg` with `--vision`
4. Create the service user if needed and prepare destdir
5. Stop the existing `glm-maya` service; stop and disable `deepseek-maya.service` and `qwen-strata.service`, each if it is running or enabled (Maya's setup and the engine need the GPUs and the RAM). If more than 1.5 GiB of the memory of a selected GPU is still in use: with `--drafting measure`, warn and ask whether to continue; else, unless `--no-calibrate` is given, only warn that Maya will skip its tuning
6. Download Maya's release archive and extract it into `<destdir>/project-maya` (skipped when the pinned version is already there)
7. Generate the API key, or reuse the existing one, and write `maya.env`
8. Run Maya's setup once as the service user, without questions and without starting the model (`maya.sh --setup --yes --plain --no-start --download-model --model <setup id> --gpu N --context N --port N --parallel N --models-dir <destdir>/models --env MAYA_GLM_SLOT_KEEP=1`, with `--gpus N,M,...` in place of `--gpu N` for several GPUs, with `--draft mtp --no-speed-calibration`, or `--draft dflash2 --drafting measure` or `on`, with `--no-vision` when pictures are not wanted, and with `--calibrate` unless `--no-calibrate` is given): it creates `.venv`, fetches the llama.cpp source, compiles the engine, downloads and checks the model, builds the pack, compiles the image encoder and downloads its files, writes `maya-<name>.json`, measures the drafter when asked and tunes. Maya's setup also ends without an error when it has done nothing, only warns when the image encoder could not be built, and skips its measurements when a GPU is in use, so the installer checks afterwards that the configuration was written in this run and is for the selected quantization, that the engine and the pack named in the configuration exist, that the configuration runs on the selected GPUs, with `--vision` that the configuration names the image encoder and that it exists, and with `--drafting measure` that Maya recorded a result (otherwise it stops); it warns when Maya wrote no result of the tuning. Then set the thinking level in `maya-<name>.json` (`reasoning_effort`), because Maya's setup has no option for it and writes `max` on every run, make sure that prompts are read in chunks of the automatic size (`--prefill auto`), and remove the configurations of other quantizations with their start scripts and the copies Maya's setup kept of them
9. Write the systemd unit, the nginx site and the logrotate configuration, test the nginx configuration (on failure the site is disabled again so that other sites are not affected), enable and start the service
10. Configure ufw as answered in step 1 (if ufw became active after step 1, ask here) and save `install.conf`
11. Test: wait until `/health` of Maya answers 200 with the model loaded, then check through nginx that `/health` works, that a management request (`/status`), `/metrics`, `/v1/models` and `/v1/chat/completions` are refused without the key, that a management request is accepted with it, that a change of Maya's port is refused also with it, that `/v1/models` reports the selected context size, and that a short chat completion with the key is answered; the thinking level `/health` reports is shown, with a warning when it is not the selected one or when another level was saved in the settings of the web page. If the quantization changed, offer to delete the model files of the other quantizations

## Known limitations

- Run on real hardware once only, with one set of settings; most of what the installer can do has not been (see below).
- NVIDIA GPUs of the RTX 20 series or newer only. AMD GPUs, Intel Arc, older NVIDIA GPUs (V100, GTX 10) and WSL are not supported.
- The default GPU selection does not look at what already uses a GPU, and takes GPUs of different generations together as Maya's own setup does; whether a slower GPU among faster ones helps or holds them back is not known, and `--gpu` leaves it out.
- Several GPUs always share the model by its layers (Maya's layer split). Maya's tensor parallel for GLM-5.3-Flash is not offered: in v1.2.48 it runs only when every expert is held in GPU memory, with no experts in RAM (the engine refuses to start otherwise), and its plan also counts the whole context in the memory of each GPU. That takes far more GPU memory than the machines this installer is meant for have; deepseek-maya-installer-for-resolute offers tensor parallel because Maya's DeepSeek engine has no such condition.
- On one GPU the model's own MTP block does not draft; the only drafter there is DFlash2, which is licensed for non-commercial use only.
- The tuning and `--drafting measure` need the selected GPUs free (no more than 1.5 GiB of memory in use on each). On a Desktop whose display runs on one of them with more than that in use, this is not possible without stopping the desktop session: the tuning is then skipped with a warning.
- The tuning is done again in every run of the installer (10 to 15 minutes) unless `--no-calibrate` is given.
- Project Maya's own quantizations only; Unsloth's GGUF files and EXL3 quantizations are not offered.
- None of the four context sizes is among the choices of Maya's own setup; 768K is not mentioned by the Maya project at all.
- Does not run at the same time as the services of deepseek-maya-installer-for-resolute and qwen-strata-installer-for-resolute; installing one of the three stops and disables the other two.
- While Maya runs, other programs get little RAM.
- One API key for everything: every user of the web chat and every coding agent has the key that also opens Maya's management functions (all but the change of the port), there is no way to give somebody the chat alone, and the key is sent unencrypted. Using the page includes switching on Maya's refusal ablation for one's own requests.
- The key has to be entered once in every browser; it cannot be passed in the address of the page.
- Downloading models, Maya's Ollama-style API and llama.cpp's load and unload requests are turned off, and Maya cannot update itself. The rest of the Models page works for whoever holds the API key.
- Kept conversations use up to 16 GB under `models/` in addition to the figures in the table. The copies Maya's setup keeps of a configuration it changed (`maya-<name>.json.bak-<date>`, a few KB each) are not removed while that quantization is selected.
- Claude Code and other Anthropic-compatible clients that call `/v1/messages/count_tokens` get a 404 for that call.
- TLS is out of scope.

## Verification

The installer has been run on real hardware once (below). Apart from what was seen there, what is written here about Maya comes from reading the documentation and the source of Maya v1.2.48 (2026-12-31), what is written about the model from Z.ai's documentation and model card, and what is written about the apt packages from the package index and the package contents of Ubuntu 26.04.1 (`cuda-toolkit-13` 13.1.1 in `multiverse`; its headers accept GCC up to 15; `nvcc` is installed as `/usr/local/cuda-13.1/bin/nvcc`, where Maya looks for it). The development machine has no supported GPU.

Run on real hardware (2026-12-31, this version of the installer): AMD Ryzen 9 7950X, 192 GB DDR5-5600, two GeForce RTX 3060 12 GB, Ubuntu Server 26.04.1; `--destdir /work/glm-maya`, `Maya-M-Derisked`, both GPUs, 1M context, thinking `max`, drafting `skip`, pictures, one request at a time, all interfaces, the tuning. Reported by the user, with the end of `maya-setup.log` and the start of the service's journal:

- A first installation and a re-run ran to the end, so every test of step 11 passed against the real Maya behind nginx. The journal shows the test request (15 tokens read, 32 written at 15.8 tokens/s).
- apt provided `nvcc`; Maya built its engine for `sm_86` and its Python packages into `.venv`; the image encoder compiled in 52 seconds (48 files). The re-run reused the engine and the pack but compiled the image encoder again.
- Maya's setup asked nothing and ended with "All set". The model folder (`models/Maya-M-Derisked`, 3 files, 116.0 GB), the pack (`pack/`), the configuration (`maya-maya-m-derisked.json`) and the start script are named as in the table under [Quantization](#quantization). The refusal direction was downloaded and is off.
- The two GPUs, selected by PCI address, are Maya's GPUs 0 and 1: the server reported "layer split across GPUs [0, 1] (auto)".
- The service, started by systemd, was ready 57 seconds after its start and reported a context of 1048576 tokens, pictures on, the API key required, the thinking level `max` and a thinking budget of 32768 tokens. Its memory peaked at 114.8 GB. `systemctl stop` took 15 seconds.
- The image encoder is not resident: at the start the server measured it (1.70 GB at up to 1024 image tokens) and reported that it "starts when a picture arrives, in 2.85 GB the model lends it".
- The tuning ran inside the installer's session (the model loaded there in under a minute) and measured five splits and five numbers of CPU threads; its result was "the engine's own settings are already the fastest here (19.8 tok/s)". The re-run applied the result an earlier run had saved before it tuned again. From the stop of the service to its next start the re-run took 11 minutes.
- With `--drafting skip` Maya's setup measured nothing about drafting, and the start of the service named no measurement that it skipped. The model's own MTP block drafts on the two GPUs: the engine log has "the NextN block (blk.45) loaded" on the second GPU and, request by request, 67 to 77% of the drafts accepted (e.g. "8482 of 12394 drafts accepted (68.4%)").
- Maya's setup gave the tip about `--prefill 32768` ("with 184 GB of RAM"); the service ran with `--prefill auto`. With `auto` the engine log shows chunks of 8192 tokens on both GPUs, the most `auto` takes on a split, borrowing 2768 MB of each GPU's expert pool while a prompt is read; the prompts read so far (72 to 880 tokens) were one chunk each, read by the two GPUs one after the other at 36 to 141 tokens/s, with every expert coming from RAM and none from the SSD.
- The web chat answered questions in Japanese about regions of Japan correctly.
- The installer of deepseek-maya, run on the same machine afterwards, stopped and disabled `glm-maya.service`, as described under [Coexistence with other services](#coexistence-with-other-services).

Not part of that run: coding agents, pictures, video and files, `--uninstall`, a re-run with other settings, one GPU, and everything in the list at the end of this section.

Checked on the development machine (2026-12-31), without root and without a GPU, by sourcing the installer into test scripts (as for deepseek-maya-installer-for-resolute):

- `bash -n` and `shellcheck` 0.11 (no findings)
- Settings: the order option, environment variable, `install.conf`, default; the options for the API key of earlier installers are refused as unknown; the six quantizations in any case; invalid values stop the installer (among them a quantization that is not offered, a context size outside the four choices, `--thinking medium`, `xhigh`, `auto` and a number, `--drafting off`, `--drafting on` and `measure` with `--parallel` above 1); the tuning is on unless `--no-calibrate` or `GLMMAYA_CALIBRATE=no` is given, and is neither saved in nor read from `install.conf`
- GPU selection with a stand-in for `nvidia-smi`: one GPU; two GPUs; three GPUs of two generations (all taken, the most memory first); a GPU below a quarter of the largest one left out and one at exactly a quarter kept; a GPU too old for CUDA 13 beside usable ones (left out, refused when named) and alone (the installer stops before the questions); 17 GPUs (16 taken); the conversion of the PCI addresses to Maya's numbers in the order given to Maya; `--gpu` with one address, several, short ones and `nvidia-smi`'s form, GPUs of different generations, `auto` and `all`, and what stops (a number, an unknown GPU, more than 16); a saved selection that is kept and one that is gone (chosen again with a warning)
- The questions on a pseudo-terminal, among them the list of GPUs: every usable GPU with a number, the default answer `1,2,4` where the third of four is a small card, a GPU that is too old named without a number, any numbers and `all` accepted, invalid answers asked again; and the note about `Maya-S24` (shown when no GPU of the selection, or of the default selection, has more than 24.5 GB)
- The driver floor, the compute capability (the lowest of the selection: 8.0 for the drafter also with one older GPU among newer ones; not reported: a warning), the memory check (the RAM and the memory of all selected GPUs against the whole model plus the RAM for the context times `--parallel`), the disk space check, and the look at GPUs in use: nothing up to 1536 MiB; above it a warning when only the tuning is affected and a question with `--drafting measure`; only the selected GPUs count
- Generated files: the systemd unit for each quantization (`systemd-analyze verify` reports nothing about it), the logrotate file (`logrotate -d` with a user that exists), `install.conf` (no key settings in it, and those of an earlier installer not read) and `maya.env` (the key kept on a re-run; a `nginx-key.conf` left by an earlier installer removed), the removal of the site link when `nginx -t` fails
- `deepseek-maya.service` and `qwen-strata.service` with a stand-in for `systemctl`: each and both, enabled, running or starting, are announced in the summary and stopped and disabled before Maya's setup; installed but idle, or not installed, nothing is done; a unit that cannot be stopped stops the installer; the hints after `--uninstall`
- Maya's setup with a stand-in for `maya.sh` and for the release archive: the arguments for every combination of the six quantizations, the three `--drafting` settings, `--vision`, the tuning and one or two GPUs (`--gpu N` or `--gpus N,M`; 144 combinations); its environment and its empty standard input; the checks afterwards (a setup that fails, that does nothing, that writes the configuration of another quantization or one for other GPUs, without the engine, without the pack, a pack under another name, without the image encoder, with a measurement that did not run or broke off or that keeps the MTP block, without a tuning result); `reasoning_effort` for each level with the rest of the configuration (among it the refusal ablation) left as it was; the removal of an API key from the configuration; the removal of the configurations of other quantizations with the copies Maya's setup kept of them, each by its name, while a configuration of the user's own, the logs and the copies of the selected quantization stay; a tree of another version replaced with the configuration and the saved settings carried over
- The nginx site in a private nginx in front of a small server that enforces the key as Maya does and treats paths as Maya does: every path the page and agents use and the management paths are refused without a key, with a placeholder key and when sent as the page sends them, and answered with the real key (as `Authorization: Bearer` and as `x-api-key`), with the path, the query string and the client's own headers passed on unchanged and no key added anywhere; a change of the port is refused with `POST`, `PUT`, `DELETE` and `PATCH`, with and without the key, in every spelling tried (slashes at the end, doubled slashes, `.` and `..`, encoded characters, a query string) and never reaches the server, while `GET /api/port` and paths that only begin alike pass
- The installer's own tests at the end against that server (among them that the port change is refused, with a request that Maya itself would refuse too if it got through), including the warnings about the thinking level (another level reported by `/health`, another level saved in the page, `GET /settings` not readable, other spellings of the same level), and the whole installation from the summary to the final message with stand-ins for apt, `useradd`, `systemctl` and Maya (first installation on two GPUs and on one, a re-run with another quantization from `install.conf`, a failed measurement, a skipped tuning, a GPU in use, `--uninstall`)
- The prompt chunks with a stand-in that gives Maya's tip and warning by its rules and keeps a number of the configuration before as Maya does: `auto` stays when Maya gives its tip, a number in the configuration (large, small or 0) is put back to `auto` in the next run and before the service starts, an argument that is missing is added, the rest of the configuration is untouched, and Maya's tip and warnings are repeated after the final message
- The offer to delete other quantizations: only their own folders, never `GLM-5.3-Flash-DFlash2/`, `refusal-directions/`, a folder the installer does not offer (an EXL3 quantization) or one that another folder uses through symbolic links; not when the installer does not run interactively

The stand-ins behave as the source of Maya v1.2.48 was read; they prove nothing about Maya itself. Not checked there, because it needs root: the limit on locked memory that the installer lifts for Maya's setup.

Still to be done on real hardware (the test machine is the one above; one GPU can be tried on it by selecting one of the two with `--gpu`):

- A selection of only some of the GPUs: the ones selected by PCI address are the ones Maya loads (compare the memory in use per GPU in `nvidia-smi`)
- Maya's setup with the other setup ids (`glm-maya-s` and so on), and their folders and configurations as in the table under [Quantization](#quantization)
- One GPU: Maya's estimate lets the selected quantization through on a 12 GB GPU with each context size (by its figures, as read, `Maya-S` and `Maya-M` fit on 12 GB and `Maya-L` only just; memory that something else uses on the GPU counts against it), and the model answers without drafting
- The other context sizes (256K, 512K, 768K): the service starts, `/v1/models` reports the size, and the RAM a context takes is about what the table under [Options](#options) says
- `MAYA_MODEL_MANAGEMENT=0` and `MAYA_UPDATE_CHECK=0` from the unit's `EnvironmentFile` are what the server enforces; with the key, the Models page can neither delete the model's files nor switch to another model, as read in the source (see [Engine](#engine))
- `--thinking none`, `low` and `high` are accepted at start, and `none` gives an answer without thinking
- The tuning: that a run with `--no-calibrate` keeps the result, and what Maya does with 1 to 1.5 GiB of GPU memory in use (it should tune and say so) and with more (it should skip, and the installer warn); `ulimit -l` of the engine process during the tuning, and whether `systemd-oomd` or the memory limits of the session the installer runs in get in the way on other machines
- `--drafting measure` and `on` (the download, the measurement against the MTP block, what the configuration keeps: `installer.speed_calibration` with `kept`, as the installer reads it), a measurement while a GPU is in use (the installer stops), and a re-run with `skip` afterwards
- Pictures, a PDF and a short video in the web chat and through the APIs
- A re-run with another quantization (the old configuration removed, the service started with the new one), and `--uninstall`
- `GET /settings` as the installer reads it after a thinking level was saved in the page (`defaults.reasoning_effort`), and the warning that follows
- `logrotate -d /etc/logrotate.d/glm-maya`
- Through nginx: the web chat on a smartphone; the page says "API key needed" until the key is entered under Settings › Connect your tools; the token usage in the page's settings (`GET /api/usage`); replies from `/v1/chat/completions` and `/v1/messages` to a coding agent that was given the key, and 401 for both with a placeholder key; the Port field of the page's settings answers with an error (403) and Maya stays on its port; Maya treats no other spelling of a path as `/api/port` than the ones nginx refuses
- A web chat and a coding agent taking turns reuse their kept conversations, also after a restart of the service
- `systemctl stop` and `restart` while a request is being answered; the start of the service at boot
- Whether `systemd-oomd` leaves the service alone while it loads (Maya's setup warns about it on machines with 128 GB of RAM or more)
- With deepseek-maya-installer-for-resolute and qwen-strata-installer-for-resolute installed: this installer stops and disables the other two, `systemctl start` of one stops the one that is running, and only the enabled one starts at boot
- Side by side with plamo-3-translate-installer-for-resolute, each on its own GPU, and after a reboot Maya started only when the llama-server of plamo-3-translate has loaded its model (`systemd-analyze critical-chain glm-maya.service`, journal timestamps)
- Speed (reading a prompt and writing an answer) with the other quantizations and context sizes, with each thinking level, with and without the tuning, and whether `--drafting measure` keeps the drafter
- Several GPUs: GPUs of two generations together (the engine built for both), a small card that is selected although the default leaves it out, and more than two GPUs
