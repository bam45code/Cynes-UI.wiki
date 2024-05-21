# Controls

## Default Key Mappings
- **Up**: Arrow Up
- **Down**: Arrow Down
- **Left**: Arrow Left
- **Right**: Arrow Right
- **A**: Z
- **B**: X
- **Select**: A
- **Start**: S

## Changing Key Mappings
To change the key mappings, modify the `key_mappings` dictionary in `emulator_gui.py`.

```python
self.key_mappings = {
    "Up": NES_INPUT_UP,
    "Down": NES_INPUT_DOWN,
    "Left": NES_INPUT_LEFT,
    "Right": NES_INPUT_RIGHT,
    "z": NES_INPUT_A,
    "x": NES_INPUT_B,
    "a": NES_INPUT_SELECT,
    "s": NES_INPUT_START
}
```
