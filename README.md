# SMAT-GAN

Dataset for the paper "SMAT-GAN: Sensor-Based Mixed-Attribute Tabular GAN Model for Real-World Acoustic Eye-Blink Sensing Data Synthesis", IEEE Sensors Journal.

## 1. Real Dataset (`real data.csv`)

The real dataset comprises 676 labeled real samples collected using an HP ProBook 440 G5 laptop with the AdapBlinker system. The system emits inaudible continuous acoustic waves (18 to 22 kHz) through the built-in speaker, and the reflected signals captured by the laptop microphone are used to identify eye blinks. Data collection involved 34 participants aged 18 to 50 years from South Asia, East Asia, Eastern Europe, and Africa.

Data was collected over five months across three environments (TV lounge, laboratory, and bedroom), at distances of 50 to 75 cm, with face orientations ranging from 0° to 60°, and under different lighting conditions. Blink speeds were categorized into slow (<10 blinks/min), normal (15 to 20 blinks/min), and fast (25 to 30 blinks/min). Participants wore no glasses, eyesight glasses, polarized glasses, tinted glasses, or metal-frame glasses.

For every recorded sample, the Fast Fourier Transform (FFT) value was extracted to distinguish between blink and non-blink events. The real dataset contains 338 blink and 338 non-blink samples.

## 2. Synthetic Dataset (`synthetic data.csv`)

To address the limited size of real data, a synthetic dataset was produced using SMAT-GAN, a Sensor-Based Mixed-Attribute Tabular Generative Adversarial Network. SMAT-GAN was trained on the training subset of the real dataset. The resulting synthetic dataset includes 2028 synthetic samples (1014 blink and 1014 non-blink), which is three times the size of the real dataset.

## 3. Fused Dataset (`fused data.csv`)

The real dataset E and synthetic dataset Es were combined. The union E ∪ Es consists of 1352 blink samples and 1352 non-blink samples, resulting in a total of 2704 fused samples.
