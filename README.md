# Undertale Fonts Collection

A collection of custom pixel-perfect `.ttf` fonts made by me for various Undertale fangames and Godot projects.

## Included Fonts
- **`DTX Papyrus extended.ttf`** - **670 glyphs**
  - Remastered DustTrust X Papyrus font with aligned uppercase metrics and fixed lowercase proportions.
  - Supports Basic Latin, extended diacritics (Adobe Latin 4, Vietnamese, Pinyin), Russian, and extended Cyrillic.
- **`UT Comic Sans Extended.ttf`** - **583 glyphs**
  - Extended Undertale Sans dialogue font based on the original pixel layout.
  - Supports Latin, Slavic Cyrillic, Greek, currencies, fractions, and typographic punctuation.
- **`Comic Serif Extended.ttf`** - **583 glyphs** *(yes, I just duplicated the previous font and modified it)*
  - Custom version of Comic Sans with serifs for dialogues.


## Usage Notes (Godot Engine)
- **Native Size:** `16 px` (or integer multiples like `32 px`, `48 px`) for crisp pixel-perfect rendering without blurring.
- **Anti-aliasing:** Disable anti-aliasing and subpixel positioning in `FontFile` import settings for sharp edges.
- **Baseline:** All fonts share aligned baselines and export metrics directly compatible with Godot 4 (I checked, I use this engine).

![Godot 4](https://img.shields.io/badge/Godot%20Engine-478CBF?logo=godotengine&logoColor=fff&style=flat)

## Credits
- Created and maintained by **Alexander Dobrov ([me](https://github.com/sashado))**.  
- Original Undertale fonts & concepts by Toby Fox (well actually not Toby Fox - he just shrank existing fonts and done, but I'm too lazy to write a huge credits list).
- DustTrust X Papyrus font (lowercase) by the DTX team.
