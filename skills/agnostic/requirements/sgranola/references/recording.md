# Recording

Load from Sgranola's Read step when a meeting recording is in scope. Turn it
into a **moment ledger**: the topic-relevant moments of the call, each pairing
what was shown with what was said at that time. The ledger is evidence for
Read and the source inquiry; the frames stay scratch.

## Scope and resources

The topic bounds the pass: keep moments about the subject the user names (the
product, flow, or application under discussion) and mark the rest of the
timeline off-topic, one line per segment.

**Frame by frame** makes the pass _exhaustive_. When the user asks to go
frame by frame, or through every frame, every extracted frame is looked at,
and the salient ones are then extracted with their transcript window. The
topic decides which moments are salient; the look covers every frame.

Probe the file first (duration, streams, resolution) and discover the
decoding, image-viewing, and speech-to-text tools the host actually has.
Decoding a long recording is CPU- and disk-heavy: apply the machine's resource
guidance before starting, run decoders at low priority, and keep frames
downscaled (about 1280px wide, JPEG).

Work in one scratch directory outside any project checkout, named for the run.
Remove it when the run's answer or proposal is complete. When the pass is
exhaustive or the user asks to keep frames, keep only the salient frames
together with a `moments.md` holding their ledger rows, and report the paths.

## Time base

Every moment needs a timestamp on the recording's clock. Use the best
available base, in order:

1. a transcript with per-utterance offsets from the recording itself (Teams
   and Zoom transcripts list speaker and `m:ss` for each turn);
2. a transcript with clock times, converted with the recording's start time;
3. segment timestamps from local speech-to-text on the extracted audio;
4. visual matching against timed screenshots or notes. Granola screenshot
   offsets count from its first screenshot: fix the offset with one frame
   visible in both.

Record the base and offset each moment uses. A position estimated from text
proportion is `inferred`.

## Candidates

Extract candidates by scene change on a reduced stream, plus a periodic floor
so a long static screen under discussion still gets anchors. Screen shares
change little between views, and a typical scene threshold misses them:
start low and tune on the frame count. For example, with ffmpeg:

```sh
ffmpeg -i "$REC" -an \
  -vf "fps=2,select='gt(scene,0.012)+not(mod(n,60))',scale=1280:-2,showinfo" \
  -vsync vfr -q:v 3 "$SCRATCH/f_%04d.jpg" 2> "$SCRATCH/showinfo.log"
```

`showinfo` logs each frame's `pts_time`; keep that mapping. Drop
near-duplicates.

In an exhaustive pass, tighten the floor to one frame every 5 seconds
(`not(mod(n,10))` at `fps=2`) and drop only frames a duplicate filter such as
`mpdecimate` reports as unchanged. The extracted set is the **look set**; its
count is the gate's denominator.

## Look

Keep a **look log**: the extracted frames in order, each marked _seen_ once
its image has been opened in this run, either at full size or as a tile of a
contact sheet whose tiles are large enough to read its text (about 2×2 at
960px per tile). A frame whose text its tile cannot resolve counts as seen
only at full size. An off-topic or static mark cites the seen frames it rests
on; looking at the frames is the only evidence for it, ahead of any Granola
description or transcript.

- **Triage pass:** see every contact sheet, then open at full size every
  on-topic frame showing readable text, values, settings, or a state change.
- **Exhaustive pass:** see every frame of the look set, then open at full size
  every frame showing readable text, values, settings, or a state change.

For a long recording, split the timeline into contiguous segments and give
each to a subagent when the host offers one; each returns its ledger rows and
its segment's look log.

For each candidate, read what the screen shows (product, screen, visible
fields, values, rules, states, the action under way) and the transcript
window around it. A moment is salient when it carries a requirement, rule,
example, demonstrated behavior of a reference product, decision, rejection,
open question, or a visible detail the speech leaves implicit.

## Moment ledger

One row per kept moment:

- `recording@mm:ss–mm:ss` and the frame file;
- **shown:** on-screen content, with exact visible values;
- **said:** the verbatim transcript window for the moment, with speakers and
  offsets, trimmed only to the topic, or `no speech`;
- **claim:** what the moment establishes, typed as requirement, rule,
  example, decision, rejection, or question;
- **evidence:** stated, shown, or inferred, and its time base.

Shown-only and inferred claims become questions for the source inquiry.

The pass is complete when every timeline segment is covered by a kept moment
or marked off-topic or static on seen frames, and every kept moment has its
frame, its transcript window or an explicit `no transcript` gap, and its time
base. An exhaustive pass is complete only when the look log reads
seen = extracted; until then, the next step is opening the unseen frames.

## Hand-off

Pass the ledger, the look log count, and the scratch path to Deepen's brief.
Carry `recording@mm:ss` anchors into the answer or proposal, so a later
brainstorm or grilling starts from the moments.

The recording enters the run's coverage ledger as one row per timeline
segment, each with its status: seen, read at full size, or off-topic/static on
cited seen frames. A segment with unseen frames is an open row. State the
recording's coverage as the look log count (`seen/extracted`); a claim about
the whole recording stands only when every segment row is closed.
