---
layout: page
title: "U-Net for Biomedical Image Segmentation"
header:
  image_fullwidth: main_masthead.png
permalink: /quantitative-imaging-tutorials/unet/
---

[← Quantitative Imaging Tutorials](/quantitative-imaging-tutorials/)

**Under development.** This preview covers one example from the tutorial. The full lessons and Colab exercise are still in preparation. Check predictions against your own annotations before using them for research.

## Can a nearly perfect mask give the wrong count?

Suppose two nuclei each cover 100 pixels. A U-Net labels all 200 pixels correctly, plus one extra pixel that joins the nuclei. How would that affect the measured area and the number of nuclei?

![Two separate regions on the left and the same regions connected by a single highlighted pixel on the right.](/images/imaging-tutorials.svg)

## From image to mask

During training, the U-Net learns from microscopy images paired with labeled masks. Its encoder uses the surrounding image to help identify a nucleus. The decoder combines that context with finer details carried by skip connections to locate its edges.

In a binary segmentation model, thresholding a foreground probability map produces a mask. Counting connected regions in that mask assumes that each nucleus is separated from its neighbors.

## Check your answer

The reference and prediction share 200 foreground pixels. Their union contains 201 pixels, so the intersection over union is **200/201, or 99.5%**. The area estimate is only 0.5% too high, yet the predicted count drops from two nuclei to one.

When you evaluate a model for counting, zoom in on touching pairs and check for mergers. Try changing the threshold on a validation image. Can you separate the pair without losing a dim nucleus elsewhere?
