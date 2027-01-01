# Three.js reconstruction from prompt images

Each prompt image is drafted and rewritten by the newest supported models through the competition witness, within the
cost limit, and every round is checked against the photo on renders. The object gets the tilt that goes with the height
the photo was taken from, or the one whose renders look most like the photo.

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The modules are written by `miner404/`,
which keeps its plans in `miner404/versions.py`; its sources are in the credits.

## What runs for one image

- The draft is written from the photo alone by gpt-6.3-astra at high effort, with a note on the underside the photo
  implies. gpt-6.2-sol at medium effort then lists up to six weaknesses of the draft against the photo, and the first
  round gets that list. When the draft call is recorded as failed twice, the photo goes through our longer schedule
  instead: a gpt-6.2-sol draft at high effort, then up to 14 rounds and two tail rounds.
- A 1328 x 1328 photo and a photo of any other size go on differently from here (`one2t` and `lpkct` in `ABOVE_PLANS`).
- A 1328 x 1328 photo gets one line of two rounds on gpt-6.2-sol at high effort that edit the module by numbered lines.
  The rounds have no notes of ours and fix what they find themselves. Every round keeps its result only if a check by
  gpt-6.1-terra at medium effort on front views does not rate it worse. A round is skipped when two late edits at high
  effort would no longer fit after it.
- Then come two late edits by gpt-6.3-astra at high effort by numbered lines, one on top of the other (`run_again` in
  `miner404/pipeline.py`). Each of them adds or sharpens small visible details, and corrects a shape, a proportion, the
  pose or a colour that is plainly off. The cap of the first leaves room for the second. Our comparer, described below,
  rates the module and the first edit on the four front views of 1024 pixels. The second edit starts from the first one's
  result, or from the module before it when the comparer puts that result more than 0.25 lower. It goes on when it is
  rated above the first one's result or, when it started from the module before, not more than 0.25 below that; otherwise
  the version it started from does. No model call is spent on these choices.
- The late edits are asked for in their own way (`plain_edit`, `view_marks` and `JUDGE_HABIT` in `miner404/prompts.py`).
  They get short instructions in place of the long ones of the rounds, and are asked for the edits at once, without a
  list of differences first and with compact new code. The four close-ups of the module are drawn on white. The request gives the
  comparer's mark of each of the four views, names the weakest and the strongest one and asks to begin with the weakest;
  it also says which faults cost the most in duels before our local copy of the judge. For photos of 1,328 pixels the second
  request adds how to look for what is left to correct (`LOOK_AGAIN` in `miner404/prompts.py`). The photo is shown once more at
  the end of the request, as a JPEG. The text verbosity of these calls is set to high.
- For photos of other sizes two separate lines start from the draft, two rounds in the first and one in the second. The
  first line follows our notes: materials and shape first, then what usually costs most in a comparison. The second line
  has no notes. Their rounds are checked the same way. gpt-6.1-terra at medium effort then compares the two finished
  lines with the photo on the four front views, every view in both orders, and the better line goes on. Credits for these
  questions are held back before each round.
- Their late edits are two as well, asked for, stacked and chosen the same way: gpt-6.3-astra at high effort, or at
  medium effort when a high one does not fit, adds or sharpens small visible details that are left out or simplified, the
  most visible one first, by numbered lines. When neither gives a module, one edit of the same kind goes to gpt-6.2-sol at
  high effort. An edit cut off by its cap keeps the blocks it finished. The credits for the first edit and for the camera
  question below are set aside first: the second line starts, and goes on, only while they still fit. A line whose rounds
  were all turned down is not chosen over one that moved on.
- The late edits also see the photo from close up: right after the photo come nine overlapping parts of the object, three
  by three, cut out of it and enlarged to 1024 pixels (`object_ninths` in `miner404/images.py`), and the edit is told to
  read the small details from them. They, and the photo at the end, are left out when a high effort edit fits only without
  them.
- The other plans in `ABOVE_PLANS` are kept for comparison: `kuh` runs one line, one short gpt-6.3-astra edit and then up
  to six different last changes of the same module, and picks among them.
- A helper library (`miner404/factory.js`) is placed in front of every module; the writer is told how to call it for
  materials with procedural surfaces, rounded and turned parts, tubes, repeated parts and seams. The library has a
  built-in 5x8 pixel font: when the photo's text read finds text, the writer is told to draw each item with that font
  (other scripts by hand) on the part that carries it.
- The first text read also says whether the main object is soft or organic (plush toys, fabric, cushions, food, plants,
  animals). For such an object the helper library and its description are left out for the whole chain, and the
  writer builds every part, its text included, in plain THREE code.
