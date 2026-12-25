# Dotfiles notes

- `~/.zprofile` is deliberately not in this repo. It stays machine-local: OrbStack
  adds its own shell setup line there. Do not add a `link/.zprofile`; everything in
  `link/` is symlinked into `$HOME`, so it would replace the local file.
