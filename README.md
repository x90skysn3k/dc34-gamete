# DC34 gamete workbench

A browser tool for the DEF CON 34 badge's light gene exchange. Scan a badge's key QR with a webcam
or use a photo, choose traits, then get a sealed gamete QR to show to its camera.

Published with bunnie's permission.

Open `gamete-workbench.html` in a browser. That is the whole thing. No install, no build step, no
network use. It works opened straight off disk.

## What the badge is doing

The badge's LEDs are not an animation, they are a genetics simulation. Each badge carries a diploid
genome of nine genes with two copies of each. When two badges meet they perform meiosis, exchange
one haploid gamete, and run syngamy. The ring shows the expressed phenotype of the resulting pair.

The exchange is two phases, over the screen and camera:

```
phase 1   base45( DC34_HEADER[16] || nonce[12] )
phase 2   base45( AES-256-GCM-SIV(k0, their_nonce, plaintext[16]) )

plaintext[16] = Haploid[9] || zeros[6] || badge_type[1]
```

The scanner tells the phases apart only by testing whether the first 16 bytes equal the header.
The responder encrypts under the *scanner's* nonce, which makes the nonce a freshness challenge.

## The genes

| Gene | Effect |
|---|---|
| `cd_period` | brightness waves around the ring |
| `cd_rate` | animation speed, lower is faster |
| `cd_dir` | rotation direction, threshold at 128 |
| `sat` | saturation |
| `hue_ratedir` | hue travel rate and direction |
| `hue_base` | low end of the hue band |
| `hue_bound` | high end of the hue band |
| `chaser` | under 88 enables the white chasing pixel and the alternating eyes |
| `nonlin` | over 127 squares the brightness curve, dimming the ring |

Expression combines the two haplotypes per gene, and the rules differ. `hue_base` takes the minimum
and `hue_bound` the maximum, so a wide colour range dominates a narrow one. `sat` and `chaser` are
saturating adds. `cd_period` and `cd_rate` average.

Two consequences worth knowing before you use this:

* **You contribute one haplotype, not a genome.** The receiver runs syngamy against its own egg, so
  a wide hue span lands in a single exchange but the chaser usually does not. Every badge type
  except Uber and Other is born with `chaser` in 90 to 255 against a threshold of 88, so their egg
  alone exceeds it. Expect several exchanges before the chaser shows.
* **Byte 15 is the incoming badge type, and it is load bearing.** If it matches the receiver's own
  type the firmware flags inbreeding and raises the mutation rate, which scrambles whatever you
  chose. The tool defaults it to `none`, which no badge capable of breeding can match.

## k0

```
7ad84ed0e00aec0499ede65615e1da517c0150230d2abc6ec7b566e621e740b3
```

Also in [k0.txt](k0.txt). Paste it into the tool on first use; it is kept in your browser's
localStorage and is never written into the HTML file.

**Published with bunnie's express permission, August 2026.** It was held privately until he
cleared it.

### What it is

k0 is the AES-256-GCM-SIV key protecting the light gene exchange. It is a **single global secret
shared by every badge**, not a per-device key. That is why one badge's copy unlocks the protocol
for all of them, and why there is no rotation story: authenticity in this scheme proves only "some
badge, somewhere", never *which* badge.

You do not have to trust the value above. The badge firmware carries its own check, a hardcoded
`sha256(k0)` beginning `dca9ea49` at `dc34-vault/src/main.rs:42`, used by each badge to validate
its own key. The tool applies that same test and refuses anything failing it. The oracle is
bunnie's, not ours.

### What it does and does not reach

The light gene exchange, and nothing else. The vault's stored credentials are protected by a
different, per-device key, and none of that is affected by this.

## Implementation notes

WebCrypto does not implement AES-GCM-SIV, only plain GCM, so AES-256 and POLYVAL are implemented
here in plain JavaScript. SHA-256 is too, so the k0 check does not depend on `crypto.subtle` being
available in a `file://` context.

The QR decoder crops to the lit panel and adds a synthetic quiet zone before decoding. The badge
draws its code flush to the edge of the OLED with no margin, which the QR specification requires,
and the panel's pixel grid otherwise reads as noise.

Verified against outside references rather than only against itself: RFC 9285 base45 test vectors,
the RFC 8452 POLYVAL vector, AES-256 against a known good implementation over random inputs, and
SHA-256 across every input length from 0 to 200.

## Credit

Badge and silicon by Andrew "bunnie" Huang. The firmware is open source, which is the only reason
any of this was possible to work out.
