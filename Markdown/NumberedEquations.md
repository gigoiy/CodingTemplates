# Solution to Cross-Platform Numbered LaTeX Equations

Since numbering equations in a Markdown file is a pain to do cross-platform due to different styles of Markdown being used, this file describes my solution to numbering equations using basic Markdown functionality.

**Basic Numbered Equation Format**
<p align="left">(1)</p>

$$ f(x) = mx + b $$

## Example


### Section 1: Plots of the Sampled Signals
Sampled signals can be shown as: 

<p align="left">(1)</p>

$$ y_i[n] = x_i(nT_s) $$

Where

<p align="left">(2)</p>

$$ T_s = 1/F_s $$

Since the eight signals given to me to sample are just three different signals at different sampling frequencies, the three signals that were sampled are:

<p align="left">(3)</p>

$$ x_0 = \cos(2\pi10kHz*t) $$

<p align="left">(4)</p>

$$ x_1 = \sin(2\pi10kHz*t) $$

<p align="left">(5)</p>

$$ x_2 = \cos(2\pi10kHz*t+45^\circ) $$