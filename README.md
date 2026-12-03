# Adalm-Pluto-FMCW-Radar
Project for my Software Defined Radio Practicum (1-credit course) at the University of Pittsburgh Electrical & Computer Engineering Department, under Dr. Juan Manifredi

This project was initially intended to be a short-range distance-sensing SDR radar based on the Adalm Pluto learning platform and GNU Radio software. However, due to hardware sampling rate ceilings introduced by the Adalm Pluto device, the resolution of my proposed radar would have been limited to 50m minimum. Therefore, the project pivoted to an FMCW radar simulation in GNU Radio, to demonstrate the core concepts of continuous-wave radar.

The GNU Radio flowgraph is provided, and the pipeline explained in detail in the provided PDF, but the general pipeline is as follows:
1. A frequency-swept chirp signal is generated from a sawtooth wave fed through a voltage-controlled oscillator
2. That signal is delayed by a set number of samples; the delay is determined by the theoretical round-trip time the signal would take from the source to the sliding _range_ variable
3. The original sample and delayed sample are then multiplied, and produces two overlaid cosine signals, one of high frequency and one of low frequency, following the _product-to-sum_ trig identity
4. The high-frequency signal is filtered out with a FFT low-pass filter, producing the Beat Frequency
5. Going to class now... will continue
