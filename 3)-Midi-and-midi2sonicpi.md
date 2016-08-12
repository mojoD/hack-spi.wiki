## Midi Background

The Musical Instrument Digital Interface (MIDI) is a standard and format to record and play music using synthesizers.  A midi file contains messages that convey the note/pitch to play, when to play it, how long to play it and the velocity to play it at (i.e. how hard a piano key was hit, or string was plucked).  It also contains control parameters for which instrument to play, the volume, vibrato, reverb, chorus, etc.  A midi file is organized into tracks which contain a part of the song.  When a musician records a midi song they do not record the audio of the song, but, rather they record all the events and control parameters that can be sent to synthesizers to actually render the audio.  It is closer to a music score than it is an audio recording.  

Sequencers are software programs that read the midi file tracks and send the commands to synthesizers to play the audio.  They often have a mixer that is used to control the various midi tracks in terms of things like what instrument to use, the effect levels (i.e. reverb, chorus, vibrato) and the volume.  Synthesizers were once all separate pieces of electronic hardware.  But as computers got faster software was able to recreate the electronic circuitry of the hardware synthesizers and render the audio sounds of the instrument accurately just using your computer.  Far cheaper and easier than having separate hardware.  Sonic Pi uses a software synthesizer named SuperCollider to generate it's audio.  

The Midiot when using midi is in essence a Sequencer.  It plays the midi track/song and has basic mixer functions that are implemented as part of the instrument command.  You can also utilize the instrument command in Sonic Pi to directly play notes and not use midi events and controllers as input.  See section 2, Using Midiot in Sonic Pi, for more information on using the instrument command.

## Translating a Midi File for Sonic Pi using midi2sonicpi.rb

You run the midi2sonicpi.rb program as follows:

midi2sonicpi.rb georgia.mid georgia

format: program name, name of the midi file to convert, folder where you want files generated to

If you look at a midi file with a text editor, you will see that it is in an encoded file that makes little sense when you look at it.  The midi2sonicpi.rb ruby program was written to read the encoded midi file and create files that can be used by Sonic Pi.  There are different standards or types of midi files, Type 0, Type 1 and Type 2.  This program handles only Type 1 files which is okay because 99%+ of midi files you find are Type 1.  

When you run this program it creates a midiloop (.mloop) file and a small ruby program for each Midi Track from the midi file you are converting.  The midiloop file (.mloop) file is a human readable file that is used by the readMidiLoop command in Sonic Pi and contains Controller information like midi instrument to use, volume, reverb, chorus and vibrato and the note event information for note to play, duration to play it, when to play it and what velocity to play it.  The following is an excerpt of a midiloop file that was created by midi2sonicpi.rb:

```
*** track name "PIANO"
instrument name ""
2125 events
Instrument Changes
0,0,000,000,     Acoustic Grand Piano
Controller Changes
0,0,Volume,115
0,22,Chorus Depth,75
0,0,Pan,80
Notes
0,0,0,144,1,69,1
0,1920,1920,144,528,69,120
0,1920,0,144,956,53,120
0,1920,0,144,956,60,120
0,1920,0,144,956,65,120
0,1920,0,144,956,57,120
0,2400,480,144,232,72,120
0,2640,240,144,252,69,120
0,2880,240,144,472,74,120
0,2880,0,144,956,52,120
0,2880,0,144,956,55,120
0,2880,0,144,956,60,120
0,2880,0,144,956,64,120
0,3360,480,144,240,72,120
0,3600,240,144,240,69,120
0,3840,240,144,468,65,120
0,3840,0,144,956,53,120
0,3840,0,144,956,57,120
0,3840,0,144,956,50,120
0,3840,0,144,956,60,120
0,3840,0,144,952,62,120
0,4320,480,144,244,67,120
0,4560,240,144,232,62,120
0,4800,240,144,884,65,120
```

How to read the comma delimited midiloop file:

```
**Instrument Changes**
0,0,000,000,     Acoustic Grand Piano
```

format: midi channel, tick to send the instrument change message, Midi Bank Number, Midi Patch Number, Instrument Name

```
**Controller Changes**
0,0,Volume,115
0,22,Chorus Depth,75
0,0,Pan,80
```

format: midi channel, tick to send the controller change message, Effect, Effect Level

```
**Notes**
0,0,0,144,1,69,1
0,1920,1920,144,528,69,120
0,1920,0,144,956,53,120
0,1920,0,144,956,60,120
0,1920,0,144,956,65,120
0,1920,0,144,956,57,120
0,2400,480,144,232,72,120
0,2640,240,144,252,69,120
0,2880,240,144,472,74,120
```

format: midi channel, tick position in song, ticks since last note, not used, note duration, note pitch, note velocity

This information is stored in a midiArray which is accessed when you use the readMidiLoop command.  It is then passed to the instrument command which is the code that takes care of playing the song.  A deeper dive into how this is done is available in the technical details section of the Wiki.  In essence, the midiloop file uses the program change information to set the midi bank and patch for the instrument command, uses the controller information to send arguments to the SynthCollider software synthesizer for the synthdefs being used and finally loops through the notes information to play the notes and execute the corresponding sleep commands in Sonic Pi.

In addition to generating the note data to be played, ruby code is generated for each track that you use in Sonic Pi to play the corresponding midiloop data.  There is also a special file named AllTracks.rb that contains the ruby code to run the entire midi song in Sonic Pi.  Again, the details of what this looks like and how you use this ruby code is discussed in section 2, Using Midiot in Sonic Pi in this wiki.


