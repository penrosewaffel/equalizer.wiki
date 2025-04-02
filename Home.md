
# How to Equalize Your Stereo System

When working with stereo signals, there's a neat trick that comes into play. A stereo signal, which doesn’t include any DC offset, is best thought of as a pair: one channel carrying the sum (X1 + X2) and one carrying the difference (X1 - X2). What this means is that your two speakers naturally create a “real” part (from the sum) and an “imaginary” part (from the difference).

Here’s how you can use this concept to fine-tune (or equalize) your system:

1. Set Up Your Equalizer for Normal Playback

Start with your equalizer set to the standard mode. This is your baseline, where everything sounds balanced.

2. Reverse the Polarity of One Speaker

Flip the wiring of one speaker so that its phase is inverted. What you’ll notice is that the error (or imbalance) in the equalizer settings doubles because now the real parts are canceling each other and only the discrepancy shows up.

3. Adjust the Equalizer and Undo the Polarity Reversal

Correct the equalizer settings to compensate for the doubled error, and then switch the speaker back to its normal polarity.

You can even take it one step further.

4. Phase Shift by 90° or 270°

Now, instead of flipping polarity, shift one of the channels by 90° (or 270°), or shift both about +/- 45°. In an ideal setup, this should allow the “imaginary” component to come through clearly. Aside from some minor differences due to the physical setup, both the 90° and 270° shifted signals should sound pretty much the same.

5. Fine-Tune Your Equalizer Again

With the phase-shifted signal, make another round of adjustments. This time, the corrections should be smaller since you’re now working with the balanced imaginary part.

In essence, in this way, you are fixing the phases, which you can't influence directly with ordinary IIR filters like they are found in equalizers. As it turns out, every resonance in the setup can be resolved in many ways, and some of these ways have more coherent phase.

# Stereo FIR Equalizer

The tool presented here uses the audio interface to measure a test signal through a feedback loop (speakers to microphone). The output is an impulse response that inverts the system response.

The emitted signal is then close to the ideal signal (which is what the system outputs digitally).

This process, in the form presented here, brings forth two artifacts:

* the signal will be out of balance, this can be undone using the conventional "balance" control
* a remenant of room and system response, audible as noise. This excess is specific to the system and can be equalized away with an ordinary "minimum phase" equalizer (using e.g. the outstanding Room EQ Wizard), leaving the clean signal . This is best done after balancing.

These artifacts are a consequence of energy conservation. The sequence involved is similar to "Golay Sequences" in that the sum of the autocorrelations is similar to a unit pulse. The test signal is a train of generic bandpasses that resemble a mix of human hearing and typical small sound system performance.