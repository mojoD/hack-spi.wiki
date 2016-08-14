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

The Sample file used is also special and adheres to the RIFF wave file specification.  The RIFF wave file (.wav) which is encoded and not human readable contains the recording of the sample encoded in linear pulse code modulation (LPCM) format.  This will mean a series of 16-bit bytes representing each sample point (called a sample frame) would be stored for the entire recording.  The sample rate is also stored in the RIFF wave file.  A common sample rate would be 44,100 frames per second.  That would mean that a sample that was recorded and lasted half a second would have 22,050 frames stored in the RIFF wave file.  Other Meta Information in the RIFF wave file includes the note/pitch of the sample, a sustaining loop start, sustaining loop end, sustaining loop duration, sample size in frames, sample rate in frames and sample duration in seconds.  

The key information in the meta data that sets it apart from just playing samples in a software synthesizer is the sustaining loop start, end and duration information.  The sound designer building a Soundfont file listens to determine in a wave file where they could loop in sample frames in order to sustain a note if it was longer than the sample length.  For example, if a you are playing a half note at 60 beats per measure, this means you would expect the note to last 2 seconds when played.  If a sample, is only 1/2 a second long this means that some how you must stretch the sample to last 2 seconds to play the half note.  This is done with a RIFF wave file by playing the first part of the sample point up to the sustain loop start, looping the portion of the sample from the sustain loop start point to the sustain loop end part as many times as need and then playing the end of the sample from the sustain loop end point to the end of the sample.  The following is a picture of the sample loop in a wave file as an example:
     
![](https://github.com/mojoD/midiloops/blob/master/images/zzz-RIFFwave.png)

## Soundfont Implementation in Midiot for Sonic Pi

The Midiot uses the information in the Soundfont file and the corresponding RIFF wave files (.wav) as the instruments used to play notes using the instrument command in Sonic Pi.  In order to use this Soundfont information you must first convert it from the encoded format it is in to something that can be read by the Midiot in Sonic Pi.  You use the sf2sonicpi.rb ruby program to do this as follows:

sf2sonicpi.rb 32MbGMStereo.sf2 default

Where sf2sonicpi.rb is the program, 32MbGMStereo.sf2 is the name of the soundfont file to convert and default is the name of the directory to put the converted files into.  

The resulting file folder now contains a number of different files including:
+ .presets.info - contains the summary information from the soundfont file
+ BrightPiano.pisf - for each instrument the name and pisf extention (pi soundfont) 
+ BrightPiano C4.wav - all the sample wave files

The .preset.info file has information about each preset including instruments to use and various settings.  The following is the line in the preset.info file represeting the Grand Piano:

```
000,000,GrandPiano,0,127,0,46,126.83622,125.06404,-0.00775,GrandPiano,0,127,0,46,126.83622,1.9379,0.00969,GrandPiano,0,127,47,71,128.60328,125.06404,-0.00775,GrandPiano,0,127,47,71,128.60328,1.9379,0.00969,GrandPiano,0,127,72,98,129.76866,125.06404,-0.00775,GrandPiano,0,127,72,98,129.76866,1.9379,0.00969,GrandPiano,0,127,99,127,0,125.06404,-0.00775,GrandPiano,0,127,99,127,0,1.9379,0.00969,GrandPiano,999,999

The first 000 is the bank, the next 000 is the program/patch, the name of the instrument, velocity range start, velocity range end, note range start, note range end, low pass filter, pan, detune, next instrument to use .....
```

There is a .pisf file for each instrument in the Soundfont file.  Here is a portion of the .pisf file for the GrandPiano for notes 53 through 67:

```
GrandPiano,53,1.0,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,54,1.05946,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,55,1.12246,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,56,1.18921,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,57,1.25992,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,58,1.33484,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,59,1.41422,BrightPiano F3,44100,37275,0.8452,37020,37271,251,53,0
GrandPiano,60,1.0,BrightPiano C4,44100,48334,1.096,48159,48326,167,60,0
GrandPiano,61,1.05946,BrightPiano C4,44100,48334,1.096,48159,48326,167,60,0
GrandPiano,62,1.12246,BrightPiano C4,44100,48334,1.096,48159,48326,167,60,0
GrandPiano,63,1.18921,BrightPiano C4,44100,48334,1.096,48159,48326,167,60,0
GrandPiano,64,1.25992,BrightPiano C4,44100,48334,1.096,48159,48326,167,60,0
GrandPiano,65,1.0,BrightPiano F4,44100,45466,1.031,45336,45460,124,65,0
GrandPiano,66,1.05946,BrightPiano F4,44100,45466,1.031,45336,45460,124,65,0
GrandPiano,67,1.12246,BrightPiano F4,44100,45466,1.031,45336,45460,124,65,0
```

The format is Instrument Name, note to play, rate to use, name of sample, sample rate, sample size, sample length in secs, sustain loop start, sustain loop end, sustain loop duration in frames, base midi note of sample, pointer to next sample

This information is read in by the Midiot to play a specific note.  For example, if note 62 (D4) for a half note duration was played:
+ the BrightPiano C4.wav sample file would be used
+ the sample would be played 1.12246 times faster (i.e. the rate to get C4 to D4)
+ the beginning portion of the sample would be played (frames 0 to 48158)
+ the sustaining loop from frame 48159 to 48326 would be repeated 238 times
+ the end portion of the smaple 48327 to 48344 would be played
+ it would apply the appropriate low pass filter 
+ it would apply the appropriate pan

The low pass filter and pan could be overridden if the information was in the midi file being played or was provided inside of Sonic Pi and passed as an argument in the Midiot instrument command.  This processing to play the sample using the sustaining loop is done in Supercollider using the new synthdef sonic-pi_wav_looper.

## Summary and Other Considerations

The sf2sonicpi.rb program translates a Soundfont file to a set of files that are used by the Midiot running in Sonic Pi to play sample at the correct rate to play the pitch desired for the duration required.  

The sf2sonicpi program can only be run using a Windows operating system.  This processing is very complex and as such may run into problems when converting into the Midiot needed files.  It has been only tested using a single soundfont file.  This Soundfont file was converted and the conversion default folder with all the files is available for download at:

[Converted Soundfont Folder](https://www.dropbox.com/sh/4ws4o6omrbazn0r/AAC_UlC8wWJdkFjLHjT7Qhz6a?dl=0)

If you want to get up and running quickly, I suggest that you just download the default folder from dropbox and start using Midiot with an already converted Soundfont file rather than go through the process described in this document.  But, if you are not faint of heart by all means give the sf2sonicpi program a whirl and convert you own soundfont files.  I will be trying some new soundfont files myself in the future and would be glad to help with any Soundfont files you are trying to convert. 

