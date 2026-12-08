# AMSATS (branch Andreu)

AMSAT CubeSatSim measurements and analysis for the PHYC40870 Space Detector Lab (UCD), 17–24 November 2026.

## Contents

- `AMSAT-Analysis-Andreu.ipynb`: the analysis notebook. It covers the rotation rate, the angular acceleration and turntable tolerance, solar panel degradation and ground station delay, plus tumbling, the altimeter and the weather.
- `figures/`: figures saved by the analysis notebook, one folder per exercise.
- `Workshop Amsats/Amsats/lab_final-amsat-introduction.ipynb`: the lab notebook used to control the AMSAT over ssh and record the measurements. `event_logger.py` is its logging helper.
- `Workshop Amsats/Amsats/Measurements/`: the data, as CSV files from `telem` (`telem_*`), the MPU6050 (`mpu_*`) and the BME280 (`bme_*`), plus the delay tests (`*_delay.csv`).
- `Workshop Amsats/Amsats/logfile.log`: log of the lab sessions.
- `Fourier_Analysis.ipynb`, `exercise-2-accelerometer.ipynb`: earlier team notebooks for exercises 1 and 2.
- `AMSAT-Analysis-Andreu (before 24 Nov sweeps).ipynb`: an earlier version of the analysis notebook.

## Running

Open `AMSAT-Analysis-Andreu.ipynb` from the repository root, because it reads the data from `Workshop Amsats/Amsats/`. It needs `numpy`, `pandas`, `scipy`, `matplotlib` and `astropy`.
