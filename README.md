# Photo checker for Bulpix

`bulpix-1.onnx` in two parts: `cat bulpix-1.onnx.part1 bulpix-1.onnx.part2 > bulpix-1.onnx`
SHA-256: `e1db2cebe0a9c012568d440734a0fb1dce5cab7bc9e672d9484c3d8e8da1b963`

- Based on **YOLOX-tiny** by Megvii, Apache License 2.0 (`LICENSE`), https://github.com/Megvii-BaseDetection/YOLOX. The network is unchanged; a small add-on for 61 household objects was trained on top of it, and the output has extra columns for it.
- The add-on was trained on photos from **Open Images V7** (https://storage.googleapis.com/openimages/web/index.html). The photos are listed as CC BY 2.0, the annotations by Google LLC are CC BY 4.0. Authors and links: `photo-credits.csv.gz`. The photos themselves are not here.
- It makes mistakes. Don't use it for anything where a wrong answer matters.

`bulpix-2.onnx` in four parts: `cat bulpix-2.onnx.part0 bulpix-2.onnx.part1 bulpix-2.onnx.part2 bulpix-2.onnx.part3 > bulpix-2.onnx`
SHA-256: `42cb074c30b4a9dc66b438b974df7571de75880381c73f62d0ac9a382f8d029c`

- The picture half of **TinyCLIP ViT-40M/32** by Microsoft, MIT License (`LICENSE-TinyCLIP`), https://github.com/microsoft/Cream/tree/main/TinyCLIP, converted to ONNX and stored in 8 bits.
- The last part was trained for Bulpix on photos from **Open Images** (CC BY 2.0). `attributions-bulpix-2.csv` names the author of every photo used. Labels: Google LLC, CC BY 4.0.
