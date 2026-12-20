<a href="https://instagram.com/ruelapins">
  <img src="assets/banner.jpg" alt="ruelapins: digital creator. Famous paintings, rebuilt in code, one character at a time." width="100%">
</a>

<p align="center">
  <a href="https://instagram.com/ruelapins"><img src="https://img.shields.io/badge/instagram-@ruelapins-ff9646?style=for-the-badge&logo=instagram&logoColor=white&labelColor=0d0b0a" alt="Instagram @ruelapins"></a>
  <a href="https://github.com/ruelapins/ascii-masterpieces"><img src="https://img.shields.io/badge/code-ascii--masterpieces-f4ecde?style=for-the-badge&logo=github&logoColor=white&labelColor=0d0b0a" alt="ascii-masterpieces repo"></a>
  <img src="https://img.shields.io/badge/series-3%20%2F%2030-ffd27a?style=for-the-badge&labelColor=0d0b0a" alt="series 3 of 30">
</p>

<br>

<p align="center">
  <img src="assets/terminal.svg" alt="$ python ascii_masterpiece.py starry_night.jpg --level high" width="720">
</p>

<p align="center">
  <img src="assets/avatar_ascii.gif" alt="ruelapins avatar: a glowing head planter with a fern, in ASCII" width="200">
</p>

<p align="center">
  I take the paintings everyone knows and rebuild them with nothing but text.<br>
  Every brushstroke becomes a character. Every piece is a single Python file.
</p>

<br>

## `01` &nbsp;gallery

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/starry_night.gif" width="100%" alt="The Starry Night rebuilt in ASCII characters"><br>
      <b><code>starry_night.py</code></b><br>
      <sub>Vincent van Gogh · 1889</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/the_miracle.gif" width="100%" alt="A Baroque altarpiece from Genoa rebuilt in ASCII characters"><br>
      <b><code>the_miracle.py</code></b><br>
      <sub>Baroque altarpiece · Genoa</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/the_scream.gif" width="100%" alt="The Scream rebuilt in ASCII characters"><br>
      <b><code>the_scream.py</code></b><br>
      <sub>Edvard Munch · 1893</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>new pieces land on <a href="https://instagram.com/ruelapins">instagram</a> first · the code for every piece in <a href="https://github.com/ruelapins/ascii-masterpieces">ascii-masterpieces</a></sub></p>

<br>

## `02` &nbsp;how it's made

<table>
  <tr>
    <td width="33%" valign="top">
      <b>① read</b><br>
      The painting is scaled down to a grid of cells. Each cell keeps its colour and its brightness.
    </td>
    <td width="33%" valign="top">
      <b>② rebuild</b><br>
      Brightness picks a character from a 58-glyph ramp, from <code>&nbsp;.</code> to <code>@$</code>. Colour paints it.
    </td>
    <td width="33%" valign="top">
      <b>③ animate</b><br>
      A camera starts inside the letters and pulls back while the code scrolls. Then the piece comes alive.
    </td>
  </tr>
</table>

```python
RAMP = " .`'^,:;-~=+<>il!?rcvunxzjftLCJUYXZO0Qoahkbdpqwm*#MW&8%B@$"

def paint(img, cols):
    rows = cols * img.height // img.width // 2  # cells are twice as tall as wide
    small = img.resize((cols, rows))            # one pixel = one character
    light = np.asarray(small.convert("L")) / 255
    chars = (light * (len(RAMP) - 1)).astype(int)  # brightness -> glyph
    return chars, np.asarray(small)             # glyph + its colour
```

<br>

## `03` &nbsp;toolbox

<p>
  <img src="https://img.shields.io/badge/Python-0d0b0a?style=flat-square&logo=python&logoColor=ffd27a" alt="Python">
  <img src="https://img.shields.io/badge/NumPy-0d0b0a?style=flat-square&logo=numpy&logoColor=ffd27a" alt="NumPy">
  <img src="https://img.shields.io/badge/Pillow-0d0b0a?style=flat-square&logo=python&logoColor=ffd27a" alt="Pillow">
  <img src="https://img.shields.io/badge/FFmpeg-0d0b0a?style=flat-square&logo=ffmpeg&logoColor=ffd27a" alt="FFmpeg">
  <img src="https://img.shields.io/badge/JavaScript-0d0b0a?style=flat-square&logo=javascript&logoColor=ffd27a" alt="JavaScript">
  <img src="https://img.shields.io/badge/output-4K%20·%209%3A16-0d0b0a?style=flat-square" alt="4K, 9:16">
</p>

## `04` &nbsp;say hi

- 🎨 **Send me a painting.** DM [@ruelapins](https://instagram.com/ruelapins) and it might become the next `.py`.
- 🧪 **Make your own.** Clone [ascii-masterpieces](https://github.com/ruelapins/ascii-masterpieces) and run it on any image.
- ⭐ **Like the work?** A star on the repo helps more than you think.

<br>

```text
                .:-=+*#%@  ruelapins  @%#*+=-:.
                 code is the brush, text is the paint
```
