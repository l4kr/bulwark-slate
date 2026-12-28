# Slate

Cool greys with rounded panes on a darker frame, for [Bulwark Webmail](https://github.com/bulwarkmail/webmail). Light and dark.

![Slate in light and dark](media/banner.webp)

- The sender leads each row. Unread mail is bold, and read mail steps back.
- Folder icons keep their colours.
- Folders follow the density setting.
- The text is set in Hanken Grotesk, which Bulwark already carries. A font picked in the accessibility settings still wins.

| Light | Dark |
| --- | --- |
| ![Mail in light](media/screenshots/1-mail.webp) | ![Mail in dark](media/screenshots/2-mail-dark.webp) |

## Install

Open **Admin → Marketplace** in Bulwark and install Slate by l4kr.

To install a copy by hand, pack it and upload `slate.zip` under **Admin → Themes**:

```bash
zip -r slate.zip manifest.json theme.css skin.css
```

## Licence

AGPL-3.0
