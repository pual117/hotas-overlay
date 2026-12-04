# HOTAS input display

A flight stick input overlay for OBS, styled like a helicopter cockpit instrument panel. It shows the stick position on a round instrument, levers for throttle and rudder, the hat switch, and lit switches for each button.

It is one HTML file. It reads your stick with the browser Gamepad API, so you do not need to install software or run a background app.

![Overlay preview](preview.png)

## Setup

1. Open the [setup page](https://pual117.github.io/hotas-overlay/) in Chrome or Edge.
2. Press any button on your stick. The browser only shows a controller to a page after a button press.
3. Click **Detect** next to each control, then move that control. For the hat, click **Detect** and press the hat in any direction. You can also watch the raw axis bars and pick axes by hand.
4. Set labels, the number of switches, switch legends and the panel style. The preview shows what OBS will show.
5. Click **Copy URL**.
6. In OBS, add a **Browser** source. Uncheck **Local file**, paste the URL, and set the size to match the preview (the default is 460 × 276).
7. Press a stick button once with OBS open so the overlay sees the stick.

To change settings later, open the URL in a browser again. A normal browser always shows the setup page, and OBS always shows only the overlay.

## Notes

- Tested with a Thrustmaster T.Flight HOTAS X. Other DirectInput sticks should work with **Detect**, but they are untested.
- Do the setup in Chrome or Edge. OBS uses Chromium, and Firefox can number axes and report the hat differently.
- Your settings are stored in the part of the URL after `#`. Browsers do not send that part to the server, and the page sends no data anywhere. The only outside request is the PT Sans Narrow font from Google Fonts.
- You can also download `index.html` and use it as a local file. Open it in a browser for setup, and the copied URL will point at the file on your PC.

## License

MIT. See [LICENSE](LICENSE).
