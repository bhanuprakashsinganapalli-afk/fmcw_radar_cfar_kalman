# FMCW Radar Target Detection and Tracking (MATLAB)
 
A MATLAB simulation of a 77 GHz automotive-style FMCW radar. It generates the
transmitted and received chirps for multiple moving targets, adds noise,
builds a Range-Doppler Map, detects targets with a 2D CA-CFAR, and runs a
Kalman filter tracking demo.
 
## Pipeline
 
1. **FMCW signal generation**: 77 GHz carrier, 1 m range resolution, 200 m max range
2. **Mixing**: Tx x Rx gives the beat signal (frequency encodes range and velocity)
3. **Noise**: additive Gaussian noise at 12 dB SNR
4. **Range FFT**: 1D FFT over fast time
5. **Range-Doppler Map**: 2D FFT over fast time and chirps
6. **Clutter suppression**: mean removal across Doppler per range bin
7. **2D CA-CFAR**: adaptive threshold from training cells around each cell under test
8. **Peak picking**: local maxima of CFAR detections, strongest 3 kept
9. **Classification**: simple speed thresholds (illustrative labels only)
10. **Tracking**: simulated multi-frame measurements + constant-velocity Kalman filter
 
## Parameters
 
| Parameter | Value |
|---|---|
| Carrier frequency | 77 GHz |
| Range resolution | 1 m |
| Max range | 200 m |
| Bandwidth | 150 MHz |
| Chirps (Doppler cells) | 64 |
| Samples per chirp | 512 |
| SNR | 12 dB |
| CFAR training / guard | 8x4 / 4x2 cells |
 
Simulated targets: ranges `[110 70 150]` m, velocities `[-30 20 -15]` m/s.
 
## Run
 
Requires MATLAB R2020a or newer (`exportgraphics`). No toolboxes needed.
 
```matlab
fmcw_radar_cfar_kalman
```
 
Figures are saved to `images/`.
 
## Results
 
| Range FFT | Range-Doppler Map |
|---|---|
| ![](images/range_fft.png) | ![](images/range_doppler_map.png) |
 
| CFAR Detection | Kalman Tracking |
|---|---|
| ![](images/cfar_detection.png) | ![](images/kalman_tracking.png) |
 
## Limitations
 
- The tracking stage uses simulated measurements (ground truth plus noise), not detections from successive radar frames.
- The Missile / Fast Drone / Slow Drone labels are simple speed thresholds, not a trained classifier.
- Mixing is done at the full carrier representation for simplicity; no low-pass filter or hardware model is included.
 
## Future work
 
- Detect targets in every frame and associate them (e.g. nearest-neighbour or Hungarian)
- OS-CFAR for denser scenes
- Angle estimation with multiple RX antennas
 
## Author
 
Bhanu Prakash Singanapalli
ECE, GITAM University | [LinkedIn](https://linkedin.com/in/bhanu-prakash-singanapalli)
 
## License
 
MIT
 
