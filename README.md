# Discord Desktop — Inline Text Preview DoS (Bidirectional Text)

Sending **multiple** `POC.txt` files into a channel causes a full freeze of the Discord desktop client for everyone viewing it. The inline preview renders automatically — no click needed.

```
U+0710 U+200E U+0712 U+200E U+0713 U+200E U+0714 U+200E   × 10,000
```

## Cause

The Unicode Bidirectional Algorithm splits text into *level runs* and reorders them. Cost scales with the number of **direction changes**, not characters.

This pattern flips direction at every character:

| Char | Codepoint | Direction |
|---|---|---|
| ʾĀlaph, Bēth, Gāmal, Dālath | `U+0710`, `U+0712`, `U+0713`, `U+0714` | RTL (Syriac, joining) |
| invisible mark | `U+200E` | LTR |

Each `POC.txt` is 195 KB, 80,000 code points, **one line** → **80,000 bidi runs** and ~40,000 shaping passes. The same 80,000 ASCII characters produce **1** run and **0** reorders.

One file causes noticeable lag. **Several in a row** (the previews all lay out in the same viewport) exhaust the renderer thread and the client freezes.

## Why it gets through

Every existing guard measures *size*; this attacks *complexity per byte*.

- 195 KB — under upload limits
- **1 line** — passes any line-count cap
- Valid Unicode — passes content validation
- Cost is in **layout/shaping**, not markdown parsing

## Reproduce

```bash
python generate.py   # writes poc/POC.txt
```

Send `POC.txt` several times into any channel. The client stalls as the messages render, and again on every scroll-back.

Verify with DevTools → Performance: the long frame is dominated by **Layout** and **Paint**.

## Fix

Cap previews by **complexity**, not just length:

```js
let runs = 1, prev = null;
for (const ch of text) {
  const rtl = isRtl(ch.codePointAt(0));
  if (prev !== null && rtl !== prev && ++runs > 256) return showDownloadOnly();
  prev = rtl;
}
```

Or strip bidi controls from previews entirely:

```js
text.replace(/[\u200E\u200F\u202A-\u202E\u2066-\u2069]/g, '')
```

## Impact

- Client freezes when enough previews are visible
- Affects **all** users in the channel
- Persists in scrollback — re-triggers on every scroll
- Any user who can send a message can do this
- Does not crash the process, execute code, or leak data

## Files

| Path | Description |
|---|---|
| `poc/POC.txt` | the payload (80,000 code points) |
| `generate.py` | regenerates it |

## Tested on

Discord Desktop `1.0.9270` (stable), Windows.

## License

Published for defensive research.
