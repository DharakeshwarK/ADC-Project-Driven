# Simulation and Performance Evaluation of DSSS Communication System

## Overview
This project presents the simulation of a Direct Sequence Spread Spectrum (DSSS) communication system using Binary Phase Shift Keying (BPSK) modulation over an Additive White Gaussian Noise (AWGN) channel. The system is implemented in MATLAB to analyze the performance of spread spectrum techniques in noisy environments.

## Objectives
- Simulate DSSS communication using BPSK modulation  
- Evaluate system performance using Bit Error Rate (BER)  
- Analyze BER vs Signal-to-Noise Ratio (SNR)  
- Study the impact of different spreading factors  

## Methodology
1. Generate random binary data  
2. Apply BPSK modulation  
3. Spread signal using PN sequence (DSSS)  
4. Transmit through AWGN channel  
5. Despread received signal  
6. Detect bits using threshold decision  
7. Calculate BER  
8. Plot BER vs SNR  

## Results
- BER decreases as SNR increases  
- Higher spreading factor improves noise immunity  
- DSSS significantly enhances system reliability  

## Tools Used
- MATLAB  
- Basic Communication System Modeling  

## Key Features
- End-to-end DSSS simulation  
- Manual AWGN noise implementation (no toolbox dependency)  
- BER vs SNR analysis  
- Multiple spreading factor comparison  

## Future Scope
- Extend to fading channels (Rayleigh, Rician)  
- Implement QPSK / OFDM  
- Hardware implementation using SDR  
- Multi-user DSSS (CDMA) simulation  

## Files
- adcprojectdrivencourse.m → Main MATLAB simulation code  
- README.md → Project documentation  

## How to Run
1. Open MATLAB  
2. Run the script:
   adcprojectdrivencourse
3. View BER vs SNR graph  

## References
- Proakis – Digital Communications  
- Haykin – Communication Systems  
- IEEE Papers on DSSS  

## Author
- Your Name(s)