- While the module is built, the wrapper tilts an object less than half as high as it is wide 15 degrees toward the
  cameras (30 degrees when it is under a fifth as high), and a very flat piece that the photo shows face-on is built
  standing on its edge. When the rounds end, a low object gets 15, 22 or 30 degrees by how well its level front outline
  matches the photo (`miner404/angle.py`), and a mid-height object seen clearly from above in the photo gets 15 to 30
  degrees (`miner404/tiltpick.py`).
- One gpt-6.2-sol call at high effort reads off a 1328 x 1328 photo by how many degrees the camera stands above the
  object, from the ellipses of round rims and the foreshortening of flat tops (`miner404/camera.py`). The module, stood
  level and measured from the front and the side, gets the tilt that goes with that height: an object less than half as
  high as it is wide the angle of the camera, out of 15, 22, 30 and 38; one up to 0.65 as high 8 degrees less,
  out of 8, 15 and 22.
- For a taller object two more calls of the same model compare the photo with renders of the module itself: one sheet
  walks the camera around it and gives the side the photo shows, the next raises the camera on that side and gives the
  height. The tilt is the mean of the two heights less 9 degrees: none when that is under 3, 38 at most. When these two
  calls do not fit beside the last edit or give no readable answer, it is 8 degrees when the camera is above 12
  degrees, 15 when it is above 19.5 and none otherwise.
  All these questions come before the last edit, so that edit compares the photo with the module as it ships.
- Pieces less than a quarter as deep as they are wide, photos without a readable answer and all other photos go by renders:
  the finished module is rendered from four fixed front cameras at a few angles: a low object at its
  own angle and every higher one of 15, 22 or 30 degrees, a tall object that is not long and thin at 0 or 8 degrees.
  For a 1328 x 1328 photo, a mid-height object that still stands level gets 15 degrees without this pick.
  One gpt-6.2-sol call at high effort marks every view against the photo, and the angle with the lowest total ships
  (`miner404/lean.py`). A mid-height object keeps its angle. That call runs only on credits the rounds left unused.
  Tilting changes only the pose in the unit cube: shape, parts and materials stay the same, and the module is centered
  and scaled uniformly afterwards.
- For photos of other sizes that angle is one sign of four when the object is tall. The module is rendered level and with
  4, 8 and 12 degrees, and a fixed sum of a few numbers picks one of the four: how much closer the views come to the photo
  in plain measures, the view that comes closer least, the angle gpt-6.2-sol chose, and the height of the camera that one
  more gpt-6.2-sol call reads off the photo. The measures are in `miner404/likeness.py`: height and width in the frame,
  fine and coarse edges, overlap of the outlines, the layout and the directions of lines, tones and the shares of colours.
  Every other object keeps the angle it had.
- The last step makes short passes over the finished module and picks among our own versions of it. gpt-6-luna at
  extra-high effort gets the module, its four front close-ups next to the photo and its grid, and rewrites whole blocks
  by numbered lines. Eight such passes are planned, all from the same finished module (`_mixed_passes` in
  `miner404/versions.py`). Three are asked for as in the rounds: two on materials and one that names and corrects what a
  strict evaluator would object to in each close-up. Five are asked for like the late edits, with short instructions,
  the comparer's marks of the four views and close-ups on white: small visible details, the plain round, the strict
  evaluator, and materials and the strict evaluator once more with the nine enlarged parts of the photo. At most eight
  passes run at the same time. A pass is sent only
  while its worst case at its full output cap fits the credits and calls left, so an expensive photo gets fewer passes or
  none. Its reply is read leniently (`miner404/lenient.py`): a block goes where the text it
  quotes stands, within ten lines of the number it names; a block whose place is unclear, that leaves brackets open or
  declares a name twice is dropped. When the edited module does not run, up to three more tries leave out one block
  each, the longest first.
