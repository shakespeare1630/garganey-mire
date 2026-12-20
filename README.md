# Image-to-Three.js reconstruction

The miner writes a draft and its rewrites through the competition witness for every prompt image.
Renders are compared with the image round by round, and the closest module is returned.

## Origin

This code is based on [Olauge-Secret/gadwall-tarn-wick](https://github.com/Olauge-Secret/gadwall-tarn-wick) (commit 88d49dd), with one change: from round 8, a whole rewrite of a large module is sent as a single SEARCH/REPLACE edit.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
