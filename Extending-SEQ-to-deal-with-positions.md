# Background

The sequencer currently lets you make a series of pulses, optionally waiting for a bit_bus value for each pulse. This can be used for a tomography scan with position based rotation and time based pulses within it like this:

  +----------+       +-----------+      +---------------+     +-----------+
  |       val+-------+trig    out+------+inpa       outa+-----+val        |
  |          |       | start=0   |      | repeats=6     |     |           |
  |          |       | width=1   |      | wait for inpa |     |           |
  |          |       | step=180  |      | 360 1ms pulses|     |           |
  |          |       | num=6     |      |     on outa   |     |           |
  +----------+       +-----------+      +---------------+     +-----------+
     INENC1              PCOMP                SEQ                 TTLOUT1

A grid scan can be accomplished with a second output of SEQ being used to gate the enable of PCOMP, and a snake scan can be accomplished with 2 PCOMP blocks or-ed together.

However, there is no way to do variable length rows

# Proposal

Add position inputs to sequencer


# Progress
- Discussed on 01/09/2017