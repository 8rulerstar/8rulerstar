## Hi, I'm Byungkun Jang 👋

**Multimedia engineering student and computer vision intern · Seoul · open to remote.** I audit the accuracy of pose-estimation metrics and build Unity IL2CPP reverse-engineering support.

- Wrote the first version of supervision's **COCO keypoint mAP** metric, which the maintainer extended and shipped in **0.31.0**
- Wrote the original **Unity IL2CPP** support in **[rea](https://github.com/morluto/rea)** (reverse-engineering toolkit); the maintainers reworked it and shipped it in **6.8.0**
- **32 merged PRs** in 14 external open-source repos (as of Nov 2026): rea 9 · Ultralytics 4 · SurfSense 3 · supervision 3 · RF-DETR 2 · 11 more in 9 other repos ([all merged PRs](https://github.com/search?q=is%3Apr+author%3A8rulerstar+is%3Amerged+-user%3A8rulerstar+-repo%3Agaeun-k%2FADS&type=pullrequests)). Not counted: my own repos and a team project repo.
- Named in the release notes of 10 projects, including Ultralytics (4 releases), supervision (3), rea (4), RF-DETR and the Sentry Python SDK

  <details><summary>All releases</summary>

  Ultralytics [v8.4.175](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.175), [v8.4.176](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.176), [v8.4.177](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.177), [v8.4.193](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.193) · supervision [0.30.8](https://github.com/roboflow/supervision/releases/tag/0.30.8), [0.31.0](https://github.com/roboflow/supervision/releases/tag/0.31.0), [0.32.0](https://github.com/roboflow/supervision/releases/tag/0.32.0) · [RF-DETR 1.12.0](https://github.com/roboflow/rf-detr/releases/tag/1.12.0) · [Sentry Python SDK 2.69.2](https://github.com/getsentry/sentry-python/releases/tag/2.69.2) · rea [6.6.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.6.0), [6.7.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.7.0), [6.8.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.8.0), [6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0) · [sktime v1.2.0](https://github.com/sktime/sktime/releases/tag/v1.2.0) · SurfSense [v2.1.0](https://github.com/MODSetter/SurfSense/releases/tag/v2.1.0), [v2.2.0](https://github.com/MODSetter/SurfSense/releases/tag/v2.2.0) · [repowise v0.53.0](https://github.com/repowise-dev/repowise/releases/tag/v0.53.0) · MobiFlight [11.3.1.1](https://github.com/MobiFlight/MobiFlight-Connector/releases/tag/11.3.1.1), [11.3.1.2](https://github.com/MobiFlight/MobiFlight-Connector/releases/tag/11.3.1.2) · [Improve YouTube v4.2400](https://github.com/code-charity/youtube/releases/tag/v4.2400)

  </details>

- Author of **[poseaudit](https://github.com/8rulerstar/poseaudit)** and **[Epokio](https://github.com/8rulerstar/epokio)** (both on PyPI)

📧 bkbkjang@gmail.com · 🎮 [itch.io](https://8rulerstar.itch.io)

<details>
<summary>🇰🇷 한국어 요약</summary>

- 멀티미디어공학 전공 학생이고 컴퓨터 비전 인턴으로 일하고 있습니다. 서울에 있으며 원격 근무도 가능합니다.
- Roboflow supervision의 **COCO keypoint mAP** 지표 첫 버전을 작성했고, 메인테이너가 확장해 0.31.0의 대표 기능 중 하나로 릴리스됐습니다.
- YOLO(Ultralytics)의 **COCO 변환기**(`convert_coco`)가 키포인트 없는 사람을 남겨 자세 인식 점수가 실제보다 낮게 나오던 문제를 찾아 pycocotools와 비교해 재현했고, 이를 근거로 메인테이너가 변환기 한 줄로 고쳤습니다. (공식 COCO pose 점수는 영향 없음)
- 리버스 엔지니어링 도구 **rea**에 Unity(IL2CPP) 게임 분석 기능(원본 구현)을 기여했고, 메인테이너가 상당 부분 다시 손봐 머지한 뒤 6.8.0에 릴리스됐습니다. 메인테이너가 손보기 전의 제 실험 브랜치를 두 사용자가 각자의 상용 빌드로 검증했고, Windows 빌드에서 제네릭을 제외한 메서드 이름 11만여 개가 Il2CppDumper 결과와 차이 없이 일치했습니다. 이후 데스크톱 앱의 Unity 멤버 제안 기능(#5511)으로 6.9.0 릴리스 노트 감사 명단에도 올랐습니다.
- AI 라이브러리 <b>YOLO(Ultralytics)</b>와 <b>Roboflow supervision</b>에 PR이 머지됐습니다. (외부 저장소 14곳 머지 32건(2026년 11월 기준): rea 9 · Ultralytics 4 · SurfSense 3 · supervision 3 · 기타. 본인 저장소와 팀 프로젝트 저장소 제외)
- 10개 프로젝트 릴리스 노트에 이름이 올랐습니다(Ultralytics 4회, supervision 3회, rea 4회, RF-DETR, Sentry Python SDK 등).
- 자세 인식 측정값을 점검하는 **poseaudit**, 모델 학습이 멈추거나 NaN이 나거나 끝나면 휴대폰으로 알려 주는 **Epokio**를 만들어 공개 배포했습니다.
- Epokio는 ntfy 공식 문서의 커뮤니티 프로젝트 목록에, macbook-als-spectral은 리버스 엔지니어링 사례 목록 Awesome-REA에 실렸습니다.
- 램지 수 하한을 올리는 구성을 계산으로 찾아 검산 스크립트와 함께 공개했습니다(예: R(7,16) ≥ 708, 서베이 값 629). 동료 심사 전 결과입니다.
- 이 기록은 외부에서도 쓰이고 있습니다: 수학 상수 기록 데이터베이스 Leaps in Bounds가 R(7,12) ≥ 420을 등재했고, quantavane-ramsey-records는 자기 R(7,16) 값을 정정하며 708을 제 결과로 밝혔습니다.
- Sherrington–Kirkpatrick 스핀글래스에서 안정 이분할의 최대 에너지가 1차 모멘트 예측과 같아지는 정확한 경계 b_× ≈ 0.2861을 증명했습니다. 이 경계가 행렬의 BBP 이상치 전이와 같고, Dandi–Gamarnik–Zdeborová가 수치로만 추정한 임계값과 일치함을 보였습니다. 구간 산술 컴퓨터 보조 증명이며 동료 심사 전입니다.

</details>

### Highlights: pose estimation evaluation

**Ultralytics (YOLO)** · [#26564](https://github.com/ultralytics/ultralytics/pull/26564), issue [#26563](https://github.com/ultralytics/ultralytics/issues/26563)
- **Problem:** `convert_coco(use_keypoints=True)` kept people with no labeled keypoints, so pose validation counted them as targets and under-reported pose mAP. The official COCO pose numbers were unaffected; it hit data converted with `convert_coco`. Custom labels with fully occluded people are scored as before, since the fix is in the converter.
- **My part:** found and reproduced it against pycocotools, and proposed a validator-side fix. On a 200-image COCO val2017 sample, it moved yolo11n-pose's pose mAP50-95 from 0.341 to 0.486, matching pycocotools when pycocotools uses the same box-based area (box × 0.53).
- **Result:** the maintainer (glenn-jocher) fixed it at the source with a one-line change in the converter instead. The maintainer then checked that fix on the same 200-image sample with a different model, yolo26n-pose: pose mAP50-95 went from 0.347 to 0.576, matching pycocotools. The two gains are on different models and are not comparable.

**supervision (Roboflow)** · [#2687](https://github.com/roboflow/supervision/pull/2687)
- **My part:** wrote the initial `sv.metrics.KeyPointMeanAveragePrecision` (COCO keypoint mAP using OKS) and its first pycocotools parity tests. The comparison reported in the PR showed AP, AP50, AP75, APm and APl matching pycocotools within 3e-9 on 200 COCO val2017 images.
- **Result:** the maintainer extended it before release. It shipped as one of the headline features of [0.31.0](https://github.com/roboflow/supervision/releases/tag/0.31.0), whose release notes credit me for it and for fixing perfect-prediction mAP scoring.
- Later: added a cookbook on evaluating pose estimation with this metric, scoring RF-DETR Keypoint on 200 COCO val2017 images; the maintainer simplified and hardened it before merging ([#2842](https://github.com/roboflow/supervision/pull/2842), [cookbook](https://supervision.roboflow.com/develop/notebooks/evaluate-pose-estimation/), credited in the [0.32.0](https://github.com/roboflow/supervision/releases/tag/0.32.0) release notes).
- Earlier: fixed `from_yolo` reading pose labels as polygons ([#2655](https://github.com/roboflow/supervision/pull/2655)), extended by the maintainer before merging and released in [0.30.8](https://github.com/roboflow/supervision/releases/tag/0.30.8).

### Highlights: Unity reverse engineering in rea

**rea (reverse-engineering toolkit)** · [#3807](https://github.com/morluto/rea/pull/3807), [#5326](https://github.com/morluto/rea/pull/5326), [#5327](https://github.com/morluto/rea/pull/5327), [#5785](https://github.com/morluto/rea/pull/5785), [#6989](https://github.com/morluto/rea/pull/6989)
- **Problem:** in a stripped Unity IL2CPP build, method names sit in `global-metadata.dat` and the code in a separate native binary. In one Android game, Ghidra alone found 128 functions; seeds from outside tools such as Il2CppDumper created the other ~117,000 ([#5112](https://github.com/morluto/rea/issues/5112)).
- **My part:** wrote the original IL2CPP implementation:
  - a `global-metadata.dat` reader (metadata versions 24, 27, 29, 31 and 39)
  - linking methods to native addresses in PE, ELF and Mach-O, with Ghidra seeds so `rea function <binary> 'Type$$Method'` decompiles by name
  - later, generic method instances ([#5785](https://github.com/morluto/rea/pull/5785)) and arm64 builds whose registration tables were inlined by link-time optimization ([#6989](https://github.com/morluto/rea/pull/6989))

<p><img src="assets/rea.gif" width="560" alt="rea: a stripped Unity IL2CPP function decompiles with FUN_ names in Ghidra alone, then rea links global-metadata.dat to native addresses and the same function decompiles with Sample_Box&lt;int&gt;__Put and System_String__Concat names">
<br><sub>Unity 2022.3 sample built for this demo, Ghidra 12.1.4, rea main 1173c0a9d</sub></p>

- **Verified against Il2CppDumper** (reports in [#5112](https://github.com/morluto/rea/issues/5112)):
  - by two users on commercial builds (binaries not shared), run on my experimental branch (554ffa1c9) before the maintainers' rework: all 111,771 non-generic names on Windows x64; all 58,901 metadata-linked addresses on Android, after a zero-fill fix the tester proposed
  - by me on a public MIT-licensed Unity build ([Between Two Worlds 1.0.5](https://github.com/SkS-GameDev/Between-two-worlds/releases/tag/1.0.5)): 43,198 Windows and 42,098 Android code rows, 0 differences ([#5327](https://github.com/morluto/rea/pull/5327))
- **Result:** squash-merged by the maintainers (gensokyo-dev, and morluto on #6989), who substantially reworked #5326 and #5327 (bounds checks, pointer-table and candidate handling) and added a compact query API and a performance fix. Released in [rea 6.8.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.8.0).
- Later: added managed-member suggestions for Unity script assemblies in the desktop app ([#5511](https://github.com/morluto/rea/pull/5511)), released in [rea 6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0), whose release notes thank me among the contributors.
- Earlier: paired same-named nested .NET types by their enclosing types ([#3079](https://github.com/morluto/rea/pull/3079); a maintainer added most of the commits before merging), released in [rea 6.6.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.6.0).

### Projects

**[poseaudit](https://github.com/8rulerstar/poseaudit)** · Python · [PyPI](https://pypi.org/project/poseaudit/) · [Browser demo](https://huggingface.co/spaces/8rulerstar/poseaudit)<br>
Checks how far angles and lengths computed from pose keypoints disagree with the labels, the way a measuring device is validated (bias, limits of agreement, ICC).
On 322 left elbows from 200 COCO val2017 images, yolo11n-pose disagrees with the labels by 15° or more on 58% of arms whose segments average under 30 px (n = 134) vs 26% of those at 60 px or more (n = 76). How much of that is label noise is still open; an isotropic per-point noise model at COCO's sigmas does not explain the small-arm rate ([details](https://github.com/8rulerstar/poseaudit)).

<p><img src="assets/poseaudit.gif" width="560" alt="poseaudit: COCO label and yolo11n-pose elbow angles on three photos, then the share of elbows off by 15° or more by arm size">
<br><sub>Photos from COCO val2017, all <a href="https://creativecommons.org/licenses/by-nc-sa/2.0/">CC BY-NC-SA 2.0</a>: <a href="https://www.flickr.com/photos/37899694@N04/3485274265/">Hans-Peter Gilgen</a>, <a href="https://www.flickr.com/photos/mcostasp/8067493921/">Marcelo Costa</a>, <a href="http://images.cocodataset.org/val2017/000000054654.jpg">COCO image 54654</a> (Flickr photo 6886950764, no longer public). Modified with keypoints and angles drawn; this GIF is shared under the same license. COCO annotations CC BY 4.0.</sub></p>

**[Epokio](https://github.com/8rulerstar/epokio)** · Python · [PyPI](https://pypi.org/project/epokio/)<br>
Sends a phone alert when an ML training run stalls, hits NaN or finishes, by reading the logs it already writes (Ultralytics, Hugging Face, Lightning, Keras, TensorBoard). No code changes, no account. Listed among the community projects in [ntfy's documentation](https://docs.ntfy.sh/integrations/).

<p><img src="assets/epokio.gif" width="560" alt="Epokio: a training run stalls, the web page marks it Stalled and the phone gets an alert"></p>

<table>
<tr>
<td width="50%" valign="top">
<b><a href="https://github.com/8rulerstar/lidtilt">lidtilt</a></b> · Python<br>
Reads the MacBook lid angle sensor to remove the lid's tilt from webcam head pitch.<br><br>
<img src="assets/lidtilt.gif" width="100%" alt="lidtilt: as the lid moves, raw head pitch follows it while the corrected pitch stays flat">
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/8rulerstar/macbook-als-spectral">macbook-als-spectral</a></b> · Python<br>
Reads all five raw color channels of the MacBook ambient light sensor on macOS. The fifth, which macOS tools ignore, best separates red from green in my measurements; <a href="https://github.com/olvvier/apple-silicon-accelerometer/pull/25">upstream PR</a> open. Listed as a case study in <a href="https://github.com/reacher-z/Awesome-REA/blob/8248a7b21e2284d39f1c2d71e417906c3378f9e7/docs/cases/protocol.md">Awesome-REA</a>.<br><br>
<img src="assets/macbook-als-spectral.gif" width="100%" alt="macbook-als-spectral: replay of a recorded run; red, green, blue and white phone screens move the peak from c4 to c2 to c0">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b><a href="https://github.com/8rulerstar/stella-ball">Stella Ball</a></b> · browser game<br>
A top-down billiards battler with 34 stages, playable in the browser. <a href="https://8rulerstar.itch.io/stella-ball">Play on itch.io →</a><br><br>
<img src="assets/stella-ball.gif" width="100%" alt="Stella Ball gameplay: a shot chains through the party and defeats the boss">
</td>
<td width="50%" valign="top">
<b><a href="https://8rulerstar.itch.io/runecast">RuneCast</a></b> · Unity, C#<br>
An auto-battler in development: you never move the heroes, you trace runes that fire into the battle. Art and audio are third-party assets, credited in-game and on its itch.io page. <a href="https://8rulerstar.itch.io/runecast">Play on itch.io →</a><br><br>
<img src="assets/runecast-battle.jpg" width="100%" alt="RuneCast battle: four knights face four orcs on a grass field while a drawn rune stroke crosses between them">
</td>
</tr>
</table>

Also [RIPOSTE](https://8rulerstar.itch.io/riposte), a parry-first bullet-hell roguelite in development (JavaScript, Canvas). Their itch.io pages disclose AI assistance: code for all three, and graphics for Stella Ball and RIPOSTE.

### Research

**[ramsey-lower-bounds](https://github.com/8rulerstar/ramsey-lower-bounds)**: constructions that raise lower bounds for several classical Ramsey numbers, for example R(7,16) ≥ 708 where the dynamic survey *Small Ramsey Numbers* (rev. 18) lists 629, with graphs and checkers you can run. Computational results, not peer reviewed; archived on Zenodo ([10.5281/zenodo.24128875](https://doi.org/10.5281/zenodo.24128875)). Listed in [Leaps in Bounds](https://leapsinbounds.org) (R(7,12) ≥ 420) and credited in [quantavane-ramsey-records](https://github.com/arhancanli/quantavane-ramsey-records) (R(7,16) ≥ 708).

**[gaussian-sk-energy-boundary](https://github.com/8rulerstar/gaussian-sk-energy-boundary)**: stable bisections in the Sherrington–Kirkpatrick spin glass. Proves the exact threshold b<sub>×</sub> ≈ 0.2861 below which the maximum energy falls short of the first-moment prediction, and identifies it with a BBP outlier transition and with the threshold that Dandi, Gamarnik and Zdeborová estimated numerically. Computer-assisted (interval arithmetic), not peer reviewed.

### More open source

- [ultralytics#26934](https://github.com/ultralytics/ultralytics/pull/26934): with perspective augmentation, objects at Mosaic canvas corners could cross the projection plane and flip into image-sized boxes. I added a filter that drops them; the maintainer folded it into the existing box filter, which now drops only objects that cross the plane. Released in [v8.4.193](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.193), whose release notes credit me.
  <p><img src="assets/ultralytics-26934.png" width="480" alt="Three panels: a 1280 Mosaic canvas with five colored squares; after RandomPerspective in ultralytics 8.4.192 the red corner object, which has no visible pixels, gets a box covering the whole 640 image; in 8.4.193 that box is gone and the image and other boxes are unchanged">
  <br><sub>Synthetic canvas, perspective=0.001, seed 2. In the PR's 1,000-frame check with objects near all four corners, 46 frames got a box over a third of the image on main and 0 with the PR's original filter.</sub></p>
- [ultralytics#26651](https://github.com/ultralytics/ultralytics/pull/26651): SAM prompts for a folder or video reached only the first image. I made them apply to the whole source. In review the maintainer caught that my version modified the caller's arrays in place; I fixed it, and they moved the forwarding to the streaming entry point. Released in [v8.4.177](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.177), where it is the release's highlight.
- [ultralytics#26635](https://github.com/ultralytics/ultralytics/pull/26635): every DataLoader worker drew the same Albumentations augmentations. I traced it and reseeded from each worker's own seed on first use; the maintainer simplified it by dropping the init-time seed and the test.
- [rf-detr#1653](https://github.com/roboflow/rf-detr/pull/1653), [#1654](https://github.com/roboflow/rf-detr/pull/1654): loading a pretrained RF-DETR model logged warnings that did not apply: DINOv2 weight warnings on 12 of the 14 default configs, and a class-count warning that said the opposite of what happened. I made them match what loading actually does; the maintainer added tests and reworded the warnings. Released in [RF-DETR 1.12.0](https://github.com/roboflow/rf-detr/releases/tag/1.12.0), whose release notes credit me as a contributor.
- [Improve YouTube#4347](https://github.com/code-charity/youtube/pull/4347) (open-source YouTube extension, 400k Chrome Web Store users): a sped-up livestream that caught up to the live edge kept stalling and rebuffering. I made it drop back to 1x there, as YouTube's own speed menu does. Released in [v4.2400](https://github.com/code-charity/youtube/releases/tag/v4.2400).

[All merged pull requests →](https://github.com/search?q=is%3Apr+author%3A8rulerstar+is%3Amerged+-user%3A8rulerstar+-repo%3Agaeun-k%2FADS&type=pullrequests)
