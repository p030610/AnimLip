# Demonstrations

These selected clips are qualitative research examples that make individual behaviors easier to inspect. The published demonstration videos use synthetic animation from the [TA2.0 Animation Dataset](https://huggingface.co/datasets/neosapience/TA2.0_animation_dataset); no real-person or game footage is included.

## SOFTCON showcase

The two clips below come from the [TA2.0 Animation Dataset](https://huggingface.co/datasets/neosapience/TA2.0_animation_dataset). Each edit covers frames 0–248 at 25 fps (9.96 s) and uses that clip's original embedded speech. See [TA2 audio credits](#provenance-and-attribution) for the original providers and licenses. The previews are a resized silent excerpt and a still, respectively.

| Video | Source and edit |
| --- | --- |
| [English E350 control](../assets/demos/ta2-e350-controls-en.mp4) | TA2 `clip_06131`, reference frame 0. E350 (epoch 350, update 506450) and the frozen renderer. The same seed-1701 motion is rendered with yaw offsets −10°, 0°, +10° or lip gains 0.65×, 1.00×, 1.45× relative to the TA2 base lip gain of 2. The lower row is a synchronized mouth crop. |
| [Korean model comparison](../assets/demos/ta2-model-comparison-ko.mp4) | TA2 `clip_06449`, original speech. From left to right: ground truth, released Ditto (on-screen label **AnimLip**), trained **E350**, VideoReTalking, LatentSync 1.5, MuseTalk 1.5. Both Ditto-family runs use reference frame 6. For this presentation edit the missing face boxes were interpolated for MuseTalk and VideoReTalking. This edit is separate from the benchmark success counts. |

The README includes the pipeline illustration (Figure 1) and three original-resolution still figures (Figures 2–4) extracted from the author's [submitted AJOU SOFTCON document](https://softcon.ajou.ac.kr/works/works?uid=2530). These figures retain their original labels and pixels; no new inference or metric evaluation was performed to add them.

| Still figure | Content and interpretation |
| --- | --- |
| [Motion controls](../assets/figures/motion-controls.jpg) | Figure 2. Mouth gain, head orientation and eye control. The saved character-render receipt identifies E350, source clip 04618, frame 45. The bottom Teeth Score 0/1 mouth close-ups are a separately supplied illustration, not a tooth edit of the character above. |
| [Style comparison](../assets/figures/style-comparison.jpg) | Figure 3. Selected GT/model outputs with red mouth-region boxes. Model names follow the original figure. It is a qualitative illustration, not a claim that every displayed AnimLip still has the same checkpoint provenance as the four current E350 demo videos. |
| [Speech across identities](../assets/figures/speech-identities.jpg) | Figure 4. One driving utterance and five character identities at selected sound positions. The left column is the audio-source video, not paired ground truth for each generated identity. |

The source speech/character examples follow the TA2 attribution below. The separate mouth close-ups are author-supplied presentation material, not a redistributed dataset.

## Character gallery archive

The README now plays four selected E350 English/Korean clips inline with predicted head motion and explicitly controlled eye blinking. See [the current settings, selection scope and source list](natural-motion-demos.md). The following 18 fixed-head comparisons remain available as the earlier gallery archive; their [mouth-timing selection notes](sample-selection.md) describe that earlier rendering only.

These 18 TA2.0 excerpts show the original video (left) and audio-driven MotionDiT epoch 350 (right). Each covers frames 0–248 at 25 fps with the original speech. The gallery edit removes the middle extracted-motion diagnostic panel of the pilot comparison and copies its AAC stream. Each silent thumbnail previews only the generated panel. See [TA2 source and speech credits](#provenance-and-attribution).

| Language | TA2 clip | TA2 reference ID | Comparison |
| --- | --- | --- | --- |
| English | `clip_07923` | `ref_06231` | [GT and E350](../assets/demos/gallery/e350-en-07923.mp4) |
| English | `clip_07461` | `ref_02390` | [GT and E350](../assets/demos/gallery/e350-en-07461.mp4) |
| English | `clip_10743` | `ref_03666` | [GT and E350](../assets/demos/gallery/e350-en-10743.mp4) |
| English | `clip_02289` | `ref_00352` | [GT and E350](../assets/demos/gallery/e350-en-02289.mp4) |
| English | `clip_02659` | `ref_06563` | [GT and E350](../assets/demos/gallery/e350-en-02659.mp4) |
| English | `clip_09323` | `ref_06026` | [GT and E350](../assets/demos/gallery/e350-en-09323.mp4) |
| English | `clip_05575` | `ref_01477` | [GT and E350](../assets/demos/gallery/e350-en-05575.mp4) |
| English | `clip_09516` | `ref_04369` | [GT and E350](../assets/demos/gallery/e350-en-09516.mp4) |
| English | `clip_09890` | `ref_06805` | [GT and E350](../assets/demos/gallery/e350-en-09890.mp4) |
| Korean | `clip_05640` | `ref_00629` | [GT and E350](../assets/demos/gallery/e350-ko-05640.mp4) |
| Korean | `clip_02063` | `ref_04642` | [GT and E350](../assets/demos/gallery/e350-ko-02063.mp4) |
| Korean | `clip_03602` | `ref_03649` | [GT and E350](../assets/demos/gallery/e350-ko-03602.mp4) |
| Korean | `clip_01652` | `ref_01055` | [GT and E350](../assets/demos/gallery/e350-ko-01652.mp4) |
| Korean | `clip_00900` | `ref_02738` | [GT and E350](../assets/demos/gallery/e350-ko-00900.mp4) |
| Korean | `clip_06852` | `ref_07081` | [GT and E350](../assets/demos/gallery/e350-ko-06852.mp4) |
| Korean | `clip_01613` | `ref_02799` | [GT and E350](../assets/demos/gallery/e350-ko-01613.mp4) |
| Korean | `clip_00962` | `ref_02105` | [GT and E350](../assets/demos/gallery/e350-ko-00962.mp4) |
| Korean | `clip_05833` | `ref_00075` | [GT and E350](../assets/demos/gallery/e350-ko-05833.mp4) |

## Korean full-face comparison

[Play the 3.84-second full-face comparison](../assets/demos/ta2-korean-fullface.mp4). It places Official Ditto's released-native motion stitch beside E350 routing `face21_lip_g2`, with the shared synchronized audio from the same benchmark condition. Both outputs use TA2 sample `clip_00209` (`ref_03160`, active motion, Korean), seed 1701, 96 frames at 25 fps, and a 1280x1280 source canvas. This is a qualitative pair; cross-model coverage and metrics are recorded in the benchmark notes.

## English E350 sample

[Play the two-second sample](../assets/demos/ta2-e350-english.mp4). It uses TA2 sample `clip_00271` (`ref_06067`, active motion, English) from 1-3 s of the dataset clip. The panels compare the TA2 original, audio-driven MotionDiT at epoch 350 with the frozen renderer, and a diagnostic ground-truth-motion replay. Additional rows vary audio-motion gain and select lower- or higher-opening reference frames. The speech track remains synchronized to its original excerpt.

## TA2 comparison sample

[Play the four-second comparison](../assets/demos/ta2-compare.mp4). It concatenates the already aligned 1-3 s excerpts from `clip_00035` (`ref_04068`, static motion, English) and `clip_05546` (`ref_07267`, active motion, English). The first is an intentionally difficult failure example: the baseline and gain/reference variants do not reproduce the original mouth timing or shape consistently. The second shows how the same controls behave on a different stylized character. This edit only concatenates the two excerpts and re-encodes the existing synchronized audio.

A longer 20-sample English montage is prepared as `ta2-e350-english20.mp4` for the repository's [Releases](https://github.com/p030610/AnimLip/releases) rather than tracked in Git.

## Controllable motion

[Open the full-size control diagram](../assets/previews/ta2-control.png).

The control diagram is an original schematic of the tested pipeline. Speech conditions the MotionDiT motion predictor, and a frozen renderer produces the animated result. Audio-motion gain and reference-frame choice were changed only as diagnostic controls. The comparison used one predicted motion sequence per clip across reference conditions, so reference changes probe the renderer and relative-motion composition rather than rerunning motion inference.

Across the 20 English clips, the tested 0.5x, 1x, and 2x gains had mouth-opening MAE 0.1139, 0.1126, and 0.1096. Choosing a more-open rather than less-open reference increased mean rendered opening by 0.2407 in all 20 clips. These measurements describe this cohort and setup; the controls are not calibrated user-facing units.

## Limitations

[Open the full-size limitations diagram](../assets/previews/ta2-limitations.png).

- The English comparison grids are deliberately close mouth crops. They illustrate motion behavior, not full-frame visual quality.
- The automated opening estimate is sensitive to stylized character geometry and should be read as a relative diagnostic signal.
- Gain can increase motion range without improving temporal agreement. In this experiment, median temporal correlation decreased from 0.443 at 0.5x to 0.275 at 2x.
- Reference selection can change pose, expression, and composition as well as mouth opening. The lower/higher references were selected from the same ground-truth clip for diagnosis, not as a deployable selection procedure.
- `clip_00035` is retained as a visible failure example; at several frames the generated variants remain open while the TA2 original is nearly closed.

## Provenance and attribution

The source clips are `videos/000/clip_00035.mp4`, `videos/000/clip_00209.mp4`, `videos/000/clip_00271.mp4`, and `videos/005/clip_05546.mp4` from the TA2.0 Animation Dataset. The dataset card releases its synthetic video under Apache-2.0 and identifies LongCat-Video-Avatar as the generator. The English comparison outputs were produced with MotionDiT epoch 350 and the frozen renderer, seed 1701, at 25 fps. The Korean pair uses the separately recorded Official Ditto and E350 routes named above.

TA2's embedded speech derives from the openly licensed corpora listed below.

| Audio corpus | License |
|---|---|
| [Multilingual LibriSpeech (OpenSLR 94)](https://www.openslr.org/94/) | CC BY 4.0 |
| [The People's Speech (MLCommons)](https://huggingface.co/datasets/MLCommons/peoples_speech) | CC BY subsets, 2.0-4.0 |
| [VoxPopuli (Meta)](https://huggingface.co/datasets/facebook/voxpopuli) | CC0 1.0 |
| [LibriSpeech (OpenSLR 12)](https://www.openslr.org/12/) | CC BY 4.0 |
| [Zeroth-Korean (OpenSLR 40)](https://www.openslr.org/40/) | CC BY 4.0 |
| [FLEURS (Google)](https://huggingface.co/datasets/google/fleurs) | CC BY 4.0 |
| [YODAS (ESPnet)](https://huggingface.co/datasets/espnet/yodas) | CC BY 3.0 |
| [AMI Meeting Corpus (IHM)](https://groups.inf.ed.ac.uk/ami/corpus/) | CC BY 4.0 |
| [MInDS-14 (PolyAI)](https://huggingface.co/datasets/PolyAI/minds14) | CC BY 4.0 |

TA2's public metadata identifies the demonstrated clips as Korean or English but does not expose the upstream corpus on a per-clip basis, so all nine source credits are preserved here rather than guessing a narrower attribution. The audio was segmented, AAC-encoded, and muxed by TA2; our edits trim, concatenate where stated, and re-encode without changing speech content. See TA2's canonical [audio attribution page](https://huggingface.co/datasets/neosapience/TA2.0_animation_dataset/blob/main/ATTRIBUTION.md) for complete source and license notes.
