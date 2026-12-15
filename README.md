# myQR – QR Code Generator

A free little QR code generator by **Every-Soft**. No ads, no watermark,
no account, no tracking: everything runs in your browser and works offline.

Type a text or link, pick size, colors and error correction level, and
download the QR code as a PNG – or copy it straight to your clipboard.

## Features

- Live preview while you type
- Text and links, including umlauts and emoji (UTF-8)
- Image size: 256, 512, 768 or 1024 px PNG, with proper quiet zone
- Foreground and background color pickers, with a warning when the
  contrast is too low for scanners
- Error correction levels L (~7%), M (~15%), Q (~25%) and H (~30%)
- Download as PNG or copy the image to the clipboard
- Byte counter and QR version display, clear message when the text is
  too long (max. 271 bytes at level L, 119 bytes at level H)
- 8 languages: English, Deutsch, Español, Français, Italiano, 中文,
  हिन्दी, Русский

## Usage

Open `index.html` in any modern browser. That's it – a single file, no
installation, no build step. You can also put it on any static web host
(for example GitHub Pages).

## Privacy

Your text is never saved and never sent anywhere. Only your settings
(language, size, colors, error correction level) are stored in your
browser's localStorage so the tool remembers them next time.

## How it works

The QR code generation is implemented directly in the single HTML file –
no external library and no CDN. It encodes the text in byte mode (UTF-8)
at QR versions 1–10 with Reed–Solomon error correction, block
interleaving and mask evaluation according to ISO/IEC 18004.

## Support

myQR is free. If it helps you, you can support Every-Soft here:
https://www.paypal.me/MLehnen611

## License

MIT – see [LICENSE](LICENSE).
