# HOTAS input display

A flight stick and gamepad input overlay for OBS, styled like a helicopter cockpit instrument panel. It shows the stick position on a round instrument, levers for throttle and rudder, the hat switch, and lit switches for each button.

It is one HTML file. It reads your stick with the browser Gamepad API, so you do not need to install software or run a background app.

![Overlay preview](preview.png)

## Setup

1. Open the [setup page](https://pual117.github.io/hotas-overlay/) in Chrome or Edge.
2. Press a button on each controller. The browser only shows a controller to a page after it gets input. Pedals have no buttons, so push them all the way.
3. Click **Detect** next to each control, then move that control. For the hat, click **Detect** and press the hat or D-pad in any direction. You can also watch the raw axis bars and buttons and pick them by hand.
4. Under **Switches**, keep only the buttons you want on the panel, put them in order with the arrows, and give each one a label.
5. Set the panel style and size. The preview shows what OBS will show.
6. Click **Copy URL**.
7. In OBS, add a **Browser** source. Uncheck **Local file**, paste the URL, and set the size to match the preview (the default is 460 × 276).
8. Press a controller button once with OBS open so the overlay sees the stick.

To change settings later, open your OBS URL in a browser again. Your settings load into the setup page. After you change them, copy the new URL into OBS.

## Several USB devices in one overlay

If your stick, throttle and pedals are separate USB devices, you only need one browser source. The page reads every connected controller. **Detect** finds the device and the axis or button together. You can also pick the device by hand in the list next to each control. Controls you do not change read from the **Main device**.

## Bars from buttons

A slot can read two buttons instead of an axis. Set its input to **Two buttons** and pick a Minus and a Plus button. Plain buttons give -100, 0 or 100, for example yaw on the bumpers. Analog triggers move the bar partway, for example collective on LT and RT. Use the **Centered** scale for these. A normal browser always shows the setup page, and OBS always shows only the overlay.

## Notes

- Tested with a Thrustmaster T.Flight HOTAS X. Gamepads and other sticks should work with **Detect**, but they are untested.
- Gamepads have no hat axis. Choose **D-pad** for the hat, or let **Detect** find it.
- Devices are told apart by their USB vendor and product ID. Two identical devices (for example two of the same stick) cannot be told apart.
- Do the setup in Chrome or Edge. OBS uses Chromium, and Firefox can number axes and report the hat differently.
- Your settings are stored in the part of the URL after `#`. Browsers do not send that part to the server, and the page sends no data anywhere. The only outside request is the PT Sans Narrow font from Google Fonts.
- You can also download `index.html` and use it as a local file. Open it in a browser for setup, and the copied URL will point at the file on your PC.

## License

MIT. See [LICENSE](LICENSE).
