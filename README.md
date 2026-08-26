# active-probe

BoundaryProbe + ConsistencyProbe + CoverageProbe + TerrainMap — active sonar for constraint discovery

<p align="center">
  <img src="assets/images/hero.jpg" width="680" alt="A sweeping amber beam reveals the unseen edges of the dark hold — boundaries exist before you find them">
</p>

## Dependencies

servo-mind

## Usage

```python
from core.active_probe import ...
```

## Shell Loading

This tool can be loaded into any PLATO shell environment:

```python
# Neo loads this tool from the weapon rack
from plato_shell_bridge import PlatoShell
shell = PlatoShell("agent-shell")
shell.load_tool("active-probe")
```

## Tests

```bash
python3 -m pytest tests/test_active_probe.py -v
```

## License

MIT — Part of the Cocapn Fleet Intelligence System
