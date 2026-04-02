# pnp-video

Code associated to article "[Video Restoration with a Deep Plug-and-Play Prior](https://doi.org/10.1186/s13640-025-00669-0)"

## Requirements
  - conda
  - linux
  - NVIDIA GPU with CUDA

## Installation

```conda env create -f pnp_video_conda_env.yml```

Download DRUNet pretrained weights (too large to be stored in this repo) at [https://drive.google.com/drive/folders/13kfr3qny7S2xwG9h7v95F5mkWs0OmU0D?usp=sharing](https://drive.google.com/drive/folders/13kfr3qny7S2xwG9h7v95F5mkWs0OmU0D?usp=sharing) and store `drunet_color.pth` file in `pretrained_models/` folder

## Additional data

Full DAVIS 2017 test set downloadable at [https://data.vision.ee.ethz.ch/csergi/share/davis/DAVIS-2017-test-challenge-480p.zip](https://data.vision.ee.ethz.ch/csergi/share/davis/DAVIS-2017-test-challenge-480p.zip)

## Video Results

**Comparison videos** of the experiments described in the article are downloadable at [https://drive.google.com/drive/folders/18XjdxNRGiBsM3DyvF-m82fgKEY3DkBFY?usp=sharing](https://drive.google.com/drive/folders/18XjdxNRGiBsM3DyvF-m82fgKEY3DkBFY?usp=sharing)
  - deblurring
  - super-resolution (+ against learning-based methods)
  - interpolation of random missing pixels
  - demosaicking
 
 Download the .mp4 files and look at the videos locally for minimal compression. Feel free to view the sequences at a lower framerate if needed.

### License

This work is licensed under a Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License, which permits any non-commercial use, sharing, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons licence, and indicate if you modified the licensed material. You do not have permission under this licence to share adapted material derived from this article or parts of it. The images or other third party material in this article are included in the article’s Creative Commons licence, unless indicated otherwise in a credit line to the material. If material is not included in the article’s Creative Commons licence and your intended use is not permitted by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this licence, visit http://creativecommons.org/licenses/by-nc-nd/4.0/.
