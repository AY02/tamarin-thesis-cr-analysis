# Rules for Claude

## Where to write

- Never write outside this project's directory. This includes the home directory,
  `/tmp`, and system-wide installs.
- Put everything you create or download in `.scratch/` (ignored by git): temporary
  files, logs, scripts, tools, caches and build output.
- Tools that write elsewhere by default (caches, configuration, temporary files) must
  be redirected to `.scratch/`, for example through environment variables. If that is
  not possible, ask before running them.
- Change project files outside `.scratch/` only when the user asks for it.
