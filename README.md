# 🎵 Sonic Signatures

Identify a song from a short audio clip using **audio fingerprinting**.
Sonic Signatures converts audio into a compact, noise-robust "signature" and matches a query clip against a database of known songs, in the spirit of Shazam.

> TODO: add a one-line result, e.g. "Correctly identifies X% of 5-second noisy clips across N songs."

---

## How it works

1. **Spectrogram** – each song is converted to a time–frequency representation using the Short-Time Fourier Transform (STFT).
2. **Peak extraction** – prominent local maxima (the "constellation map") are picked, since they survive noise and compression best.
3. **Fingerprint hashing** – pairs of nearby peaks are hashed into compact fingerprints (frequency 1, frequency 2, time delta).
4. **Database** – fingerprints for every song in `songs/` are stored with their song ID and time offset.
5. **Matching** – a query clip is fingerprinted the same way; the song with the most hash matches that line up at a consistent time offset wins.

> TODO: edit the steps above to match what your code actually does (e.g. MFCC / chroma features, window size, hop length, peak-picking method).

---

## Repository structure

```
SONIC_SIGNATURES/
├── songs/             # Reference library of songs used to build the fingerprint database
├── samples/           # Sample audio clips for testing
├── query/             # Query clips to be identified
├── song_identifier/   # Core code: fingerprinting + matching
└── requirements.txt   # Python dependencies
```

---

## Getting started

### Prerequisites
- Python 3.8+
- `pip`

### Installation

```bash
git clone https://github.com/harshitabharti011-ops/SONIC_SIGNATURES.git
cd SONIC_SIGNATURES
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Usage

```bash
# TODO: replace with your actual entry point and arguments
python song_identifier/main.py --query query/clip.wav
```

Example output:

```
Best match: <song name>
Confidence: <score>
```

---

## Adding your own songs

1. Drop audio files into `songs/`.
2. Rebuild the fingerprint database (TODO: command).
3. Put a clip in `query/` and run the identifier.

---

## Tech stack

- Python
- TODO: e.g. NumPy, SciPy, librosa, matplotlib (check `requirements.txt`)

---

## Results

| Condition                | Accuracy |
|--------------------------|----------|
| Clean clip               | TODO     |
| Noisy clip               | TODO     |
| Short clip (≤ 5 s)       | TODO     |

---

## Future work

- Scale to a larger song library with an indexed database
- Improve robustness to heavy noise and pitch/tempo changes
- Real-time microphone input

---

## Author

**Harshita Bharti**
IIT Kanpur · [GitHub](https://github.com/harshitabharti011-ops)

## License

TODO: add a license (MIT is a common choice for student projects).
