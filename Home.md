Welcome to the isethdrsensor wiki!

# Figures

![image](https://github.com/user-attachments/assets/bb60a6d4-834c-4a75-9229-e0536a66ca4e)

[Figure 3 source code](https://htmlpreview.github.io/?https://github.com/ISET/isethdrsensor/blob/master/figures/fig03/hsFig_LightGroups.html)

**Scene light groups**. The dataset consists of 2000 scenes, each defined by four spectral radiance maps representing illumination by the sky, headlights, streetlights, and other light sources (e.g., tail lights, bicycle lights). To simulate various lighting conditions, the four maps are combined with different weights. For example, a daytime scene (left) has a bright sky and headlights, while a nighttime scene (right) has a darker sky with prominent headlights and streetlights. Using a lens model incorporating aperture and scratch effects (but excluding inter-reflections), scene radiance is converted to sensor irradiance. The graph on the right illustrates the illumination profile across a horizontal line. Note that headlight intensity remains constant between day and night, while reduced skylight lowers image contrast in darker areas. The software includes tools to select the weights to achieve desired dynamic range and low-light conditions.(lightGroupDynamicRangeSet.m).

