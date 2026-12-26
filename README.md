# Daww SpaceHey asset pack

Saját készítésű fájlok az Extreme profilhoz:

- `daww-chain.png` — átlátszó hátterű, fémes lánckép
- `blinkie-void-signal.gif`
- `blinkie-pihi-mode.gif`
- `blinkie-darkwave.gif`
- `blinkie-old-internet.gif`
- `blinkie-friendly-ghost.gif`
- `asset-preview.png` — előnézet

## SpaceHey-be illesztés külső linkekkel

A fájlokat először olyan helyre kell feltölteni, ahonnan közvetlen kép-URL érhető el. Utána az alábbi kódban a `CHAIN_URL` és a `BLINKIE_..._URL` helyekre a közvetlen linkek kerülnek.

```html
<img src="CHAIN_URL" alt="" style="display:block;width:100%;height:46px;object-fit:cover;filter:drop-shadow(0 4px 5px rgba(0,0,0,.85));">

<div style="display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin:10px 0 12px;">
  <img src="BLINKIE_VOID_SIGNAL_URL" alt="VOID SIGNAL" width="150" height="20">
  <img src="BLINKIE_PIHI_MODE_URL" alt="PIHI MODE" width="150" height="20">
  <img src="BLINKIE_DARKWAVE_URL" alt="DARKWAVE" width="150" height="20">
  <img src="BLINKIE_OLD_INTERNET_URL" alt="OLD INTERNET" width="150" height="20">
  <img src="BLINKIE_FRIENDLY_GHOST_URL" alt="FRIENDLY GHOST" width="150" height="20">
</div>
```

A lánc CSS-háttérként is használható, ha ismétlődő sáv kell:

```css
--daww-chain:url("CHAIN_URL");
```
