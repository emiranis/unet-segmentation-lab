# U-Net segmentation lab

Binary semantic segmentation with a Keras U-Net, on two datasets. By Emir Anis.

**Live app:** https://emiranis.github.io/unet-segmentation-lab/

Pick a sample test image or upload your own. The trained network runs in the browser with TensorFlow.js.

| Test set | Images | Dice | IoU | Pixel accuracy |
|---|---|---|---|---|
| Pedestrians (Penn-Fudan) | 26 | 0.748 | 0.621 | 0.912 |
| Liver ultrasound | 110 | 0.882 | 0.800 | 0.960 |

Dice and IoU are averages over the test images at threshold 0.5.

- `Lab4_UNet.ipynb`: data preparation, training, evaluation and discussion, with outputs
- `index.html`, `lib`, `models`, `samples`, `results`: the app

## Data
- [Penn-Fudan Pedestrian dataset](https://www.cis.upenn.edu/~jshi/ped_html/), downloaded from a [GitHub copy](https://github.com/swallan/PennFudanPed)
- [Annotated Ultrasound Liver images](https://doi.org/10.5281/zenodo.7272660), Xu et al. 2022, CC BY 4.0, downloaded from [Kaggle](https://www.kaggle.com/datasets/orvile/annotated-ultrasound-liver-images-dataset)

Model: Ronneberger, Fischer and Brox, [U-Net](https://doi.org/10.1007/978-3-319-24574-4_28), 2015. Not a medical device.
