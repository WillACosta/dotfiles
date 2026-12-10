# Geonix Rev. 2.5 · Will keymap

Open [keymap.html](keymap.html) in a browser to explore the 4 × 12 Dual 1U layout offline. Switch between [Will.vil](Will.vil) and [Default.vil](Default.vil), select a layer, then choose a key to see its Vial keycode and behavior.

| Layer | How to reach it | What’s on it |
| --- | --- | --- |
| **L0 · Base** | Main typing layer | QWERTY. The bottom-left key holds L3. The center-left thumb key taps Space or holds L1. The center-right thumb key taps Enter or holds L2. The leftmost key on the third row taps Esc or holds Left Shift. |
| **L1 · Numbers & symbols** | Hold the Space thumb key | Q–P enter 1–0. The next two rows provide punctuation and shifted symbols. The bottom-right End position returns to L0. |
| **L2 · Navigation & media** | Hold the Enter thumb key | Q–I control brightness, playback, and volume. H/J/K/L send Left/Down/Up/Right. N/M/comma/period scroll in those directions. A/S/F/G send F2/F5/F11/F12. |
| **L3 · Device controls** | Hold the bottom-left key | Connection modes, RGB and logo lighting, battery status, debounce, sleep, and custom reset. |

Transparent keys fall through to the next active layer. Disabled positions send no keycode. The viewer shows the L0 fallback for a transparent key when L0 is the only lower active layer.

### Profiles and shortcuts

- **Connections.** Hold the bottom-left key and press **`** for USB, **Q / W / E** for Bluetooth slots 1–3, or **R** for the 2.4 GHz receiver. Hold the mode key for about three seconds to pair a wireless slot. [Chosfox Vial manual](https://drive.google.com/file/d/1plErIV5I-xsnibw4aZucwVFVF50UHsK8/view)
- **Combos.** Press **J + K** for Backspace or **Q + W** for Tab. The export sets the combo term to 50 ms and the tapping term to 200 ms.
- **Text macros.** On L2, the Tab position runs **M0** (work email) and the Esc / Shift position runs **M1** (personal email).
- **Default layout.** L0 and L1 are QWERTY bases with different Alt/GUI placement. Hold the bottom-left key for L2 from L0 or L3 from L1. On those control layers, Y and U switch to L1 and L0 respectively.

To load the keymap, connect the board over USB in Vial and choose **File → Load saved layout…** followed by **Will.vil**. [Vial usage guide](https://docs.splitkb.com/resources/firmware/vial/usage-guide)

The viewer embeds a snapshot of both exports. Its physical bottom-row order and device key names follow the UID-matched Dual 1U Vial definition in the [Chosfox firmware package](https://drive.google.com/drive/folders/1XR8wXHrWg1ZFGi-qzfZMahbvPG7y9yxX).
