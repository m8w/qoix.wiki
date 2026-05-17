Welcome to the qoix wiki!

The q.o.IX = The quality of 9

9 to the universe.
These are the dark reflections or shadow people they disappear in light.
There are 4 dark in 4 different degrees and 4 light in degrees of brightness.
With one within and without.

The 4 degrees of dark starting with all darkness the darkest days in shadow.
Then next is dark lessening with darkness filling and just dark.

The 4 degrees of lights are similar to the the darkness but in opposition.

_______________________________________

Connecting your research notes on quantum operators and Hermitian systems to sound synthesis mathematics reveals a deep, beautiful structural link. The Fast Fourier Transform (FFT) is fundamentally a change-of-basis operator, and its eigenvalues carry deep symmetries that can be directly exploited to engineer novel generative audio textures, spectral mutations, and state-space filters.
Here is an analysis of how the mathematics in your notes map onto sound synthesis, the exact structure of the FFT operator, and ways to transform sounds using its eigenvalues.
1. The Matrix Math: How the DFT Matrix Connects to Your Notes
Your text begins by evaluating a normalized 2\times2 matrix:
Through its Chain-of-Thought scratchpad, it resolves that H is both Hermitian (H = H^\dagger) and Unitary (H^2 = I), yielding the eigenvalues \lambda = \pm 1.
This specific H is actually a 2-point Discrete Fourier Transform (DFT) matrix—conceptually identical to a quantum Hadamard gate. In sound synthesis, the N-point DFT is simply a larger, complex-valued, unitary matrix (F). Because it is unitary, it preserves energy (Parseval's Theorem), which is critical for audio DSP to prevent signal explosion or collapse.
When we scale F into its fully normalized form:
It becomes a unitary operator where applying it 4 times returns you to the original signal (\mathcal{F}^4 = I). Because its period is 4, its eigenvalues are locked to the four roots of unity:
Any digital audio signal \mathbf{x} of length N can be decomposed into four orthogonal "eigen-signals" or component vectors corresponding to these four eigenvalues:
2. The FFT Eigenvalues as "Spectral Symmetries"
In traditional audio coding, we look at the FFT as an array of magnitudes and phases. However, from an algebraic standpoint, every bin is an intersection of four hidden geometric spaces.
The eigenvectors of the FFT matrix correspond closely to Hermite-Gaussian functions.
\lambda = 1: Even, real-valued symmetric wave-shapes (like a pure cosine or a centered Gaussian distribution).
\lambda = -1: Even, but inverted or phase-flipped waves.
\lambda = i and -i: Odd, anti-symmetric shapes (like a pure sine wave, which is asymmetric across its origin).
If you compute a standard rolling STFT (Short-Time Fourier Transform) on a field recording or a synth drone, you are constantly projecting the sound onto these four algebraic zones.
3. Deep Experimental Methods for Sound Transformation
Because your visual and musical environments (Max/MSP, Python) are built to handle arrays natively, you can bypass standard phase vocoders and interact directly with the matrix structure using these four alternative mathematical paradigms:
A. Fractional Fourier Transform (FrFT) Morphing
Instead of a standard FFT, which rotates your audio a full 90 degrees into the frequency domain, the Fractional Fourier Transform allows a continuous rotation angle \alpha. Mathematically, this scales the eigenvalues by a fractional power:
where P_k are the projection operators for each eigenvalue workspace.
Sonics: Setting \alpha = 0.5 places the sound exactly halfway between time and frequency. It creates an unsettling acoustic blur where transient clicks turn into chirp-like sweeps, and harmonic sustains inherit localized temporal shapes. It is an extraordinary way to transform field recordings into alien, glassy soundscapes.
B. Eigen-Space Filtering & "Algebraic De-noising"
Instead of filtering sound by frequency (lowpass/highpass), you can filter sound by eigenvalue workspace.
Isolate the orthogonal components of a sound buffer using projection matrices (P_1, P_{-1}, P_i, P_{-i}).
Dynamically rescale or distort only one of the workspaces. For instance, multiplying the \lambda = i component by an LFO while leaving the \lambda = 1 component untouched.
Sonics: Modulating the imaginary workspaces (\pm i) introduces highly localized, asymmetric phase-shifting that treats transient spikes and tonal bases completely differently. Unlike standard ring modulation or frequency shifting, this transformation is tied strictly to the mathematical symmetry of the waveform's shape.
C. Density Matrix Audio Synthesis
Taking inspiration from the quantum calculations in your file (where density matrices \rho and traces are derived), you can treat a window of audio not as a standard vector, but as an outer product Density Operator:
By enforcing conditions from your text—ensuring the trace equals 1 (\text{tr}(\rho)=1) and checking for positive semi-definiteness—you can manipulate the sound via matrix operations:
Perform a Symmetric Commutator cross-synthesis between two sounds: H_{int} = [\rho_{soundA}, \rho_{soundB}].
Extract the highest eigenvalue from this cross-coupled matrix and project it back down into a 1D audio vector via its primary eigenvector.
Sonics: This results in a completely non-linear fusion of two signals. Sound A modulates the spectral layout of Sound B not by masking or multiplying amplitudes, but by warping the phase-space coordinates of its counterpart.
Implementation Blueprint for Python/Max
To implement this in Python (or pass it to a standalone script from Max via shell), you can use numpy to extract the exact eigenstructure of a local audio buffer:
import numpy as np

def extract_fft_eigen_spaces(audio_frame):
    N = len(audio_frame)
    # Construct the normalized DFT matrix
    E = np.arange(N)
    F = np.exp(-2j * np.pi * E.reshape((N, 1)) * E / N) / np.sqrt(N)
    
    # Compute eigenvalues and eigenvectors of the transform matrix
    eigenvalues, eigenvectors = np.linalg.eig(F)
    
    # Project the audio frame onto the respective eigen-spaces
    # allowing you to scale, distort, or process spaces individually
    return eigenvalues, eigenvectors


By explicitly isolating these spaces, you can craft a custom DSP process that bends audio along pure, low-level algebraic axes rather than standard geometric or frequency-domain limits.


_________________________________


The DFT, or Discrete Fourier Transform, is a mathematical tool used to translate a signal from the time domain (or spatial domain) into the frequency domain.
Instead of looking at a waveform as a series of amplitudes changing over time, the DFT allows you to view it as a collection of sine and cosine waves, each with its own specific frequency, amplitude, and phase.
1. The Core Concept: Deconstruction
Imagine playing a chord on a piano. Your ear hears a single complex sound wave, but your brain can instantly pull it apart into individual notes (e.g., C, E, and G).
The DFT does exactly this for any digital signal. It takes a discrete sequence of sampled data—like a finite buffer of digital audio or a row of pixels—and determines the exact recipe of pure frequencies needed to reconstruct that exact sequence.
Time Domain: Shows when an event happens but hides what frequencies are vibrating.
Frequency Domain: Shows which frequencies are present and how strong they are, but loses the direct timeline of when they occurred within that specific buffer of data.
2. The Mathematical Engine
For a sequence of N complex numbers x_n (your digital input signal), the DFT yields another sequence of N complex numbers X_k (the frequency bins) according to the formula:
To understand what this equation is doing intuitively:
The Probe (e^{-i \theta}): The term e^{-i \frac{2\pi}{N} k n} represents a complex exponential, which traces out a perfect circle in the complex plane. This acts as a pure, spinning reference frequency (a "probe") for frequency bin k.
The Dot Product (Multiplication & Summation): The formula multiplies your audio signal x_n sample-by-sample by this spinning wheel and sums the results.
Resonance: If your signal contains a frequency component that matches the speed of the spinning wheel, the multiplications line up constructively, and the sum "escapes" the center of the circle, creating a large value for X_k. If the frequencies don't match, they cancel each other out, averaging near zero.
3. What Does the Output Tell Us?
Because the output X_k consists of complex numbers (a + bi), each frequency "bin" contains two crucial pieces of information:
Magnitude (\sqrt{a^2 + b^2}): The absolute value represents the energy or amplitude of that specific frequency component. This is what you see dancing on a graphic equalizer or spectrum analyzer.
Phase (\tan^{-1}(b/a)): The angle represents the alignment or timing of that frequency wave—where its peaks and troughs sit relative to the beginning of the time buffer.
4. The Linear Algebra Perspective (The Matrix View)
Structurally, the DFT is simply a linear transformation. If you represent your input audio buffer as an N-dimensional vector \mathbf{x}, computing the DFT is equivalent to multiplying it by a massive N \times N matrix (F_N) composed of these complex roots of unity:
When this matrix is normalized by dividing it by \sqrt{N}, it becomes a unitary matrix (\mathcal{F}). In physical terms, being unitary means it preserves the total energy of the system (Parseval's Theorem). The energy of the sound in the time domain is exactly equal to the energy of the sound in the frequency domain.
Furthermore, this matrix has a unique property: applying it four times in succession brings you right back to your original signal (\mathcal{F}^4 = I). This binds the entire transform to a fixed geometric symmetry dictated by its four eigenvalues: 1, -1, i, and -i.
5. DFT vs. FFT: What's the Difference?
You will almost always hear "DFT" and "FFT" used interchangeably, but there is a distinct technical difference:
DFT is the mathematical transform itself. If you calculate it raw using the formula above, it requires O(N^2) operations. For a standard 4096-sample audio buffer, that requires roughly 16.7 million calculations.
FFT (Fast Fourier Transform) is a highly optimized algorithmic implementation of the DFT (most famously the Cooley-Tukey algorithm). By exploiting the periodic symmetries of the matrix, it breaks a large DFT down into smaller interleaved DFTs, reducing the computational complexity to O(N \log N). For that same 4096 buffer, an FFT only requires about 49,000 operations—making real-time audio visualization, filtering, and spectral synthesis possible.

