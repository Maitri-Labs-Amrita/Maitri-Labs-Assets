# Twitter / X

| File | Upload as | Size |
|---|---|---|
| `twitter-avatar.png` | Profile photo (Twitter crops it to a circle) | 1000 × 1000 |
| `twitter-banner.png` | Header | 1500 × 500 |

- `twitter-avatar.svg` is the source for the avatar: the M mark on a full-bleed navy square,
  with more padding than `logos/maitri/mark/dark-filled/` so the whole M sits inside the circle.
- `banner.html` is the source for the banner. The logo and tagline sit in the upper middle
  because the profile photo covers the bottom-left of the header. `_lockup-tight.svg` is the
  dark lockup with its padding trimmed, used by `banner.html`.

Re-render after editing:

```
CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
cd social/twitter
"$CH" --headless --hide-scrollbars --force-device-scale-factor=1 --window-size=1500,500 --screenshot="$PWD/twitter-banner.png" "file://$PWD/banner.html"
"$CH" --headless --hide-scrollbars --force-device-scale-factor=1 --window-size=1000,1000 --screenshot="$PWD/twitter-avatar.png" "file://$PWD/twitter-avatar.svg"
```

The tagline uses Avenir Next (built into macOS); on another system Chrome falls back to Helvetica Neue or Arial.
