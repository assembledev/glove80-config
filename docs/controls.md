# Controls

Positions refer to the keys on Base. All five layers and their complete bindings
are defined in `config/glove80.keymap` in MoErgo's physical key order.

## Layers

| Layer | Access and purpose |
|---|---|
| Base | QWERTY typing and function keys |
| Lower | Tap either Lower key for the next key, or hold for navigation, keypad, media and brightness |
| Magic | Hold Magic; Bluetooth, RGB and firmware controls |
| Gaming | Press Base B + Right Arrow together; dedicated gaming bindings |
| Gaming Media | In Gaming, press physical Right Bracket + Page Down together for media and brightness |

The Gaming toggle has a 50 ms combo window. The same physical keys are F + C on
Gaming and toggle back to Base. Return to Base before using Magic.

A quick tap of Magic shows MoErgo's battery, connection and layer indicators.
Holding it enters Magic using MoErgo's usual 200 ms tap-preferred behavior.

## Right thumb keys

On Base and Lower, the physical right Alt position sends **Backspace**. The
physical Backspace position, previously mapped to Right Alt, is now a second
**Lower** key. Gaming is unchanged.

## Lower shortcuts

Both the original Lower key and the former Right Alt key use ZMK
[sticky layers](https://zmk.dev/docs/keymaps/behaviors/sticky-layer) with their
default settings. Tap and release either key, then press the desired key within
one second. Holding either key keeps Lower active for multiple keypresses until
you release it. If no other key is pressed during the hold, releasing it arms
the next key for one second.

| Keys on Lower | Action, in key order |
|---|---|
| F6 / F7 | Brightness down / up |
| 7 / 8 / 9 | Mute / volume down / volume up |
| U / I / O | Previous track / play-pause / next track |

The previous brightness, volume and media shortcut locations are cleared. These
shortcuts replace the previous keypad assignments on Lower at 7/8/9 and U/I/O;
Base still types the normal numbers and letters.

## Gaming media shortcuts

In Gaming, press physical Right Bracket + Page Down together (Gaming `=` and
Grave) within 50 ms to activate Gaming Media. Tap the combo for the next key
within one second, or hold it while using the shortcuts. The same physical
positions as on Lower control media and brightness throughout Gaming. The
individual combo keys retain their normal Gaming assignments and may wait up
to 50 ms for combo recognition.

| Keys on Gaming | Action, in key order |
|---|---|
| F1 / F2 | Brightness down / up |
| F7 / F8 / F9 | Mute / volume down / volume up |
| U / I / O | Previous track / play-pause / next track |

## Tap and hold

| Base key | Tap | Hold |
|---|---|---|
| F1–F5 | Corresponding function key | Send Super+F1–F5 once, then release Super |
| Print Screen | Print Screen | Super+Print Screen |
| 1 | 1 | Shift+1 |
| 7 | 7 | Shift+Slash |

These use ZMK's usual 200 ms hold threshold; function holds and the remaining
hold/taps use the default hold-preferred flavor. Workspace holds execute a
complete press/tap/release macro, so keeping the key held does not repeat the
shortcut or keep Super pressed. The host must bind Super+F1–F5 to workspaces.

## Close window

On Base (also inherited by Lower), double-tap the physical **=** key to send
**Alt+F4** and close the active window. ZMK tap dance measures the 250 ms
window from the first press: a second press within that window sends Alt+F4.
A single tap types `=` when the window expires or another key interrupts it;
holding past the window holds `=`. To type `==`, wait longer than 250 ms from
the first press before pressing again. Gaming is unchanged.

## Magic

| Shortcut | Action |
|---|---|
| Magic+T | RGB on/off |
| Magic+G | Next RGB effect |
| Magic+R / F | RGB brightness up/down |
| Magic+E / D | RGB hue up/down |
| Magic+Q / A | RGB speed up/down |
| Magic+Space / left Ctrl | Select Bluetooth profile 0 / 1 and prefer Bluetooth |
| Magic+left Shift / left Alt | Select Bluetooth profile 2 / 3 and prefer Bluetooth |
| Magic+left GUI | Prefer USB output |
| Magic+F1 | Clear the selected host Bluetooth bond |
| Magic+Print Screen | Clear all host Bluetooth bonds |
| Magic+Esc / Quote | Enter the left / right bootloader |
| Magic+Grave / Page Up | Reset the left / right half |

Magic+S and Magic+W are unassigned: there is no separate background-animation
toggle or lighting power-policy control. RGB uses MoErgo's effects and status
indicators; there are no custom per-key Lower highlights or palette controls.
RGB starts off according to the board defaults. Previously saved lighting state
can take precedence; Magic+T toggles it. See [MoErgo's RGB guide](https://docs.moergo.com/glove80-user-guide/rgb/).
