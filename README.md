# MelEx: A new dataset, algorithm, and comparative evaluation for melody extraction in symbolic music

This repository contains the source code for the melody extraction algorithm from the paper: Gao et al., MelEx: A new dataset, algorithm, and comparative evaluation for melody extraction in symbolic music, in _JNMR_.

## Demo page
https://chenyugao-cs.github.io/melex-demo/

## Dependencies
```
npm install
```

## Melody extraction
To use MelEx to extract melody in MIDI files, please configure the path in `MelEx.js` on lines 17-27 with your own input and output paths. Then run:
```
node MelEx.js -u [YourPath]
```

## Melody annotations

The folder `melody_annotation` contains 40 MIDI files (`01.mid`–`40.mid`). Each file places two human melody annotations alongside the melodies extracted by four algorithms, as separate tracks on a shared timeline.

## Track structure

`NN` is the two-digit file number, e.g. `02_melex` in `02.mid`. Tracks appear in the order below.

| Track name | Files | Type | Content |
|---|---|---|---|
| `source` | **31–40 only** | Source material | The music from which the melody was extracted |
| `NN_annotation_1` | 01–40 | Human annotation | Main melody labelled by one annotator |
| `NN_annotation_2` | 01–40 | Human annotation | Main melody labelled by a different annotator |
| `NN_melex` | 01–40 | Algorithm output | Melody extracted by **MelEX**, our algorithm |
| `NN_midibert` | 01–40 | Algorithm output | Melody extracted by MIDI-BERT |
| `NN_lstom` | 01–40 | Algorithm output | Melody extracted by LSToM |
| `NN_skyline` | 01–40 | Algorithm output | Melody extracted by Skyline |


## Source material

- **Files 31–40** are derived from the publicly available [POP909 dataset](https://github.com/music-x-lab/POP909-Dataset), so the source material is included as the `source` track.
- **Files 01–30** do not include the source material because of copyright restrictions. Please refer to the *Data availability statement* section of our paper for details.


## Citing this Work
If you use our method or datasets in your research, please cite:
```
@article{gao2026melex,
  title={{MelEx}: A new dataset, algorithm, and comparative evaluation for melody extraction in symbolic music},
  author={Chenyu Gao, Federico Reuben, and Tom Collins},
  journal={Journal of New Music Research},
  year={2026}
}
```
