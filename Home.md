# Stereo FIR Equalizer

This tool uses the audio interface to measure a test signal through a feedback loop (speakers to microphone). The output is an impulse response that inverts the system response.

The emitted signal is then close to the ideal signal (which is what the system outputs digitally).

This process, in the form presented here, brings forth two artifacts:

* the signal will be out of balance, this can be undone using the conventional "balance" control
* a remenant of room and system response, audible as noise. This excess is specific to the system and can be equalized away with an ordinary "minimum phase" equalizer (using e.g. the outstanding Room EQ Wizard), leaving the clean signal . This is best done after balancing.

These artifacts are a consequence of energy conservation. The sequence involved is similar to "Golay Sequences" in that the sum of the autocorrelations is similar to a unit pulse. The test signal is a train of generic bandpasses that resemble a mix of human hearing and typical small sound system performance.