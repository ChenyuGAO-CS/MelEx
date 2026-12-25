# MelEx: A new dataset, algorithm, and comparative evaluation for melody extraction in symbolic music

This repository contains the source code for the melody extraction algorithm from the paper: Gao et al., MelEx: A new dataset, algorithm, and comparative evaluation for melody extraction in symbolic music, in _JNMR_.

## Demo page
https://anon-submission-paper.github.io/melex/

## Dependencies
```
npm install
```

## Melody extraction
Config path in `MelEx.js` on lines 17-27 with your own input and output path. Then run:
```
node MelEx.js -u [YourPath]
```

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
