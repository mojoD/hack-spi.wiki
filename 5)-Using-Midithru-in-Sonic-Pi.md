# Using Midithru

Midithru allows you to use a midi controller (usually a keyboard) to play music using the synths, samples and soundfonts of Sonic Pi.  You can now jam along with your Sonic Pi composition.  

The midithru functionality has two major pieces to it.  A client and a server.  The server connects to the midi device and gathers the information of which note on the keyboard was pressed and sends it via UDP.  In addition to a note being played, information from the midi controller in terms of buttons pushed, dials changed, etc are also sent.  The server sends all this type of midi data, but, in release 1 the client only acts on the notes being sent via the keyboard.  The server again gets this information, connects to UDP and sends it to a UDP socket.

The second part of midithru is the client piece that is running in Sonic Pi.  This client portion is listening to the UDP socket that the Server is sending data on.  It receives the information on the note that was played and then issues standard Sonic Pi commands to play synths, samples or the new soundfont instruments.  Again the button pushes or dial changes from the midi controller is not yet implemented as of Release 1.  

This client program in Sonic Pi is launched by typing in the new Sonic Pi command "midithru".  The new midithru command is an Sonic Pi extension that is enabled via the init.rb code that is run by Sonic Pi when it starts.  The midithru command passes the synth, sample or soundfont instrument to use when playing the note being sent from the midi device.

Selecting a synth:

```ruby
midithru("use_synth :dsaw, amp: 3.5, pan: 0.0, transpose: 0")

```     

Selecting a soundfont instrument:
```ruby
midithru("instrument gmBank: '000', gmPatch: '000', gmPathDir: '/Users/Michael Sutton/Midiloop/default/', bpm: 90, amp: 0.9, release: 0.3, transpose: 0")
```

The midithru command should be the first commmand at the top of the buffer window to work correctly.  It is activated by pressing run to start the Sonic Pi session.  Now you can play along with your Sonic Pi composition that is playing using your midi keyboard.