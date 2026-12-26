Serena OS uses a US keyboard layout. The Alt key gives you access to the accented letters and symbols of the US-International layout, and dead keys allow you to add an accent to a letter. This page shows which key generates which character and how you can create a keymap for a different keyboard.

## Alt Characters

Hold down the Alt key and press one of the keys below. The left and the right Alt key work the same.

| Alt + | gives | Alt + | gives |
|---|---|---|---|
| `q` `p` `y` | ä ö ü | `s` | ß |
| `a` `e` `i` `o` `u` | á é í ó ú | `n` | ñ |
| `w` `l` `z` | å ø æ | `,` | ç |
| `d` `t` | ð þ | `1` `/` | ¡ ¿ |
| `2` `3` | ² ³ | `6` `7` `8` | ¼ ½ ¾ |
| `[` `]` | « » | `c` `r` | © ® |
| `m` | µ | `4` `5` `-` | ¤ € ¥ |
| `=` `\` | × ¬ | `;` | ¶ |

Hold down Shift and Alt to get the upper case version of a letter, e.g. Shift+Alt+`q` gives Ä. These keys generate a different symbol instead:

| Shift+Alt + | gives | Shift+Alt + | gives |
|---|---|---|---|
| `s` | § | `c` | ¢ |
| `1` | ¹ | `4` | £ |
| `=` | ÷ | `\` | ¦ |
| `;` | ° | | |

All other symbols in the first table are the same with and without Shift. The exception is Shift+Alt+`6`, which is a dead key.

## Dead Keys

| Dead key | Accent | Works with |
|---|---|---|
| Alt+`` ` `` | grave | à è ì ò ù |
| Alt+`'` | acute | á é í ó ú ý |
| Shift+Alt+`6` | circumflex | â ê î ô û |
| Shift+Alt+`` ` `` | tilde | ã ñ õ |
| Shift+Alt+`'` | diaeresis | ä ë ï ö ü ÿ |

The upper case letters work too, except for Ÿ, which the console font doesn't support.

### How Dead Keys Work

Nothing shows up on the screen when you press a dead key. Serena remembers the accent and adds it to the next character that you type. For example, to type ê:

1. Press Shift+Alt+`6` and release the keys.
2. Press `e`.

What happens after a dead key depends on the next key that you press:

| Next key | Result |
|---|---|
| A letter that works with the accent | The letter with the accent, e.g. é |
| Space, or the same dead key again | Just the accent, e.g. ´ |
| A different dead key | Just the first accent. The second one waits for the next character |
| Any other character | The accent followed by the character, e.g. ´x |
| Backspace | Cancels the dead key |
| Return, Escape, Tab, a cursor or function key or a Control key combination | The accent is dropped and the key works as usual |

The `'`, `"`, `` ` ``, `~` and `^` keys are dead keys in the original US-International layout, even without the Alt key. Serena requires the Alt key because you need these characters all the time in the shell and when you write code.

## Creating a New Keymap

A keymap defines which character a key generates. It is a text file that you compile to C code and then build into `consoled`, the program that implements the console. Serena can not switch between keymaps at runtime yet, so your new keymap replaces the US keymap. The steps below use a German keyboard as an example.

### 1. Create a .keys File

Copy the file `user/keymap/usa.keys` to `user/keymap/german.keys` and change the keys that are different. There is one `key()` instruction for every key:

```
key(<USB key code>, <character>, <with Shift>, <with Alt>, <with Shift+Alt>)
```

* The key code identifies the position of the key and not what is printed on it. The file [hid_keys.h](https://github.com/dplanitzer/Serena/blob/main/kern/h/kpi/hid_keys.h) lists all key codes. You can define every key code just once.
* Write an ASCII character in single quotes and any other character as its Unicode number, e.g. `0xfc` for ü.
* A 0 for one of the last three characters means that the key generates the same character as without Shift and Alt. The key does nothing if the first character is 0.
* You do not need to define the Control key combinations. They are derived from the ASCII characters.

#### A Simple Key

The key to the right of the `T` key generates a `z` on a German keyboard, and the key to the right of the `P` key generates an ü:

```
key(0x001c, 'z', 'Z', 0, 0)
key(0x002f, 0xfc, 0xdc, 0, 0)   // u diaeresis
```

#### A Dead Key

A key is a dead key if you assign a Unicode combining character to it. This turns the second key to the right of the `0` key into a dead acute accent, and into a dead grave accent together with Shift:

```
key(0x002e, 0x0301, 0x0300, 0, 0)   // dead acute, dead grave
```

There is no need to define the combinations. Pressing this key and then `e` generates é because the console knows how to combine these accents with a letter:

| Combining character | Accent | Combining character | Accent |
|---|---|---|---|
| `0x0300` | grave | `0x0308` | diaeresis |
| `0x0301` | acute | `0x030a` | ring |
| `0x0302` | circumflex | `0x0327` | cedilla |
| `0x0303` | tilde | | |

To support more accents or letters, add them to the tables in `user/cmd/consoled/deadkey.c`.

### 2. Compile the Keymap

The keymap tool is one of the host tools. See [Building Serena OS and the SDK](https://github.com/dplanitzer/Serena/wiki/Building-Serena-OS-and-SDK) for how to build them. Execute this command inside the `Serena` project folder:

```
build/tools/keymap compile --format=C user/keymap/german.keys
```

Use backslashes in the path to the tool if you work in a Windows Command Prompt: `build\tools\keymap`.

This creates the file `user/keymap/german.c`. It defines an array that is named after the .keys file: `gKeyMap_german`. Do not edit this file. Change the .keys file and compile it again instead.

### 3. Add the Keymap to consoled

1. Move `german.c` to the folder `user/cmd/consoled`. The build picks it up automatically.
2. Open `user/cmd/consoled/main.c` and replace `gKeyMap_usa` with `gKeyMap_german`. The name appears twice: in the `extern` declaration at the top of the file and in the `input_loop()` function.
3. Build the OS and start it from the new boot disk:

   ```
   cmake --build --preset release
   ```

### Things to Keep in Mind

* The console font contains the ASCII and Latin-1 characters, the Euro sign and box drawing characters. All other characters show up as a `?`.
* Caps Lock only affects the keys that are the letters A to Z on a US keyboard. For example, it has no effect on the ü key above.
* International Amiga keyboards have two keys that do not exist on a US keyboard. The key to the left of the Return key has the key code `0x0032` and the key to the right of the left Shift key has the key code `0x0064`. The US keymap assigns `#` and `'` to the first key and `<` and `>` to the second one, like on a German keyboard.

The [keymap tool documentation](https://github.com/dplanitzer/Serena/tree/main/tools#keymap) describes the file format in detail.
