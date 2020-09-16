Ajour supports custom user generated themes.

To add a new theme, save it as a YAML file. E.g. `example.yml`.

And place it in a folder titled `themes`, in this location:

macOS / Linux:
- `$HOME/.config/ajour/themes`

Windows:
- `%APPDATA%\ajour\themes`

Below are some examples based on popular editor themes.

# [Dracula](https://draculatheme.com/)
```yaml
name: Dracula
palette:
  primary: '#4ef67a'
  secondary: '#e970b7'
  surface: '#44475a'
  on_surface: '#ebebe5'
  background: '#282a36'
  error: '#ff5555'
```

# [Gruvbox](https://github.com/morhetz/gruvbox)
```yaml
name: Gruvbox Dark
palette:
  primary: '#689D6A'
  secondary: '#B48EAD'
  surface: '#3c3836'
  on_surface: '#FBF1C7'
  background: '#282828'
  error: '#CC241D'
```
```yaml
name: Gruvbox Light
palette:
  primary: '#689D6A'
  secondary: '#B48EAD'
  surface: '#eadbb4'
  on_surface: '#3C3836'
  background: '#FBF1C7'
  error: '#CC241D'
```

# [Nord](https://www.nordtheme.com/)
```yaml
name: Nord
palette:
  primary: '#A3BE8C'
  secondary: '#B48EAD'
  surface: '#4c566a'
  on_surface: '#d8dee9'
  background: '#2E3440'
  error: '#BD6069'
```

# [Solarized](https://ethanschoonover.com/solarized/)
```yaml
name: Solarized Dark
palette:
  primary: '#c84b1b'
  secondary: '#1f85d0'
  surface: '#093642'
  on_surface: '#7f8d8f'
  background: '#012b36'
  error: '#b33232'
```
```yaml
name: Solarized Light
palette:
  primary: '#c84b1b'
  secondary: '#1f85d0'
  surface: '#eee8d5'
  on_surface: '#596e75'
  background: '#fdf6e3'
  error: '#b33232'
```

# Outrun
```yaml
name: Outrun
palette:
  primary: '#f7249e'
  secondary: '#a371f8'
  surface: '#080617'
  on_surface: '#8f559c'
  background: '#0d0921'
  error: '#e61f42'
```