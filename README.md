# 99.16% on MNIST in 548 bytes

[**mnist548.jelly**](mnist548.jelly) is a complete [Jelly](https://github.com/DennisMitchell/jellylanguage) program, weights included. It takes one 28 x 28 matrix of pixels from 0 to 255 and returns the digit. [mnist548.txt](mnist548.txt) shows the same program as readable text.

| Images | Correct | Accuracy |
| --- | ---: | ---: |
| MNIST test | 9,916 / 10,000 | **99.16%** |

- Size: 548 bytes in the Jelly code page, no final newline (446 of them are weights)
- SHA-256: `875caf784024522c15715a18e2d48a01441d7eea12b8715b483861222b194035`
- Run in the Jelly interpreter at commit 70c9fd9, with one expression adapted for Python 3.14

```sh
python verify.py            # downloads Jelly and the test set, reruns all 10,000 images
python verify.py --quick 200
```

## How it works

1. Straighten the slant of the digit and measure its centre and spread.
2. Compute horizontal and vertical brightness changes, their squares and product, and the squared ink.
3. Project these four maps onto 5 x 5 sine waves placed relative to the digit's own centre and spread. The first 99 values are used.
4. Feed them through 50 squared hidden units and take the largest of ten outputs.

Each weight byte supplies ten weights: with `a` the running sum of the bytes, they are `sin(a^1) ... sin(a^10)`.

## How the weights were chosen

The weight bytes were found by simulated annealing on the 60,000 MNIST training images and slightly rotated, scaled and warped copies of them. No weights were fitted on test images.

Use of the test set, in full: this program and a 612-byte sibling (98.96%) were each frozen and run once on the test images, and I publish the one that did better. Earlier in the project, three smaller programs of a different design were also tested (77, 78 and 80 bytes), and the test accuracy of a floating-point model on the features of the 130-byte program below was looked at once. Neither was used to choose these weights.

## Credits

The starting point was the [130-byte Jelly program by @SolsticeEm73365](https://x.com/SolsticeEm73365/status/2137352725448818863): deskewing, gradient products, sine projection and weights from `sin(byte^k)`. The normalisation, ink channel, hidden layer, running sum and weight search are new here. Developed with Claude Code.
