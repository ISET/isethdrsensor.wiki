Welcome to the isethdrsensor wiki!

# Paper Figures

## Figure 3

![image](https://github.com/user-attachments/assets/bb60a6d4-834c-4a75-9229-e0536a66ca4e)

[Figure 3 source code](https://htmlpreview.github.io/?https://github.com/ISET/isethdrsensor/blob/master/figures/fig03/hsFig_LightGroups.html)

**Scene light groups**. The dataset consists of 2000 scenes, each defined by four spectral radiance maps representing illumination by the sky, headlights, streetlights, and other light sources (e.g., tail lights, bicycle lights). To simulate various lighting conditions, the four maps are combined with different weights. For example, a daytime scene (left) has a bright sky and headlights, while a nighttime scene (right) has a darker sky with prominent headlights and streetlights. Using a lens model incorporating aperture and scratch effects (but excluding inter-reflections), scene radiance is converted to sensor irradiance. The graph on the right illustrates the illumination profile across a horizontal line. Note that headlight intensity remains constant between day and night, while reduced skylight lowers image contrast in darker areas. The software includes tools to select the weights to achieve desired dynamic range and low-light conditions.(lightGroupDynamicRangeSet.m).

## Figure 4

![image](https://github.com/user-attachments/assets/ab8d80e9-a54f-4cd6-9346-37e94de950fe)

[Figure 4 source code](https://htmlpreview.github.io/?https://github.com/ISET/isethdrsensor/blob/master/figures/fig04/s_hsFigSensorFlare.html)


## Figures 5 and 7
[Figure 5/7 source code](https://htmlpreview.github.io/?https://github.com/ISET/isethdrsensor/blob/master/figures/fig04/s_hsFigExposure.html)

## Figure 6

![image](https://github.com/user-attachments/assets/dcab25d8-b7c2-44b2-98b1-57a11a83b84a)

Figure 6 source

## Figure 8

![image](https://github.com/user-attachments/assets/12e86577-8516-4f47-aa56-d7391fbf5455)

Figure 8 source code

**Comparing sensors with RGB and RGBW color filter arrays**. Left: The two rows simulate images illuminated
at different mean levels (0.1 lux, 0.25 lux). The two columns show simulations of RGB (left) and RGBW (right) sensor
images reconstructed using trained restormer networks for demosaicing and denoising. The image quality of the RGBW
reconstructions, particularly at darker illuminance levels, are better compared to RGB reconstructions. Right: The graphs
compare the reconstructed log luminance of the RGB, RGBW, and the ground truth (Ideal) measured along the dashed, white
line. The RGBW reconstructions are superior in darker image regions.
