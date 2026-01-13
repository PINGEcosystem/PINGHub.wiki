# Introduction
Below is a curated list of software that we use with fishfinder sonar recordings including post-processing, mapping, modeling, etc.

# Sonar Log Processing

## Free

### PINGMapper

Open-source interface for processing recreation-grade side scan sonar datasets and reproducibly mapping benthic habitat.

- [![PyPI - Version](https://img.shields.io/pypi/v/pingmapper?style=flat-square&label=Latest%20Version%20(PyPi))](https://pypi.org/project/pingmapper/)
- [GitHub](https://github.com/CameronBodine/PINGMapper)
- [Webpage](https://cameronbodine.github.io/PINGMapper/)


### SL3Mapper

It is a tiny C# app, which is able to read SL3 sonar log files made by Lowrance & Simard devices and export the frame headers into a CSV text file. 

- [GitHub](https://github.com/halmaia/SL3Reader)


### SidescanTools

Welcome to SidescanTools, an open-source software to read andprocess data from side-scan sonar instruments. This tool can be used to create high-resolution 2D images of the sea floor. The data can be processed to reduce noise, apply slant-range correction and gain normalisation on a set of side-scan files. They can then be exported as .geotiff or simple .png files. As of now, SidescanTools can process and read data from two formats:

.jsf: open file format by EdgeTech
.xtf: cross-platform readable file format

- [GitHub](https://github.com/sonoware/sidescantools)


## Paid

### BioBase

BioBase is the premier cloud solution for the automated processing, mapping and storing of spatial aquatic data.

- [Website](https://www.biobasemaps.com/)
- [Tutorials](https://www.biobasemaps.com/SupportResources)

### SonarTRX

The main focus of SonarTRX software is the generation of geo-referenced raster images from sidescan sonar recordings. SonarTRX can also be used to extract depth (echo soundings) from these recordings, for bathymetric processing with GIS or 3'rd party terrain processing utilities. SonarTRX can be part of a very affordable tool-kit for exploring & mapping the seabed from your kayak, jet ski or small boat.

- [Website](https://www.sonartrx.com/)
- [Tutorial](https://github.com/user-attachments/files/21476539/Bodine_SonarTRX_SideScanSonarProcessingANDInterpretation.pdf) by Bodine, C.


### Reefmaster

ReefMaster Software offers a suite of affordable, consumer-friendly Windows PC applications to help you get the most out of your sonar. Manage waypoints, trails and routes and view sonar logs from your Lowrance device with our new [Waypoint Manager/Sonar Viewer for Lowrance](https://reefmaster.com.au/index.php/products/waypoint-manager), view sonar logs with our standalone [Sonar Viewer](https://reefmaster.com.au/index.php/products/sonar-viewer), or create 3D bathymetric maps and sidescan mosaics using [ReefMaster](https://reefmaster.com.au/index.php/products/reefmaster). ReefMaster is your complete sonar solution - ideal for marine professionals, academics and fishing enthusiasts. Get started with a free trial and experience it for yourself.

- [Website](https://reefmaster.com.au/)



# Substrate Mapping

### PINGMapper

Open-source interface for processing recreation-grade side scan sonar datasets and reproducibly mapping benthic habitat.

- [![PyPI - Version](https://img.shields.io/pypi/v/pingmapper?style=flat-square&label=Latest%20Version%20(PyPi))](https://pypi.org/project/pingmapper/)
- [GitHub](https://github.com/CameronBodine/PINGMapper)
- [Webpage](https://cameronbodine.github.io/PINGMapper/)


### RockMapper [Coming Soon]

Interface for predicting and mapping benthic habitat (substrates) from any side-scan sonar mosaic.

- [GitHub](https://github.com/PINGEcosystem/RockMapper)


# Target Detection

### GhostVision [Coming Soon]

Detect & locate crab pots from Humminbird sonar recordings with ML.

- [GitHub](https://github.com/PINGEcosystem/GhostVision)



# Modeling

## Free

### Segmentation Gym

A neural gym for training deep learning models to carry out geoscientific image segmentation. Works best with labels generated using [Doodler](https://github.com/Doodleverse/dash_doodler).

- [GitHub](https://github.com/Doodleverse/segmentation_gym)

### Roboflow

Collection of python repositories for working with Roboflow.

- [GitHub](https://github.com/roboflow)

#### Roboflow Notebooks

Roboflow makes notebooks to train models locally, on Google Colab, or with their API.

- [GitHub](https://github.com/roboflow/notebooks)
- [PING Ecosystem Fork](https://github.com/PINGEcosystem/rf-notebooks)


## Paid

### Roboflow

Everything you need to build and deploy computer vision applications.

- [Website](https://roboflow.com/)

# Model Dataset Labeling

## Free

### Doodler

Doodler. A web application built with plotly/dash for image segmentation with minimal supervision. Plays nicely with [segmentation gym](https://github.com/Doodleverse/segmentation_gym)

- [GitHub](https://github.com/Doodleverse/dash_doodler)

## Paid

### Roboflow

Everything you need to build and deploy computer vision applications.

- [Website](https://roboflow.com/)





