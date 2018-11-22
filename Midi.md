h1. Midi spec

http://www.gweep.net/~prefect/eng/reference/protocol/midispec.html

Used for midi parser implementation.

h1. Midi clock

https://www.facebook.com/groups/synthdiy/permalink/10155968457636313/

Gordon JC Pearce There's often a fudge, that BPM is often counted as if it was 4/4 regardless of the actual time signature.

One bar of 4/4 as you say at 120bpm would be two seconds, with four crotchet (or quarter) notes half a second apart. Quavers, or eighth notes, would be a quarter of a second apart and semiquavers would be an eighth of a second apart.

The smaller you want your steps, the faster your clock needs to be.

Now if you ever want to hook up to Roland DIN sync or MIDI clock sync (and you're going to want MIDI clock sync whether you think you do or not), you have a clock running at 24 pulses per crotchet note. For every beat in your bar of 4/4 you've got either 24 squarewave pulses or 24 MIDI messages (0xf8). So since this is kind of a standard, we may as well stick to it, yes?

Then that would mean that for every quaver - eight steps per bar - you'd play the first note, count 12 pulses, play the next, count 12 pulses, and so on. Want semiquavers? Play note, count 6, play note, count six. 32nd note? Three counts, but you're rarely going to need it. We can't really go smaller, though.

We can do some neat tricks, because the clock is divisible by twos and threes. Want triplet quavers? Three notes in the space of two? Two quavers would be 24 pulses, play a note, count eight, play a note, count eight, play a note, count eight, and you're onto the next beat.

What about shuffle? Well, normally you do that on semiquavers, think about that kind of housey tick-a tick-a tick-a hihat pattern. Play note, count five, play note, count 7 and you've got 58% shuffle because 7 counts (the "late" side) divided by 12 counts overall is 0.58(ish). 4 and 8 would give you 66% shuffle. The famous Linn drum machine used 48ppcn internally so it could give you 54%, 58%, 62%, 66%, 71% and 75% shuffle.

You're going to need to throw a microcontroller of some sort at all that, but they're cheap and easy to use.

