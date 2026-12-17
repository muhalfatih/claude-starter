# claude-starter

Rumah skill `/muhalfatih-project-setup`: setup proyek Next.js + shadcn (monorepo pnpm + Turborepo) beserta aturan kerja Claude Code. Skill menyalin `CLAUDE.md`, `AGENTS.md`, dan `.gitignore`, menanyakan kebutuhan proyek, memasang modul aturan ke `docs/rules/`, lalu membuat scaffold monorepo.

```
.claude/skills/muhalfatih-project-setup/
├── SKILL.md      instruksi setup
├── templates/    CLAUDE.md, AGENTS.md, gitignore (sumber utama)
└── modules/      modul aturan, disalin ke docs/rules/ sesuai jawaban
```

## Pasang skill secara global (sekali)

Symlink ke folder skill di repo ini, agar perubahan skill langsung berlaku setelah `git pull`.

**Claude Code di WSL/Linux/macOS:**

```bash
mkdir -p ~/.claude/skills
ln -s ~/claude-starter/.claude/skills/muhalfatih-project-setup ~/.claude/skills/muhalfatih-project-setup
```

**Claude Code di Windows** (PowerShell; butuh Developer Mode atau admin, karena junction tidak bisa menunjuk ke path `\\wsl.localhost`):

```powershell
New-Item -ItemType SymbolicLink `
  -Path "$env:USERPROFILE\.claude\skills\muhalfatih-project-setup" `
  -Target "\\wsl.localhost\Ubuntu\home\muhalfatih\claude-starter\.claude\skills\muhalfatih-project-setup"
```

## Pakai di proyek baru

```bash
mkdir proyek-baru && cd proyek-baru
claude
```

Lalu ketik `/muhalfatih-project-setup`.

## Memperbarui

```bash
cd ~/claude-starter && git pull
```

Saat mengubah `CLAUDE.md`, `AGENTS.md`, atau `.gitignore` di repo ini, ubah `templates/` dulu lalu salin ke root (lihat "Pemeliharaan" di `SKILL.md`).
