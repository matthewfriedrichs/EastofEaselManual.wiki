<p align="center">
<a href="https://github.com/matthewfriedrichs/FloatsManual/blob/master/Pictures/FloatsScreenShotNew.png"><img src="https://github.com/matthewfriedrichs/EastofEaselManual/blob/main/Pictures/BasicPolysynthPatch.png" alt="East of Easel Panel"></a>
</p>

Welcome to the East of Easel manual! By playing around with these examples and reading along with this manual, you will be well on your way to mastering East of Easel.

[**Please click this sentence to download a .zip folder containing the example patches.**](https://github.com/matthewfriedrichs/EastofEaselManual/raw/main/ExamplePatches/EastOfEaselExamplePatches.zip "Click Me!")

These patches will take you from standard East Coast patches to the West Coast self playing Krell patch.

## EX01 Basic Polyphonic Setup

This is a basic, brassy poly synth patch. This is the perfect patch to experiment with the wave knob on the oscillators as well as the filter and ADSRs.

The two oscillators are run into input 1 and input 2 on the mixer. The ring modulator on the mixer is the ring modulation of inputs 1 and 2.  ADSR 1 controls the filter contour, and ADSR 2 controls the VCA level. You can run the velocity signal from your midi controller to the “velo” input on the upper left of the panel to apply your midi keyboard velocity to the ADSR envelopes. You can also use the attenuverters below the filter cutoff and VCA knobs to control the depth of your envelope modulation even if you don’t have a keyboard with velocity.

The dual delays are set up as a stereo pair to provide a deeper stereo image of sound. The slight time modulation comes from the smooth random source. You can also patch these sources to the oscillator FM and get that vintage out of tune feel with subtle linear FM.

## EX02 High Pass Filtering

This patch is set up much like the previous one. However, the only sound sources used in the mixer are oscillator 1 and LPG1. The output of LPG1 is inverted to subtract the low pass filter from the oscillator resulting in a high pass filter. This is similar to how you can derive a high pass filter on the Ekdahl Polygamist or the Doepfer A-138e. You can change the sweep of the low pass gate with the decay knob as well as the attenuverter below the decay knob.

Oscillator 1 in this example is using a pure square wave output with PWM applied from the LFO out of its dedicated modulation oscillator. The rate of the modulation can go into the audio range and have key tracking applied. This makes it a fully functional second oscillator. The modulation oscillator oscillates between -5V and 5V just like a standard audio oscillator.

## EX03 Looping ADSR

The dual looping ADSR envelopes are great for when you are making drone patches, but this patch is pretty much like the first one. The first ADSR is set up as a looping LFO that sweeps the filter cutoff.

If you hold the keys down, you will notice that the looping ADSR is held at the end of the sustain portion of the envelope. This lets you apply the looping only to the end of the sound. This can be used to add vibrato and other effects to the release portions of your sound.

If you want the envelope to repeat endlessly, simply patch the EOC output jack to the gate input jack. In fact, this patch works on the two West Coast envelopes as well. If you want square wave modulation of the filter cutoff, simply patch the EOC output to the filter cutoff.

The time range of the ADSR envelopes is quite wide, so definitely take some time to experiment around with different times on the attack, decay, and release portions of the envelopes. If you want to get the sample looping ASR behavior as on Buchla synthesizers, set the sustain knob to 100% and use the decay knob to control the amount of time the LFO is sustained.

## EX04 FM Oscillators

This patch is very basic, and is set up to let you test out the range of FM options on one oscillator of East of Easel. Oscillator 1 is routed to a fully open filter, and the delays are off. I do have them set up as reverse feedback delays. If you want to hear that, just crank the wet/dry knobs of both delays.

This patch starts out with the modulation oscillator tuned above the main oscillator and slightly detuned. The FM knob is set fully to the left for linear FM. You can sweep it to the right to decrease the linear FM to 0 then go from 0 FM modulation to exponential FM. The difference between linear and exponential FM is that linear FM does not change the fundamental frequency of your sound. If you want gong tones and other detuned tones, use exponential FM.

Be sure to sweep the frequency and shape knobs of the LFO. You can even turn off the key tracking and use it as a chanter oscillator like on bagpipes. This oscillator has no anti aliasing and can fully glitch out with self feedback which is available for you on the attenuverters below the rate and shape knobs.

## EX05 Wave Folding

Just like the FM patch, this is a very basic patch that is arranged so you can experiment with the wavefolder. The rise and fall envelope located directly to the right of the wave folder is normalized to it. You can change the rise and fall time as well as the modulation depth to get different sounds. You can also use the attenuverters below the rise and fall knobs to get different envelope shapes just like you would on a Universal Slope Generator.

Now is also a great time to try using the external input to the wave folder. Just patch anything to the input and turn the mix knob fully to the right. If nothing is patched to the in jack, you will get the saw and pulse wave mixed sent to the wave folder. You should definitely try out the wave folder with a guitar to get an octave fuzz effect.

The timbre knob mixes the wavefolder with the default saw and pulse waveform of the oscillator. The wave folder also has a dedicated output so that you don’t have to tie the oscillator up when using the wave folder as an effect on an external signal.

## EX06 Kick Drum

This patch combines FM and wave folding with snappy envelopes to make a deep bass drum. This patch is set up to let you experiment with just how snappy the decay envelope on the LPG and the dedicated modulation envelope can get when you apply exponential feedback modulation with the attenuverters. You can also change the FM and fold cv depth to make new sounds. If you turn the decay of the LPG fully to the left and tease in a bit of negative feedback, you can get a gated drum sound.

If you want to get a little crazy, you can turn the wave folder into a noise source by feeding it back into itself and sweeping the mix knob. This is a fun way to make all kinds of percussive tones.

## EX07 Basic Split

What is a poly synth without the ability to split the keyboard and play two different sounds?
The good news is you can patch up the comparator on the slew and a crossfader to switch between the two West Coast voices depending on the key you press. This patch has the split set at C6. This patch lets you select the key where the split occurs with the knob of crossfader two. That’s the one to the lower right of sample and hold 2 clock divide.

Now you can play a bass sound with your left hand and some nice PWM string chords with your right hand. Or even sequence it.

## EX08 Basic Sequencing

Often misunderstood, the five step sequencer is actually quite powerful. On East of Easel the pitch and gate sequencer are separate. This means they can have their own clocks, number of steps, and their own reset trigger. This patch uses the LFO on the bottom left of the synthesizer as the clock, and has the gate reset both sequencers. This patch may be best experienced as a monophonic patch. If you play legato, you can pitch the sequence without resetting it.

The v/oct from the midi keyboard is added to the sequencer using one of the two summing modules on the right of the synthesizer. This signal is then sent to a quantizer so that the notes are more pleasing to the Western ear. The pitch sequencer covers -10V to 10V, so it does need a bit of taming if you intend to use it traditionally.

You can experiment with the LFO rate and the number of steps per sequence to get various rhythms. You can even use the attenuverter for LFO rate to change the rate according to the pitch of the sequencer. It won’t be that extreme with this patch.

## EX09 Return of the Krell

The Krell patch is a patch developed by Todd Barton, and it is based on the music of the Krell aliens as made famous in the movie Forbidden Planet. Yeah, the one with the robot.

Anyway, if you are listening to this patch and realizing that this use of East of Easel is not for you, I completely understand. I unironically like this kind of stuff, but I’m also the guy that made the synthesizer. However, there is one thing to take from this patch even if you don’t care for it. 

The pitch sequencer uses all 5 steps while the gate sequencer only uses 3 steps. That provides a 15 step long sequence. Likewise the clock dividers on the sample and holds that provide random pitches are also set to prime numbers, 3 and 7. These are triggered by the gate sequencer that only has 2 active steps, another prime number. By combining smaller prime number sequences, you can make even longer sequences with very minimal data. I do use quantizers to clean the pitch up a bit. To counteract this bit of normality I have set the second LFO to loop freely and trigger sample and hold 1 as it pleases while the looping ADSR 2 adds audio rate FM modulation as it sees fit.

Even with all of these patch cables, I did keep the normalizations enabled to save on the number of patch cables needed. For the most part this patch is here to prove that East of Easel can do all the crazy West Coast self playing and generating patches after you’ve played around with all of those pretty standard poly synth patches. Just goes to show you that even a synth with a button labeled normal can get pretty weird.