- A small comparer (`miner404/picker.py`, weights in `miner404/weights`) looks at the photo and at the four front views
  of a version, brought to 512 pixels each, and returns one number. It is a set of three vision networks of our own.
  They start from DINOv2 ViT-B/14; they were taught to predict the visual features of the open model GLM-4.6V-Flash on
  photos and renders, and then the results of duels: the published ones of past rounds and those of a local copy of the
  judge. No weights or code of GLM are included. The late edits are judged by the mean of the
  three. Among the short passes the first network rates every version, and the mean of the three decides among the four
  versions it puts highest. A pass replaces the module only when the mean is higher by more than 0.1 and the pass meets
  the check of drawing cost that every module meets; the best such pass ships. The module that is left is then tried at
  other tilts (`miner404/chooser.py`). When it leans already, or gets its tilt from its height while it is built, it is
  tried at 4, 8 and 12 degrees less and more and at 16 degrees less than it has, between -12 and 42 degrees, and at 16 and
  20 degrees more when 12 more is rated highest; the tilt with the highest mean of the three networks ships, its own
  tilt included. When it stands upright, it is tried at 4, 8 and 12 degrees, and another tilt is taken only when its
  number is higher by a margin that grows with the square of the change; if one is, the first rule goes on from there.
  This changes only the pose of the finished module: it is still centered and scaled uniformly, and every preview shows
  exactly the module as it would ship. The comparer runs on the CPU, offline, in
  single precision. When a difference lies within 0.0001 of the margin it has to pass and the choice depends on it, both
  versions are rated again in double precision, each of them once, and that decides, so a replay takes the same decision
  on any machine. The arithmetic spent on one image is limited (`WORK_LIMIT` in `miner404/picker.py`) and counted from
  the size of the object on the photo and in the views, never from the clock. The late edits are always rated; a very
  large object gets fewer tilts and then fewer short passes. At most four images are rated at the same time in one
  process. A failed rating is never skipped: it raises, and the image is run again.
- A module that runs but shows nothing from any camera counts as broken and goes to the repair call.
- When the photo's outline cannot be cut cleanly (polished metal, glass, white parts), rounds 3-5 start with the parts:
  every distinct part the photo shows is added, moved or reshaped before any other change.

### Failed calls in `miner404/`

- Every call that is not on gpt-6.1-sol, and every call at max effort, has a spare: the same request on gpt-6.1-sol
  (at xhigh instead of max). When the witness records such a call as failed (a provider error, an unusable reply, or a
  capture that failed), the spare is sent in its place. A failed capture of such a call is first sent once more (at
  most once per image) before its spare.
- A structured call (a check or a text read) is sent again after waits of 5, 10, 15 and 20 seconds when it meets an
  overload or an HTTP 5xx error. When such a call on gpt-6.2-sol is still recorded as failed, its spare decides and
  every later gpt-6.2-sol call of the image goes to gpt-6.1-sol instead.
- Every call planned on gpt-6.2-astra goes out on gpt-6.3-astra at the same effort and output cap. A gpt-6.3-astra call's spare is the same request on gpt-6.2-astra, whose own spare is on
  gpt-6.1-sol. The gpt-6.3-astra draft has no spare: when it is recorded as failed twice, the draft goes out on gpt-6.2-sol at high effort
  and round 1 is no longer left out. After two later gpt-6.3-astra calls of an image are recorded as failed, every later
  astra call of that image goes to gpt-6.2-astra.
- gpt-6.3-astra reasons at high effort where gpt-6.2-astra did not, so every gpt-6.3-astra call below xhigh effort
  gets its own output cap: 30,000 tokens for a draft or the round-1 rewrite, 1.15 times the module plus 6,500 tokens for
  a later rewrite (at least 18,000), 0.75 times the module plus 6,500 tokens for an edit (at least 14,000), never above
  30,000. Such a call is sent with its full cap or not at all. An edit by numbered lines gets 22,000 tokens at high
  effort and 11,000 at medium, and less, down to 11,500 and 6,000, when the credits left do not cover more. When the gpt-6.2-astra
  spare of a failed gpt-6.3-astra call no longer fits the limit, the gpt-6.1-sol spare goes out in its place.
- A spare of a call admitted at its exact price is admitted the same way.
- A preview the renderer does not save is treated as a time-out at most four times per image; the fifth ends the rounds
  and the latest module that rendered ships, unless it stretches its whole object.

## Budget

`miner404/pricing.json` holds the published price table, 3,000,000 credits and 60 calls per image. Every call is sent only if its worst case at its full output cap, with what the image has spent and holds for calls
in flight, stays under the limit (`miner404/budget.py`).

## Live run

```sh
uv venv --python 3.13 .venv-live
uv pip install --python .venv-live/bin/python -r requirements.txt
git clone --branch miner-runtime-v0.1.5 --depth 1 https://github.com/404-Repo/404-gen-subnet.git ../404-sdk
```

Create `witness.json` next to `main.py`, with `witness_url` set to `https://witness.subnet404.xyz` and
`proof_parameters` set to the absolute path of `404-sdk/witness-server/verifier/params`. Then:

```sh
.venv-live/bin/python main.py --prompts prompts.txt --seed PUBLISHED_SEED --wallet-name NAME --wallet-hotkey HOTKEY
```

## Credits

