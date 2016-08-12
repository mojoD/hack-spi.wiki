## Soundfont Background

Soundfont was originally developed by Creative Labs to support their Sound Blaster sound cards for use in General Midi Support.  It is a file format and the associated specification/standard that is used to hold information about General Midi instruments that can be used by Software Synthesizers to generate audio that sounds like real world instrument.  Midi files do note contain any sounds, only instructions to render them.  To render the midi files, sample based software synthesizers use recordings of instruments (called samples) that are stored on the computer.  Software synthesizers allow users to use Soundfont banks of instruments with their corresponding custom samples to create music from Midi or other non-audio sources.  

The current Sonic Pi implementation does not utilize Soundfont instruments.  The sf2sonicpi.rb ruby program translates a Soundfont file, which is encoded and not human readable, to a format that Midiot uses inside of Sonic Pi to generate instrument sounds.  You first run sf2sonicpi.rb against a Soundfont file to generate a folder with these Midiot readable files and then in Sonic Pi call them in to play them using the instrument command.  See section 2, Using Midiot in Sonic Pi for further information on how to use these Soundfont instruments within Sonic Pi using Midiot.

A Soundfont file has a layer concept or hierarchy as part of the standard.  Working are way up from bottom to top of the hierarchy, it starts with the Sample Layer.  The sample layer points to a sample file and has parameters about the sample like the sample name, sample rate, key/pitch of the sample, fine tuning information to slightly change the pitch.  

```
    SampleName=BrightPiano C4
        SampleRate=44100
        Key=60
        FineTune=0
        Type=1
```

The next higher level is the instrument level in a Soundfont file.  The instrument level has information for every instrument including the instrument name, sample or samples to use (an instrument can be multisample), key range to use the given sample for, the velocity range that the sample is good for, overrides for looping which is seldom used, pan information, fine tune information (usually used in panning to create a stereo effect) and other information about modulators to use like lpf, hpf, envelope info, reverb, vibrato, chorus, etc.  The following example is an instrument specification for a Grand Piano after it was decompiled from the encoded format using sf2sonicpi.rb: 

```
 InstrumentName=GrandPiano

        Sample=BrightPiano C2
            Z_LowKey=0
            Z_HighKey=40
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=10
            Z_sampleModes=1

        Sample=BrightPiano F2
            Z_LowKey=41
            Z_HighKey=47
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=3
            Z_sampleModes=1

        Sample=BrightPiano C3
            Z_LowKey=48
            Z_HighKey=52
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=65532
            Z_sampleModes=1

        Sample=BrightPiano F3
            Z_LowKey=53
            Z_HighKey=59
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=65532
            Z_sampleModes=1

        Sample=BrightPiano C4
            Z_LowKey=60
            Z_HighKey=64
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=65534
            Z_sampleModes=1

        Sample=BrightPiano F4
            Z_LowKey=65
            Z_HighKey=71
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=65534
            Z_sampleModes=1

        Sample=BrightPiano C5
            Z_LowKey=72
            Z_HighKey=76
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=65533
            Z_sampleModes=1

        Sample=BrightPiano F5
            Z_LowKey=77
            Z_HighKey=83
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_sampleModes=1

        Sample=BrightPiano C6
            Z_LowKey=84
            Z_HighKey=127
            Z_LowVelocity=0
            Z_HighVelocity=127
            Z_startloopAddrsOffset=0
            Z_endloopAddrsOffset=0
            Z_startloopAddrsCoarseOffset=0
            Z_endloopAddrsCoarseOffset=0
            Z_fineTune=65531
            Z_sampleModes=1

        GlobalZone
            GZ_initialFilterFc=9023
            GZ_chorusEffectsSend=100
            GZ_reverbEffectsSend=200
            GZ_freqModLFO=64418
            GZ_freqVibLFO=64418
            GZ_decayVolEnv=4302
            GZ_sustainVolEnv=1000
            GZ_releaseVolEnv=0
```

The highest layer of a Soundfont file is the preset level.  The preset level identifies the bank and program/patch number for the sound to be played.  The preset level identifies which instruments to play for a given preset based on key ranges and velocity ranges being played.  This is somewhat redundant with the instrument level, but, allows a sound designer to blend various instruments together for the final sound.  The following is a preset for the Piano which would be accessed using bank and program/patch from a Midi Sequencer or using Sonic Pi with the Midiot extension: 

```
    PresetName=GrandPiano
        Bank=0
        Program=0

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=0
            L_HighVelocity=46
            L_initialFilterFc=63452
            L_pan=64536
            L_fineTune=65531

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=0
            L_HighVelocity=46
            L_initialFilterFc=63452
            L_pan=1000
            L_fineTune=5

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=47
            L_HighVelocity=71
            L_initialFilterFc=64336
            L_pan=64536
            L_fineTune=65531

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=47
            L_HighVelocity=71
            L_initialFilterFc=64336
            L_pan=1000
            L_fineTune=5

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=72
            L_HighVelocity=98
            L_initialFilterFc=64919
            L_pan=64536
            L_fineTune=65531

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=72
            L_HighVelocity=98
            L_initialFilterFc=64919
            L_pan=1000
            L_fineTune=5

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=99
            L_HighVelocity=127
            L_pan=64536
            L_fineTune=65531

        Instrument=GrandPiano
            L_LowKey=0
            L_HighKey=127
            L_LowVelocity=99
            L_HighVelocity=127
            L_pan=1000
            L_fineTune=5

        GlobalLayer
            GL_initialAttenuation=250
``` 

The Soundfont hierarchy then is Presets, that have Instruments, that have Samples.  Based on the pitch and velocity of a note being played the correct sample, pan, fine tune and other information about modulators to use like lpf, hpf, envelope info, reverb, vibrato, chorus, etc will be chosen.  So, it is much more than just picking the right sample to play.  

The Sample file used is also special and adheres to the RIFF wave file specification.  The RIFF wave file (.wav) which is encoded and not human readable contains the recording of the sample encoded in linear pulse code modulation (LPCM) format.  This will mean a series of 16-bit bytes representing each sample point (called a sample frame) would be stored for the entire recording.  The sample rate is also stored in the RIFF wave file.  A common sample rate would be 44,100 frames per second.  That would mean that a sample that was recorded and lasted half a second wound have 22,050 frames stored in the RIFF wave file.  Other Meta Information in the RIFF wave file includes the note/pitch of the sample, a sustaining loop start, sustaining loop end, sustaining loop duration, sample size in frames, sample rate in frames and sample duration in seconds.  

The key information in the meta data that sets it apart from just playing samples in a software synthesizer is the sustaining loop start, end and duration information.  The sound designer building a Soundfont file listens to determine in wave file where they could loop in sample frames in order to sustain a note if it was longer than the sample length.  For example, if a you are playing a half note at 60 beats per measure, this means you would expect the note to last 2 seconds when played.  If a sample, is only 1/2 a second long this means that some how you must stretch the sample to last 2 seconds to play the half note.  This is done with a RIFF wave file by playing the first part of the sample point up to the sustain loop start, looping the portion of the sample from the sustain loop start point to the sustain loop part as many times as need and then playing the end of the sample from the sustain loop end point to the end of the sample.  The following is a picture of the sample loop in a wave file as an example:
     
