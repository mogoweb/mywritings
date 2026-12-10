

```
$ curl -fsSL "https://file1-cn.ugnas.com/nas-cli/install.sh" | sh

  ┌─────────────────────────────────────────┐
  │     UNC Installer                       │
  │     Ugreen NAS CLI for Cursor & Agents  │
  └─────────────────────────────────────────┘

  ⬇  Downloading unc v0.1.61 (linux/amd64)...
  ✅ SHA256 checksum verified
  📦 Extracting...
  ✅ Binary installed: /home/ut006007@uos/.local/bin/unc
  
  ⚠  /home/ut006007@uos/.local/bin is not in your PATH.
     Add it with:
       export PATH="/home/ut006007@uos/.local/bin:$PATH"
     Or add that line to ~/.bashrc / ~/.zshrc / ~/.zprofile
  
  📦 Installing agent skills from the release catalog...
  ✅ SHA256 checksum verified
  ✅ Skills → ~/.agents/skills/unc (12 files)
  ✅ Skills → ~/.claude/skills/unc (12 files)
  ✅ Skills → ~/.cursor/skills/unc (12 files)
  ✅ Skills → ~/.workbuddy/skills/unc (12 files)
  ✅ Skills → ~/.cline/skills/unc (12 files)
  ✅ Cached skills → ~/.unc/skills/unc (12 files)

  🎉 Installation complete!
  
  Next steps:
    unc version                    # verify CLI
    unc auth login                 # login to your NAS
    Open Cursor — the unc skill is at ~/.cursor/skills/unc/

ut006007@PE012823:~/work/myprojects/mywritings$ unc version
{
  "success": true,
  "version": "0.1.61",
  "commit": "13f402b",
  "build_time": "2026-11-02T09:44:58Z",
  "version_string": "0.1.61 (13f402b, 2026-11-02T09:44:58Z)"
}

```