This submission is the public round-14 submission [bujhmml/forge3d-r14a-1](https://github.com/bujhmml/forge3d-r14a-1) at
e347cc28, the winner of that round, taken as published, with these changes of ours:

- Both late edits are the same edit, the second on top of the first; the comparer decides after each of them what goes on
  (`run_again` in `miner404/pipeline.py`, `_asked_twice` in `miner404/versions.py`).
- The late edits are asked for differently: short instructions, no list first, the comparer's marks of the four views,
  what costs the most before the judge, nine enlarged parts of the photo, the photo once more at the end, close-ups on
  white (`plain_edit`, `view_marks`, `JUDGE_HABIT`, `LOOK_AGAIN` and `EDIT_INSTRUCTIONS` in `miner404/prompts.py`).
- All short passes of the last step go to gpt-6-luna, five of the eight are asked for like the late edits (`_mixed_passes`
  in `miner404/versions.py`), and no credits are held back for them.
- The three networks of the comparer were trained further by us, 14 to 16 minutes each on one graphics card: on the published
  duels of round 14 and on duels that we ran before a local copy of the judge on photos of round 14, between the winner's
  modules and those of other entries, other tilts of finished modules and our own versions from all steps. They return a
  mark for a picture and hold no module, no text and no answer for any photo. 32 photos of a round come back in the next
  one, so they may have seen up to 32 photos of round 15 before.
- The second line of photos of other sizes has one round instead of two (`_short_second_line`).
- The last tilt step tries less tilt as well as more, by the mean of all three networks (`best_tilt` in
  `miner404/chooser.py`).

The rest of this section says where the parts of that submission come from, as its authors list them.

Its pipeline is the public round-12 submission
[yzhang-master/sn17-miner-r12a](https://github.com/yzhang-master/sn17-miner-r12a) at b81e626, taken as published:
the plan, the draft review, the helper library, the checks, the budget lines and the tilt while building are its work.
It derives from bottleneck-earbud/wheatear-tarn-knowe (MIT License, see `NOTICE.md`).

The library's font and lettering calls, and the lettering lines added to the photo's text, are taken from the public
round-12 submission [admiral223/Cruiser](https://github.com/admiral223/Cruiser) at f578d40, whose library file is copied
as published.

The tilt pick at the end (`miner404/lean.py`) is taken from the public round-12 submission
[taohunter251/nightingale-ness-scar](https://github.com/taohunter251/nightingale-ness-scar) at acc53e6; its angle call's
request is reworded, mid-height objects keep their angle, low objects are offered only their own and higher angles and
tall objects 0 or 8 degrees.

The spare calls on gpt-6.1-sol, the lost-model switch and shipping the latest rendered module after the fifth preview
give-up follow its authors' own round-10 to round-13 submissions.

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).

The gpt-6.2-astra edit of round 12 is switched on as in the public round-11 submission
[every523Thing/sorrel27](https://github.com/every523Thing/sorrel27) at 2a21851.

The parts-first line of rounds 3-5 is taken from the public round-12 submission
[taohunter251/nightingale-ness-scar](https://github.com/taohunter251/nightingale-ness-scar) at acc53e6.

The parts step of the last rounds, the late edits by parts on gpt-6.3-astra, the edits by numbered lines and the rescue
of an edit that breaks the module are taken from the public round-13 submission
[Olauge-Secret/knot-gill-scar](https://github.com/Olauge-Secret/knot-gill-scar) at 00b9214.

The check of the time a module needs to build its geometry (`miner404/geocost.py`), the step back to a lighter earlier module
and counting a texture that is built once only once come from the same submission.

Keeping an unfinished edit only when both close-up comparisons are at least as good and one is better is taken from the
public round-13 submission [bottleneck-earbud/sedgewarbler-tarn-wick](https://github.com/bottleneck-earbud/sedgewarbler-tarn-wick)
at 97dbca8; spending the late edits up to the hard limit is taken from
[bottleneck-earbud/plover-gill-brae](https://github.com/bottleneck-earbud/plover-gill-brae) at 44dc44e; the smallest reply
a full rewrite may be sent with is taken from [admiral223/Corvette-r13-v2](https://github.com/admiral223/Corvette-r13-v2)
at 92c71a8.

The late edits by small visible details, the "checked work" line of the round on maximum effort and the return to the
rest of the full schedule when not even the first late edit fits are taken from the public round-13 submission
[Olauge-Secret/redpoll-wath-scar](https://github.com/Olauge-Secret/redpoll-wath-scar) at 997840b.

The comparer starts from the public DINOv2 weights by Meta AI (Apache License 2.0, see `NOTICE.md`). We taught it to
predict the visual features of the open model GLM-4.6V-Flash by Z.ai (MIT License) and then trained it on the published
duels of earlier rounds and on duels that we ran with that same open judge model between close versions of one module:
other tilts, later edits, parts taken back or damaged. What we added to the training is described in the first list above.
