# Grid UI Custom CSS for WLED

[`grid-ui.css`](grid-ui.css) is a custom CSS skin for the WLED web UI's PC mode (kept down to 768px wide; WLED itself switches to the swipe layout below 1024px), based on [Grid UI for WLED](https://gist.github.com/JokerGTS/eafdbd50586b341602d5943ee72f0719) by JokerGTS. It lays the effects and palettes out as rows of buttons sized to fit each name (and an effect's icons), floats the selected effect, and turns Segments and Presets into side panels that slide out from the right edge.

![Grid UI Custom CSS](wled-grid-ui.png)

To install: **Config** → **User Interface** → tick **Enable custom CSS**, then upload the file under **Custom CSS**. WLED stores it as `/skin.css`.

To customize, edit the **SETTINGS** block at the top of the file before uploading:
- `--accent`: the primary colour (default purple `#823CB4`; the original skin used orange `#B4703C`).
- `--bg`: the background. `inherit` (default) lets WLED's own background (theme colour or background image) show through, `var(--bg-theme)` is the skin's navy, and `var(--bg-dark)` is near-black.
- `--panel-bg`: background of the Segments and Presets panels (default 85% near-black), so an open panel hides the buttons under it. With a solid `--bg` you can set it to the same value.
- `--pin-segments` / `--pin-presets`: `0` collapses the panel to an edge strip that slides out on hover and stays out while you're typing in it; `1` pins it open as its own column.
- `--slider-cols`: effect sliders per row, `3` (default) or `2`. Sliders keep their normal order and sit at the bottom of the screen; an effect's unused sliders leave no gaps, and a partly filled row goes at the top, centred.