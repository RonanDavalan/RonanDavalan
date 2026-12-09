## Ronan Davalan

Systems administrator and self-taught developer, independent. Debian and Linux infrastructure since 1997.

Reliable, lasting solutions for small businesses and independents: automation scripts, sovereign local networks, command-line tools.

### What the tools do

**Voice and accessibility**

- [vosk-cli-dictation](https://github.com/RonanDavalan/vosk-cli-dictation): real-time dictation for Linux, offline, from the command line.
- [PiperRead](https://github.com/RonanDavalan/PiperRead): reads aloud any selected or copied text with a neural voice, no cloud service.
- [WhispSkrid](https://github.com/RonanDavalan/whispskrid): push-to-talk dictation for Linux: hold a key, speak, release; offline transcription typed at the cursor.

**Tools for language models**

- [mcp-server-diwall-browser](https://github.com/RonanDavalan/mcp-server-diwall-browser): an MCP server that gives a model the screenshot, the accessibility tree and the gestures of the browser where the operator is signed in, with the operator's confirmation.
- [LibreModular-MCP](https://github.com/RonanDavalan/LibreModular-MCP): a universal MCP server in Rust: a model drives GIMP, Krita, Blender, Inkscape, LibreOffice and engines for code, rendering and sound by running one complete script per call, through a Hub that exposes two tools.
- [Diwall](https://github.com/RonanDavalan/diwall): a command-line tool, distinct from the MCP server above: the model and the operator see the same capture of a web interface, and browser scenarios can be replayed.
- [Dinoer](https://github.com/RonanDavalan/dinoer): web research and structured extraction for language-model agents, with sourced reports.

**Server security**

- [Argus](https://github.com/RonanDavalan/Argus): counts the attacks on Debian and Ubuntu servers (SSH, Fail2Ban jails, CrowdSec scenarios) and keeps the history as charts, with no permanent service and no database.
- [AllWatch](https://github.com/RonanDavalan/AllWatch): a tiny process supervisor for Linux, written in Bash; it starts each target in the foreground, judges its health from the kernel and a TCP port, and restarts it according to a per-target policy.

**Documents at home**

- [Dibab](https://github.com/RonanDavalan/dibab): sorts the administrative documents of a household on its own machines, with local language models; every session is journaled and `--rollback` undoes it.

**Windows**

- [WindowsOrchestrator](https://github.com/RonanDavalan/WindowsOrchestrator): PowerShell scripts for a reproducible configuration of dedicated Windows workstations.

### How the work is done

Language models write the code, under human direction and supervision: Claude Code (Anthropic) on most projects, Google Gemini, Grok and Claude on WindowsOrchestrator. The credits of each project say who did what; for WindowsOrchestrator, they are in section 8.4 of its [developer guide](https://github.com/RonanDavalan/WindowsOrchestrator/blob/main/docs/en-US/DEVELOPER_GUIDE.md).

### Elsewhere

- Website: [www.davalan.fr](https://www.davalan.fr/en/)
- LinkedIn: [Ronan Davalan](https://www.linkedin.com/in/ronan-davalan)

The project websites are available in English, French, German and Spanish.

En français : parcours, réalisations et CV sur [davalan.fr](https://www.davalan.fr) ; les sites des projets existent aussi en français.
