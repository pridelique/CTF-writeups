# Capture the Wrapped — TUCTF (Forensics)

## Challenge

A web page styled like "Spotify Wrapped" (`capture-the-wrapped.tuctf.com`). Each
panel shows a fake top song and plays a short audio clip. The goal is to find the
real flag.

## Approach

The page has an obvious **decoy** flag in an HTML comment
(`TUCTF{n1c3_try_but_th1s_1s_n0t_1t}`), and there are no hidden endpoints or
files. The only real content worth a second look is the audio: `audio/t1.mp3`
through `t5.mp3`.

The suspicious one is **`t3.mp3`** (song #1 "Concrete Sunrise", shown with
`1337` plays — a classic flag marker). Scanning the raw bytes showed no embedded
file or ASCII flag, which points at **spectrogram steganography**: the flag is
drawn as text in the frequency image of the sound, not in the bytes.

## Solution

The intended tool is a spectrogram viewer such as **Audacity** or **Sonic
Visualiser**:

1. Open `t3.mp3`.
2. Switch the track to **Spectrogram** view.
3. Zoom into the **high-frequency band (~20.5–21.5 kHz)**, around the 40–65 second
   mark.

The letters of the flag are painted there, above the normal range of the music
(and mostly above what the ear can hear). The text sits behind the hi-hat/cymbal
energy in that band, so raising contrast — or subtracting the drum "baseline"
from the rows just above the text — makes it readable.

(Because my shell could not download the files, I reproduced the same spectrogram
in the browser with the Web Audio API + a hand-written STFT, then rendered the
high band large and sharp to read each character.)

## Flag

`TUCTF{XJLAPTVNBKLEYLU}`

## What I learned

When a challenge gives you audio and the bytes look clean, check the
**spectrogram** — hidden text is often drawn in a frequency band above the music
(sometimes above 20 kHz, beyond hearing). A couple of characters can be ambiguous
(`J`/`I`, `U`/`V`), so it helps to re-render the band with higher contrast to
confirm each letter.
