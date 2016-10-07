# Overview

The Midiot is a ruby program that gives you the ability to play Soundfont instruments and midi files in Sonic Pi.  Soundfont instruments provide a library of General Midi Instruments (128 instruments in most libraries).  These instruments contain the full 127 note range which can be played/stretched to any duration without changing the pitch of the note being played.  This means that you could play a whole note of a piano and it would last for then entire 4 beats of a loop inside of Sonic Pi.  In addition to the power of Soundfont instruments, the Midiot gives you the ability to play entire Midi Songs, a track from a Midi Song or a portion of a Midi Song called a Midi-Loop in sonic Pi instead of playing a single note.  The Midi capability can be played on a Soundfont instrument or existing Sonic Pi synths.  Check out the [youtube playlist](https://www.youtube.com/playlist?list=PLYuaqec79vK7t49cBIiNMy7XIjdaytAnZ) if you hate reading documentation (shame on you)


## Running The Midiot 
### Load the Base Program in the Buffer
The Midiot can be viewed as an extension to Sonic Pi.  It is not part of the base code of Sonic Pi and since there is not yet an established framework for plug-ins for Sonic Pi the ruby code for the Midiot is loaded into Sonic Pi by being included via a require statement in the init.rb program.  This init.rb program is run each time you start Sonic Pi.  

### Basic Features of The Midiot
The Midiot adds a few major features to the functionality of Sonic Pi.  These are implemented as new commands in Sonic Pi.  The new commands are:  
+ instrument: like synth or sample command, but, plays a Soundfont Instrument 
+ readMidiLoop:  reads a Midi file into Sonic Pi that can be played using Instrument or midiSynth
+ buildMidiNotes: creates a midinote array
+ buildMidiTiming: creates an array with sleep times
+ buildMidiRlease: creates an array with the length of the note
+ midiSynth: used to play an imported Midi file using Sonic Pi synths  

### The instrument command
The instrument command is used much like you currently use sample, synth or play commands.  It can be used to play a note using a Soundfont file instrument.  The note can be played for midi note 1 to 127 and can be any duration.  Most Soundfont instruments are based on samples that sound very realistic, so, the instrument command is very beneficial when wanting to use Sonic Pi to play something that sounds like live musicians playing traditional instruments.  The most basic format of the instrument command is:

**instrument** what_to_play    

The what_to_play is either a midi note number, symbol or a midiArray.  

```ruby
    instrument 60 # plays a C4 note using the default Soundfont instrument of piano.  Like "play 60" plays a beep
    instrument :C4 # plays the same C4 note on the Soundfont Piano instrument 
```  
The next option is to change the instrument used.  In the general midi format (GM 1 Sound Set) there is the concept of patches and banks.  A patch is from 000 to 127 (128 instruments) and the bank number represents a group of patches.  So, you might have one bank for certain types of instruments and another bank for another group of instruments.  Most Soundfont libraries have at least two banks.  Bank "000" for musical instruments (piano, guitar, strings, etc) and bank "128" for drum kits.  

The combination of Bank and Patch will point to the instrument to use.  If you don't specify the gmBank it assumes it is bank "000".  

```ruby
    instrument 60, gmBank: "000", gmPatch: "000"  # plays a C4 note using the Grand Piano Soundfont Instrument
    instrument :D3, gmPatch: "045"  # plays the D3 note using Pizzicato Strings (assumes gmBank is 000) 
    instrument :35, gmBank: "128", gmPatch: "000"  # plays the bass drum as note numbers in drumkits are specific drums
```

In addition to playing a single note, you can play a group of notes just like you would when using the play command in Sonic Pi. 

```ruby
    randomNotes = ([60, 67, 39, 75]).choose # randomly choose one of four notes
    instrument randomNotes, gmPatch: "018" # random notes played on a Rock Organ 
```   

The next feature is what sets apart the instrument command from the native sample command.  It is the duration command.  It is the duration in beats that you want to play the note.  This is especially useful when the note you want to play is longer than the length of the sample size being used.  It will lengthen or shorten the length the note is played without changing the pitch.

```ruby
    instrument :C4, gmPatch: "018", duration: 2 # C4 note played on a Rock Organ for two beats (half note)
    instrument :D3, gmPatch: "018", duration: 0.25 # D3 sixteenth note played on a Rock Organ 
``` 

There are many other options for the instrument command that are primarily used to "shape" the sound of the instrument above and beyond the basic sample that is loaded.  These options are optional and include:
+ gmPathDir - path to the folder where the Soundfont library converted for Sonic Pi files are 
+ amp - volume to play the instrument
+ attack - duration of the attack phase of the envelope
+ decay - duration of the decay phase of the envelope
+ sustain - duration of the sustain phase of the envelope 
+ release - duration of the release phase of the envelope
+ lpf - Low pass filter cutoff value. A MIDI note representing the highest frequencies to be present in the sound. 
+ hpf - high pass filter cutoff value. A midi note representing the lowest frequencies to be excluded in the sound.
+ bpm - the beats per measure in the song.
+ pan - position of the sound in stereo.  -1 is full left, 0 is the middle and 1 is full right.

All the above options except for gmPathDir are similar to the options available in the native sample command in Sonic Pi and work basically in the same manner.  They don't utilize the sample command synthdef in supercollider however.  The instrument command utilizes a new synthdef (sonic-pi-wav_looper) that was created in supercollider to support the Midiot.  You can look at the Technical Section of this Wiki if you are interested in how this works behind the scenes.  Since it uses a new synth def, this must be loaded using the load_synthdefs command.  See the Installation section to see how you load the synthdefs into a directory to use in Sonic Pi.

The following is the setup for using instruments in Sonic Pi passing all the options.

```ruby
    gmPathDir = "C:/Users/Michael Sutton/Midiloop/default/"
    load_synthdefs "C:/Users/Michael Sutton/Desktop/my-synths/"
    bpm = getBPM(mloopDir).to_i * 2.0
    use_bpm bpm
    set_volume! 1.0

    live_loop :demo1 do
        
      instrument midiIn,duration: 1.0, gmBank: "000", gmPatch: "017", gmPathDir: "C:/Users/Michael Sutton/Midiloop/default/", amp: 1.0, attack: 0.01, decay: 0.3, sustain: 0.5, release: 1.0, lpf: 128, hpf: 1, bpm: 60, pan: 0.0
      sleep 2 #half notes
    end
```

### Playing Midi with the Instrument Command and Synths

In addition to playing midi notes, the instrument command can play a series of midi notes using a midi array.  The midi array has information on what note to play, when to play it, how long to play it and velocity to play it at.  Also, the midi array contains general information on the volume, reverb, pan, etc that should be used.  To build the midi array you use the buildMidiArray, buildMidiNotes, buildMidiTiming and buildMidiRelease commands.

### The buildMidiArray command

This command reads in a midiloop file (.mloop) that has been created using the midi2sonicpi ruby program that converted a midi file into a set of mloop files representing each track in the midi file, as well as, a chunk of ruby code that will play the midi loop in Sonic Pi.  See the midi to sonic pi section of this wiki to learn how to use midi2sonicpi to convert midi files to mloop files.  The buildMidiArray command will read this midiloop file into a midi array to be used in Sonic Pi.  

The basic format of the buildMidiArray command is:

```ruby
mloops1 = "Track_02 - DRUM - Drum Kit.mloop"
midiIn1 = readMidiLoop(mloopDir: mloopDir, mloop: mloops1, sliceBegin: '0', sliceLength: '-1', transpose: 0)
noteArray1 = buildMidiNotes(midiIn1); timingArray1 = buildMidiTiming(midiIn1); releaseArray1 = buildMidiRelease(midiIn1)
live_loop :sampleloop_Channel1 do
  i = tick
  instrument noteArray1[i].to_i, gmBank: "128", gmPatch: "000", gmPathDir: gmPathDir, bpm: bpm, amp: 1.4, release: releaseArray1[i].to_f+0.0, lpf: 128.0
  sleep timingArray1[i].to_f
end
```

The arguments used are:
+ mloopDir - directory where the midiloop (.mloop) files are stored
+ mloop - name of the mloop file to use
+ sliceBegin - if you want to use part of the midi loop the start point (Beat.Measure.Tick format)
+ sliceLength - if you want to use part of the midi loop file the end point (Beat.Measure.Tick format)
+ transpose - number of midi notes to transpose the midi

In the above example, we are reading in a Piano track from a midi file that was created in and store in the identified mloopDir directory.  When you use midi2spi to create these mloop files it will create a mloop file and ruby code for each track, as well as, an AllTracks.rb file that will play the entire song.  Also, in the above example, sliceBegin is set to 0 and sliceEnd is set to -1 which means play the song to the end.  It does not transposing and only plays the track once.  

The midi array that gets generated can be played using the instrument command previously discussed.  You play the midi array by replacing the note number or note name when using the instrument command.  For example, the following code plays midi track all the way through using the gmPatch "000" (Grand Piano) at the amp/volume of 2.0.

```ruby
mloops2 = "Track_03 - AC.PIAN - Acoustic Grand Piano.mloop"
midiIn2 = readMidiLoop(mloopDir: mloopDir, mloop: mloops2, sliceBegin: '0', sliceLength: '-1', transpose: 0)
noteArray2 = buildMidiNotes(midiIn2); timingArray2 = buildMidiTiming(midiIn2); releaseArray2 = buildMidiRelease(midiIn2)
live_loop :sampleloop_Channel2 do
  i = tick
  instrument noteArray2[i].to_i, gmBank: "000", gmPatch: "000", gmPathDir: gmPathDir, bpm: bpm, amp: 2.0, release: releaseArray2[i].to_f+1.0, lpf: 128.0
  sleep timingArray2[i].to_f
end
``` 

In Live Coding performances you probably wouldn't want to play the whole midi track, but, rather a portion of it like you would a sample.  Let's say that you liked the portion of the midi track that started in Measure 6, Beat 1 and went to Measure 9, Beat 3, Tick 60 (there are 120 ticks per beat) and you wanted it to loop.  The following readMidiLoop code would be used:

```ruby
    midiIn = readMidiLoop(mloopDir: mloopDir, mloop: mloops0, sliceBegin: "6.1.0", sliceEnd: "9.3.60", transpose: 0, loopIt: "Y")
``` 
### Play an entire Midi Track

As stated earlier when you run the midi2sonicpi program a number of ruby files and midiloop (.mloop) files are generated.  The following is an example of the files generated from running the midi2sonicpi program against the midi version of the classic song Georgia by Ray Charles.

![](https://github.com/mojoD/midiloops/blob/master/images/zzz%20-georgia.png)

This generated seven tracks of midi loops and corresponding ruby code to play each track separately, an AllTracks ruby program that will play the entire song in Sonic Pi and some debug files (header.txt, logfile.txt, MidiEventDump.txt).  If you load the Piano Track ruby code into Sonic Pi buffer 0 it would play the piano track:

```ruby
gmPathDir = "C:/Users/Michael Sutton/.sonic-pi/Midiloop/default/" # Use Directory Generated by sf2SonicPi.rb
mloopDir = "C:/Users/Michael Sutton/.sonic-pi/Midiloop/georgia/" #use Directory Generated by midi2SonicPi.rb
load_synthdefs "C:/Users/Michael Sutton/.sonic-pi/Midiloop/my-synths/"
bpm = getBPM(mloopDir).to_i * 1.0 # read in from file. You will probably have to adjust the multiplier of 1.0 up or down to get the right tempo
use_bpm bpm  
set_volume! 1.0

mloops0 = "Track_01 - PIAN - Acoustic Grand Piano.mloop"
midiIn0 = readMidiLoop(mloopDir: mloopDir, mloop: mloops0, sliceBegin: '0' , sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray0 = buildMidiNotes(midiIn0); timingArray0 = buildMidiTiming(midiIn0); releaseArray0 = buildMidiRelease(midiIn0)
live_loop :sampleloop_Channel0 do
  i = tick
  instrument noteArray0[i].to_i, gmBank: "000", gmPatch: "000", gmPathDir: gmPathDir, bpm: bpm, amp: 1.8, release: releaseArray0[i].to_f, lpf: 128.0
  sleep timingArray0[i].to_f
end
```

If you loaded the AllTracks.rb file, each track would be a live loop and the following would be loaded and would play the entire midi version of the song Georgia:

```ruby
gmPathDir = "C:/Users/Michael Sutton/.sonic-pi/Midiloop/default/" # Use Directory Generated by sf2SonicPi.rb
mloopDir = "C:/Users/Michael Sutton/.sonic-pi/Midiloop/georgia/" #use Directory Generated by midi2SonicPi.rb
load_synthdefs "C:/Users/Michael Sutton/.sonic-pi/Midiloop/my-synths/"
bpm = getBPM(mloopDir).to_i * 1.0 # read in from file. You will probably have to adjust the multiplier of 1.0 up or down to get the right tempo
use_bpm bpm
set_volume! 1.0

mloops0 = "Track_01 - PIAN - Acoustic Grand Piano.mloop"
midiIn0 = readMidiLoop(mloopDir: mloopDir, mloop: mloops0, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray0 = buildMidiNotes(midiIn0); timingArray0 = buildMidiTiming(midiIn0); releaseArray0 = buildMidiRelease(midiIn0)
live_loop :sampleloop_Channel0 do
  i = tick
  instrument noteArray0[i].to_i, gmBank: "000", gmPatch: "000", gmPathDir: gmPathDir, bpm: bpm, amp: 1.8, release: releaseArray0[i].to_f, lpf: 128.0
  sleep timingArray0[i].to_f
end

mloops1 = "Track_02 - STRING - String Ensemble 1.mloop"
midiIn1 = readMidiLoop(mloopDir: mloopDir, mloop: mloops1, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray1 = buildMidiNotes(midiIn1); timingArray1 = buildMidiTiming(midiIn1); releaseArray1 = buildMidiRelease(midiIn1)
live_loop :sampleloop_Channel1 do
  i = tick
  instrument noteArray1[i].to_i, gmBank: "000", gmPatch: "048", gmPathDir: gmPathDir, bpm: bpm, amp: 1.1, release: releaseArray1[i].to_f, lpf: 128.0
  sleep timingArray1[i].to_f
end

mloops2 = "Track_03 - BAS - Electric Bass (finger).mloop"
midiIn2 = readMidiLoop(mloopDir: mloopDir, mloop: mloops2, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray2 = buildMidiNotes(midiIn2); timingArray2 = buildMidiTiming(midiIn2); releaseArray2 = buildMidiRelease(midiIn2)
live_loop :sampleloop_Channel2 do
  i = tick
  instrument noteArray2[i].to_i, gmBank: "000", gmPatch: "033", gmPathDir: gmPathDir, bpm: bpm, amp: 1.6, release: releaseArray2[i].to_f, lpf: 128.0
  sleep timingArray2[i].to_f
end

mloops3 = "Track_04 - HARMONIC - Harmonica.mloop"
midiIn3 = readMidiLoop(mloopDir: mloopDir, mloop: mloops3, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray3 = buildMidiNotes(midiIn3); timingArray3 = buildMidiTiming(midiIn3); releaseArray3 = buildMidiRelease(midiIn3)
live_loop :sampleloop_Channel3 do
  i = tick
  instrument noteArray3[i].to_i, gmBank: "000", gmPatch: "022", gmPathDir: gmPathDir, bpm: bpm, amp: 1.9, release: releaseArray3[i].to_f, lpf: 128.0
  sleep timingArray3[i].to_f
end

mloops4 = "Track_05 - OBO - Oboe.mloop"
midiIn4 = readMidiLoop(mloopDir: mloopDir, mloop: mloops4, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray4 = buildMidiNotes(midiIn4); timingArray4 = buildMidiTiming(midiIn4); releaseArray4 = buildMidiRelease(midiIn4)
live_loop :sampleloop_Channel4 do
  i = tick
  instrument noteArray4[i].to_i, gmBank: "000", gmPatch: "068", gmPathDir: gmPathDir, bpm: bpm, amp: 1.6, release: releaseArray4[i].to_f, lpf: 128.0
  sleep timingArray4[i].to_f
end

mloops5 = "Track_06 - ORGA - Percussive Organ.mloop"
midiIn5 = readMidiLoop(mloopDir: mloopDir, mloop: mloops5, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray5 = buildMidiNotes(midiIn5); timingArray5 = buildMidiTiming(midiIn5); releaseArray5 = buildMidiRelease(midiIn5)
live_loop :sampleloop_Channel5 do
  i = tick
  instrument noteArray5[i].to_i, gmBank: "000", gmPatch: "017", gmPathDir: gmPathDir, bpm: bpm, amp: 2.0, release: releaseArray5[i].to_f, lpf: 128.0
  sleep timingArray5[i].to_f
end

mloops6 = "Track_07 - DRUM - Drum Kit.mloop"
midiIn6 = readMidiLoop(mloopDir: mloopDir, mloop: mloops6, sliceBegin: '0', sliceLength: '-1', loopFor: '1', transpose: 0)
noteArray6 = buildMidiNotes(midiIn6); timingArray6 = buildMidiTiming(midiIn6); releaseArray6 = buildMidiRelease(midiIn6)
live_loop :sampleloop_Channel6 do
  i = tick
  instrument noteArray6[i].to_i, gmBank: "128", gmPatch: "000", gmPathDir: gmPathDir, bpm: bpm, amp: 1.3, release: releaseArray6[i].to_f, lpf: 128.0
  sleep timingArray6[i].to_f
end
```

The other options for midisynth are the same as they are for the Sonic Pi synth commands as the midisynth command utilizes the synth command to play the midi array.

### Summary

The Midiot implemented three commands for Sonic Pi (instrument, readMidiLoop and midisynth) to enable you to play Soundfont based instruments and midi within Sonic Pi.  This opens up a bunch of new uses of sonic Pi for more traditional music, as well as, another option when doing Live Coding electronic performances.

Check out the [youtube playlist](https://www.youtube.com/playlist?list=PLYuaqec79vK7t49cBIiNMy7XIjdaytAnZ) for examples of *"The Midiot"* in action playing midi songs, midi tracks and used in live coding with partial midi tracks.