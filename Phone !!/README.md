# Phone !!

**Author: Incendio**

---

## Challenge Description

> Since when they had phones in the wonderland !!!

Flag format: `securinets_fst{...}`.

---

## Solution

---

### 1. Listen before doing anything

The challenge provides an audio file containing what sounds like someone pressing keys on a telephone.

Instead of ordinary speech or music, the recording contains short bursts of keypad-like beeps. These are **DTMF (Dual-Tone Multi-Frequency)** signals, the same tones used by telephone keypads.

Recognizing this is the first clue: the audio is not random noise, but a message encoded using telephone tones.

There is no need to start with spectrogram analysis or other audio steganography techniques. A dedicated DTMF decoder is enough.

For this challenge, we use:

[DTMF Decoder](https://dtmf.netlify.app/)

---

### 2. Feed the audio to the decoder

Open the DTMF decoder and upload the provided audio file.

Leave the sensitivity threshold at its default value (`0.050`) and let the decoder process the recording.

The tool detects the individual DTMF tones and converts them into a sequence of keypad symbols.

The decoded output contains numbers separated by `#`.

---

### 3. Read the decoded sequence

The decoder gives us the following sequence:

```text
83#101#99#117#114#105#110#101#116#115#95#102#115#116#123#115#99#114#101#101#99#104#105#110#103#95#105#110#95#116#104#101#95#119#111#110#100#101#114#108#97#110#100#125
```

At first glance, these numbers might look meaningless. However, they are all within the range of printable ASCII values.

The repeated `#` separator suggests that each number represents an individual character.

This points us toward **ASCII decimal encoding**.

---

### 4. Convert the numbers using CyberChef

Open [CyberChef](https://gchq.github.io/CyberChef/).

Paste the decoded sequence into the input field and add the **From Decimal** operation.

Set the delimiter to **Auto**, allowing CyberChef to recognize the `#` separators automatically.

Click **Bake** to decode the sequence.

The resulting text is:

```text
Securinets_fst{screeching_in_the_wonderland}
```

---

### 5. Retrieve the flag

The decoded message reveals the flag:

```text
Securinets_fst{screeching_in_the_wonderland}
```

---

## Key Takeaway

This challenge demonstrates how information can be hidden in ordinary-looking audio recordings using DTMF signals.

The solution requires only two tools:

- **DTMF Decoder:** To identify and extract the telephone keypad tones.
- **CyberChef:** To convert the extracted decimal ASCII values into readable text.

The important lesson is to identify the signal before trying complicated audio analysis techniques. Sometimes, the simplest clue is the one that leads directly to the flag.