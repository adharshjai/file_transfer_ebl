# Settings used on the first working run (2026-12-05)

These are the values in `step3_transfer/config.local.json`. The password is not stored anywhere. Type it into the page each time.

## JEOL PC

| Setting | Value | Notes |
|---|---|---|
| `host` | `192.168.87.51` | Same address as the FileZilla site `eb0-jeoleb-eb-log` |
| `username` | `jeoleb` | |
| `protocol` | `ftp` | SFTP does not work, see below |
| `port` | default (21) | |
| `remote_pattern_dir` | `/home/eb0/jeoleb/job/user/test_aj` | Where the `.v30` files go |
| `remote_job_dir` | `/home/eb0/jeoleb/job/user/test_aj` | Where the `.jdf` `.sdf` `.jdi` files go |
| `convert_line_endings` | `true` | CRLF changed to LF for `.jdf` `.sdf` `.jdi` |
| `timeout_seconds` | `30` | |

Both remote folders are a test folder. Change them on the page (or in `config.local.json`) for a real job. Step 3 does not create folders on the JEOL PC, so make the folder in FileZilla first.

## Why FTP and not SFTP

The JEOL PC's SSH server only offers an old host key type. `paramiko` 5.1.0 refuses it with `Incompatible ssh peer (no acceptable host key)`. FTP sends the password unencrypted, so use it only on the instrument's private network.

## Windows PC setup

- Git 2.56.1 and Python 3.14.10, both installed with winget.
- The folder must sit in a short path such as `C:\EBL`. In a long path the SFTP package fails to load with `The filename or extension is too long`.
- `Setup_Step3.cmd` and `Start_Step3_UI.cmd` both ran as written.
- The page runs at `http://127.0.0.1:8733/` with a key that changes on every start. Use the link the window prints.

## First send

- Job folder: `C:\Users\Public\Documents\User Files\Wei Zhou\Chuan\4 inch wafer\100nA_32SQ_design_20250401`
- 8 files sent (3 `.v30`, 3 `.jdi`, 1 `.jdf`, 1 `.sdf`), checked by size. 8 files stayed on Windows (`.csv`, `.txt`, `.ftxt`, `.log`, `.Jobdeck`).
- Receipts are in `%LOCALAPPDATA%\EBL_Step3\receipts` on the Windows PC.

## Not yet confirmed

- Whether the JEOL software accepts the LF line endings. Check on the first real job.
