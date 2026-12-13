# Project management for Codex

Use this skill to initialize a project or review an existing repository. It helps
map workflows to tests, reduce duplicate guidance and define artifact ownership.
It runs on request and has no package dependencies or background service.

## Install

Review [the instructions](SKILL.md) first. From a directory where you want to
keep the repository, clone it once with Git. Skip the clone if already present.

```shell
git clone https://github.com/MaBoyuan233/Agent_Skills_and_Plugins.git
cd Agent_Skills_and_Plugins
```

From the repository root, copy this skill into your user skills directory.
The commands stop if an installed copy exists.

### Windows PowerShell

```powershell
$base = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skills = Join-Path $base 'skills'
$target = Join-Path $skills 'project-management'
if (Test-Path -LiteralPath $target) { throw "Review existing skill at $target" }
New-Item -ItemType Directory -Force -Path $skills | Out-Null
Copy-Item -LiteralPath ./project-management -Destination $target -Recurse
Get-FileHash ./project-management/SKILL.md, "$target/SKILL.md"
```

### macOS or Linux

```sh
skills="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills" && test ! -e "$skills/project-management" &&
  cp -R project-management "$skills/" &&
  cmp project-management/SKILL.md "$skills/project-management/SKILL.md"
```

Restart Codex and open your target workspace. Check the skill picker for
`$project-management`. Try a read-only request first.

> Use $project-management to audit this repository. Identify duplicate guidance,
> ownership gaps and missing checks. Present a plan before editing.

For a new workspace try "Use $project-management to initialize this project with
a first runnable example, a verification command and concise agent instructions."

## Update or remove

Run `git pull --ff-only` in the skills checkout. Compare the installed folder
with this one, preserve local changes outside the skills directory and move the
previous installation there before repeating the copy step. To uninstall, move
only the installed project-management folder outside skills and restart Codex.
