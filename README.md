# file_transfer_ebl

Step 3 of the EBL write workflow: copy one BEAMER / visualJob export from the Windows PC to the JEOL JBX-8100FS Linux PC. It only copies files. It never runs a command on the JEOL PC.

| Path | What it is |
|---|---|
| `step3_transfer/` | The transfer script, the browser page and the Windows launchers. Start with its `README.md`. |
| `step3_transfer/config.local.json` | The JEOL PC settings this lab uses. No password. |
| `SETTINGS_USED.md` | The settings and PC setup from the first working run, with the reasons. |
| `example_data/` | One example job. The tests use it. |
| `CLAUDE.md` | Rules for Claude when you say "let's run step 3". |

Keep this repository private. It names the instrument's network address and login user.
