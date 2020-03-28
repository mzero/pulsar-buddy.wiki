_This manual documents version 103 of the software._

# Connections

## Power

The unit always requires the 12V supply to work. Unlike many similar Arduino units, this one will not power via USB.

The 12V supply is a standard 5.5x2.1mm barrel jack, center positive (+). It draws 60mA, max. You can use and compatible wall converter, or a "Y" cable to split power off another device that is is 12V, center +.

## Ground

Since the control connections are all single wire, the unit must share signal ground with the other synth. If you are using a "Y" power splitter so that the unit and the synth share a power supply - you should be good. Otherwise, use the black banana jack to connect the unit's ground to some ground connection on the synth.

## Signals

All signals are presented as both pins for alligator clips, or banana jacks. You can use both at the same time if you want. The connections are all protected against mis-plugging so long as things stay in the ±15V range.

The two pins on the short short edge, and the two red banana jacks on the back are inputs. They are labeled "C" clock and "O" other.

The other four pins and jacks are the outputs. They are labeled "T" tuplet, "B" beat, "M" measure, and "S" sequence.

## LEDs

The four LEDs correspond to the four outputs. If you don't like blinking lights, you can remove the jumper labeled "LED Power" (near the ground jack).

# User Interface

## Main Display

[[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/normal.png]]

The four sections of the display are:

* **Sync:** shows current BPM or synchronization status
* **Sequence:** number measures and meter of the sequence
* **Tuplet:** tuplet ratio and note value
* **Memory:** four memory slots

## The Knob

Turning the knob left and right will select a field of the display. Clicking the knob then lets you change the value by turning. Click again to set the value.  If you just pause, it'll all timeout and deselect.

Some operations require a "long" click - press for about 1.5 seconds, the display will change to let you know it was long enough, then let up. Now you can adjust a secondary parameter for the field.

## Screen

To protect the OLED screen, the brightness dims a bit after a few seconds of inactivity. After about 15 min. of inactivity, a screen saver will will start, which keeps most of the display off. Just turn the knob to restore the display.

# Sync

Pulsar Buddy syncs to the clock signal on the "C" input.  You need to set what that clock represents. To do this, you turn the knob to highlight the sync field, and long-click:

[[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/select-bpm.png]]

Now you can use the knob to pick a sync value:
  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-1-4.png]] - quarter notes
  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-1-8.png]] - eighth notes
  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-1-16.png]] - sixteenth notes
  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-1-32.png]] - thirty-second notes

When using this with the Pulsar-23, these correspond to the Pulsar-23's pins labeled "4", "8", "16", and "CLK" respectively. Using "CLK" means the Pulsar Buddy will respond to clock changes a little faster, but the rest of the Pulsar-23's clock dividers will be out of sync. Using "4" means that the "16", "8", and "4" clock divider pins will be in sync w/the Pulsar Buddy.

## DIN Sync

Puslar Buddy also supports [DIN sync](https://en.wikipedia.org/wiki/DIN_sync). Besure to connect ground on the DIN connector (pin 2 or the shield) to the unit's ground, and the clock (pin 3) to "C".

Then long-click on the sync field, and choose:

  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-din-24.png]] - DIN 24
  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-din-48.png]] - DIN 48

## Internal Sync

The unit can also ignore "C" and generate it's own BPM. Choose:

  * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/sync-metronome.png]] - Internal sync

When internally sync'd, scrolling to the Sync field, and clicking just once allows you to then change the BPM by twisting the knob.

## Sync Status

If everything is sync'd and good, the Sync field shows the current BPM. When the BPM is not a perfect integer, it is annoying to see the occasional jump in the BPM on screen, so **the value displayed is filtered to be stable**. The internal clock tracker is following the sync signal more tightly.

If sync isn't happening, you'll see one of values in the Sync field:

 * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/idle.png]] **Stopped:** The incoming clock seems to have stopped entirely.

 * [[https://github.com/mzero/pulsar-buddy/blob/master/wiki-images/screenshots/confused.png]] **Confused:** The incoming clock is much faster or slower than makes sense for the Sync type. Like getting 100 clock per second when the Sync is supposed to be eight notes. That would be 3,000BPM - which isn't likely!


