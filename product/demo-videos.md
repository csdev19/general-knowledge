# Demo videos with Remotion: what to keep, what to regenerate

_How to make a product demo video from code, which files must be stored, and where the rendered
video lives. Written after the first one, so treat it as a starting point._

**Status:** proven on one product (a developer-tool demo, 2026-12). Refine it after a second video.

## The rule

> **Keep the inputs. Regenerate the outputs.**

A Remotion video is a function of its source: the same code, the same dependency versions and the
same assets render the same frames. So the rendered file is a derived artifact, like a build, and it
does not need its own storage.

| Piece                                       | Reproducible from code?                            | Where it lives                                         |
| ------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------ |
| Scenes, timing, copy (the Remotion project) | It is the code                                     | Git, in the repository that owns the demo              |
| Fonts, images, logos used by the scenes     | No, they are inputs                                | Git, inside the project, never loaded from the network |
| Generated audio (music, voice)              | **No**: a model gives a different result every run | Git as an asset, plus a note of the prompt and tool    |
| Rendered video (1080p, 4K)                  | Yes                                                | Not stored. Regenerate when needed                     |
| The upload on a video platform              | Not applicable                                     | The platform. It is distribution, not storage          |

The audio is the one place where "regenerate" fails. Store the file that was chosen. The prompt
next to it only lets someone make a similar one later; it will not give back the same track.

## Make the render repeatable

- Pin the Remotion version and every dependency the scenes import.
- Load nothing from the network at render time: fonts, images and data live in the project.
- No `Math.random()` and no `Date.now()` in a scene. If something needs randomness, use Remotion's
  seeded `random(seed)`.
- Record the render command and the output sizes in the project README, so the 1080p and 4K
  renders are one command each.

## Sizes and platforms

Render once per destination instead of converting. A 1080p file suits a social post that
recompresses it anyway; a 4K file suits a video platform and a landing page. The 4K file is the
heavy one, which is another reason to regenerate it rather than keep it.

## When to store the rendered file anyway

Reopen the "do not store" choice when one of these becomes true:

- Rendering takes long enough to block a release (more than a few minutes), or needs a machine
  other people do not have.
- There are more than about ten videos, or one is embedded in a site that must not depend on a
  third party.
- A video shows data that cannot be regenerated (a real session, a customer's repository).

Then pick by audience, not by habit:

1. **Release asset of the owning repository**: free, up to 2 GB per file, tied to a tag. Public
   videos only.
2. **Object storage with no egress fee** (for example an R2 bucket): when the video is embedded in
   a site. Costs an extra piece to maintain.
3. **Personal cloud drive**: acceptable as a second copy, bad as the only one, because the link
   is tied to one account.

Never commit a rendered video to git or to Git LFS. It inflates the history for good, and
deleting it later does not remove it from a public repository.

## Generating the audio

Music makes a demo more enjoyable to watch, and it does not need to be good to help. Aim for
"entertaining", not "composed".

1. Generate with a model, from the command line or a tool, keeping the exact prompt.
2. Listen to it against the picture, not alone. The track only has to fit the pacing of the scenes.
3. Save the chosen file in the project's assets folder and commit it. A 30 to 60 second WAV is a
   few MB; convert to MP3 or AAC if size starts to matter.
4. Next to it, write a three-line note: tool and model, the prompt, the date.

_Not written yet: a prompt that worked well. The first track was generated outside this repository
and its prompt was not recorded here. Add the prompt and the tool the next time a track is made._

## Measured example

First demo of a developer tool, 2026-12: one Remotion project, rendered at 1080p for a social post
and at 4K for a video platform. The 4K file was weighty enough that the 1080p one had been made
first. The generated music was a 9 MB WAV. Decision: store no renders, keep the project and the
WAV in git, and publish on the video platform for distribution.

## Related

- [product-marketing-playbook.md](./product-marketing-playbook.md): what the demo should prove.
- [explanatory-animations.md](../design/explanatory-animations.md): the minimal-first process for
  the story the video tells.
