## Hi, I'm Byungkun Jang 👋

**Looking for computer vision / ML engineer roles (model evaluation, data quality, ML tooling).** Multimedia engineering student and computer vision intern · Seoul · open to remote. I check whether pose-estimation metrics measure what they claim, build Unity IL2CPP reverse-engineering support, and make small games.

📧 bkbkjang@gmail.com · 🎮 [itch.io](https://8rulerstar.itch.io)

- **33 merged PRs in 15 external repos** (Dec 2026; [list](https://github.com/search?q=is%3Apr+author%3A8rulerstar+is%3Amerged+-user%3A8rulerstar+-repo%3Agaeun-k%2FADS&type=pullrequests)): rea 9 · Ultralytics 4 · SurfSense 3 · supervision 3 · RF-DETR 2 · 12 more in 10 repos. My own repos and a team project are not counted.
- **Named in the release notes of 10 projects.** supervision and RF-DETR thank me by name in the written part of their notes; rea includes me in its group thank-you lists.

  <details><summary>All releases</summary>

  Ultralytics [v8.4.175](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.175), [v8.4.176](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.176), [v8.4.177](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.177), [v8.4.193](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.193) · supervision [0.30.8](https://github.com/roboflow/supervision/releases/tag/0.30.8), [0.31.0](https://github.com/roboflow/supervision/releases/tag/0.31.0), [0.32.0](https://github.com/roboflow/supervision/releases/tag/0.32.0) · [RF-DETR 1.12.0](https://github.com/roboflow/rf-detr/releases/tag/1.12.0) · [Sentry Python SDK 2.69.2](https://github.com/getsentry/sentry-python/releases/tag/2.69.2) · rea [6.6.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.6.0), [6.7.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.7.0), [6.8.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.8.0), [6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0) · [sktime v1.2.0](https://github.com/sktime/sktime/releases/tag/v1.2.0) · SurfSense [v2.1.0](https://github.com/MODSetter/SurfSense/releases/tag/v2.1.0), [v2.2.0](https://github.com/MODSetter/SurfSense/releases/tag/v2.2.0) · [repowise v0.53.0](https://github.com/repowise-dev/repowise/releases/tag/v0.53.0) · MobiFlight [11.3.1.1](https://github.com/MobiFlight/MobiFlight-Connector/releases/tag/11.3.1.1), [11.3.1.2](https://github.com/MobiFlight/MobiFlight-Connector/releases/tag/11.3.1.2) · [Improve YouTube v4.2400](https://github.com/code-charity/youtube/releases/tag/v4.2400)

  </details>

- **Author of [poseaudit](https://github.com/8rulerstar/poseaudit) and [Epokio](https://github.com/8rulerstar/epokio)**, both on PyPI.

<details>
<summary>🇰🇷 한국어 요약</summary>

- 컴퓨터 비전/ML 엔지니어(모델 평가, 데이터 품질, ML 도구) 직무를 찾고 있습니다. 멀티미디어공학 전공 학생이자 컴퓨터 비전 인턴이고, 서울에 있으며 원격 근무도 가능합니다.
- 외부 오픈소스 15곳에 PR 33건이 머지됐습니다. Roboflow supervision의 COCO keypoint mAP 지표 첫 버전을 썼고, YOLO(Ultralytics)에서 convert_coco로 변환한 데이터의 자세 인식 점수가 낮게 나오던 원인을 찾아 재현했습니다(공식 COCO 점수는 영향 없음).
- 리버스 엔지니어링 도구 rea에 Unity(IL2CPP) 게임 분석 기능의 원본 구현을 기여했고, 메인테이너가 다시 손봐 6.8.0에 릴리스했습니다. 다른 사용자가 이 기능의 Ghidra 시드 출력이 "매우 유용했다"고 남겼습니다.
- poseaudit, Epokio 같은 도구와 게임을 만들었고, 램지 수 하한 계산 결과(예: R(7,16) ≥ 708)를 검산 스크립트와 함께 공개했습니다(동료 심사 전).

</details>

### Highlights

**Ultralytics (YOLO): pose mAP was under-reported on `convert_coco` data** · issue [#26563](https://github.com/ultralytics/ultralytics/issues/26563), PR [#26564](https://github.com/ultralytics/ultralytics/pull/26564)
- **Problem:** `convert_coco(use_keypoints=True)` kept people with no labeled keypoints, so pose validation counted them as targets. It affected data converted with `convert_coco`, not the official COCO pose numbers.
- **My part:** found it, reproduced it against pycocotools, and proposed a validator-side fix: on 200 COCO val2017 images, yolo11n-pose's pose mAP50-95 went from 0.341 to 0.486, matching pycocotools with the same box-based area.
- **Maintainer's change:** glenn-jocher replaced my validator change with a one-line fix in the converter; my code was not kept.
- **Result:** with the merged fix, the maintainer measured yolo26n-pose on the same 200 images at 0.347 → 0.576, matching pycocotools. The two gains are on different models and are not comparable.

**supervision (Roboflow): COCO keypoint mAP** · [#2687](https://github.com/roboflow/supervision/pull/2687)
- **My part:** wrote the first `sv.metrics.KeyPointMeanAveragePrecision` (OKS-based) with tests pinned to pycocotools results on synthetic data. A separate comparison script on 200 COCO val2017 images (yolo11n-pose) matched AP, AP50, AP75, APm and APl within 3e-9.
- **Maintainer's change:** Borda extended it before release (15 of the PR's 21 commits).
- **Result:** shipped as a headline feature of [0.31.0](https://github.com/roboflow/supervision/releases/tag/0.31.0), whose notes credit me. Later I added a [cookbook](https://supervision.roboflow.com/develop/notebooks/evaluate-pose-estimation/) that scores RF-DETR Keypoint with it ([#2842](https://github.com/roboflow/supervision/pull/2842), simplified and hardened by Borda, credited in [0.32.0](https://github.com/roboflow/supervision/releases/tag/0.32.0)).

**[poseaudit](https://github.com/8rulerstar/poseaudit)** · Python · [PyPI](https://pypi.org/project/poseaudit/) · [Browser demo](https://huggingface.co/spaces/8rulerstar/poseaudit)<br>
Measures how far angles and lengths computed from pose keypoints disagree with the labels, the way a measuring device is validated (bias, limits of agreement, ICC). On 322 left elbows in 200 COCO val2017 images, yolo11n-pose disagrees with the labels by 15° or more on 58% of small arms (under 30 px, n = 134) vs 26% of large ones (60 px or more, n = 76). How much of that is label noise is still open.

<p><img src="assets/poseaudit.gif" width="560" alt="poseaudit: COCO label and yolo11n-pose elbow angles on three photos, then the share of elbows off by 15° or more by arm size">
<br><sub>Photos from COCO val2017, all <a href="https://creativecommons.org/licenses/by-nc-sa/2.0/">CC BY-NC-SA 2.0</a>: <a href="https://www.flickr.com/photos/37899694@N04/3485274265/">Hans-Peter Gilgen</a>, <a href="https://www.flickr.com/photos/mcostasp/8067493921/">Marcelo Costa</a>, <a href="http://images.cocodataset.org/val2017/000000054654.jpg">COCO image 54654</a> (Flickr photo 6886950764, no longer public). Modified with keypoints and angles drawn; this GIF is shared under the same license. COCO annotations CC BY 4.0.</sub></p>

**rea: Unity IL2CPP reverse engineering** · [#3807](https://github.com/morluto/rea/pull/3807), [#5326](https://github.com/morluto/rea/pull/5326), [#5327](https://github.com/morluto/rea/pull/5327), [#5785](https://github.com/morluto/rea/pull/5785), [#6989](https://github.com/morluto/rea/pull/6989)
- **Problem:** in a stripped IL2CPP build, method names live in `global-metadata.dat` and the code in a separate native binary. In one Android game, Ghidra's ELF loader found 128 functions; seeds from Il2CppDumper output, applied before auto-analysis, created the other ~117,000 ([#5112](https://github.com/morluto/rea/issues/5112)).
- **My part:** wrote the original implementation: a `global-metadata.dat` reader (versions 24, 27, 29, 31, 39; #3807, #5326), linking methods to native addresses in PE, ELF and Mach-O with Ghidra seeds so a function decompiles by name, generic method instances (#5785), and arm64 builds whose registration tables were inlined by link-time optimization (#6989, 13 of its 15 commits).
- **Maintainers' change:** they substantially reworked #5326 and #5327 (bounds on metadata expansion and native linking, pointer tables spanning loader ranges, overlapping candidates, queryable evidence), and added compact metadata queries (#3807) and a shared image-mapping performance fix (#6989). Released in [rea 6.8.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.8.0).
- **Checked against Il2CppDumper:** two users ran my experimental branch (554ffa1c9, before the maintainers' rework) on commercial builds and matched all 111,771 non-generic names (Windows x64) and all 58,901 metadata-linked addresses (Android, after a zero-fill fix the tester proposed); on a public MIT-licensed build I found 0 differences in 43,198 Windows code rows, and a maintainer added 42,098 Android rows with 0 differences ([#5112](https://github.com/morluto/rea/issues/5112), [#5327](https://github.com/morluto/rea/pull/5327)).
- **Since release:** another user wrote that the `--ghidra-seeds` output "has been very helpful" ([#10910](https://github.com/morluto/rea/issues/10910)), and after the rework the maintainer's metadata-only test on REA 6.10.1 read a public Unity 6 game's 103,610 methods in about 2 s ([#3607](https://github.com/morluto/rea/issues/3607)). A follow-up PR elsewhere ([sjmaple/cr-rea#9](https://github.com/sjmaple/cr-rea/pull/9)) builds on my IL2CPP branch and credits me with the original implementation.

<p><img src="assets/rea.gif" width="560" alt="rea: a stripped Unity IL2CPP function decompiles with FUN_ names in Ghidra alone, then rea links global-metadata.dat to native addresses and the same function decompiles with Sample_Box&lt;int&gt;__Put and System_String__Concat names">
<br><sub>Unity 2022.3 sample built for this demo, Ghidra 12.1.4, rea main 1173c0a9d</sub></p>

### Projects

<table>
<tr>
<td width="50%" valign="top">
<b><a href="https://github.com/8rulerstar/epokio">Epokio</a></b> · Python · <a href="https://pypi.org/project/epokio/">PyPI</a><br>
Sends a phone alert when an ML training run stalls, hits NaN or finishes, by reading the logs it already writes. No code changes, no account. Listed in <a href="https://docs.ntfy.sh/integrations/">ntfy's community projects</a>.<br><br>
<img src="assets/epokio.gif" width="100%" alt="Epokio: a training run stalls, the web page marks it Stalled and the phone gets an alert">
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/8rulerstar/macbook-als-spectral">macbook-als-spectral</a></b> · Python<br>
Reads all five raw color channels of the MacBook ambient light sensor; the fifth, which macOS tools ignore, best separates red from green in my measurements. Used as a submodule by <a href="https://github.com/FriskyLynx/FreezeTrueTone">FreezeTrueTone</a> and listed as a case study in <a href="https://github.com/reacher-z/Awesome-REA/blob/8248a7b21e2284d39f1c2d71e417906c3378f9e7/docs/cases/protocol.md">Awesome-REA</a>.<br><br>
<img src="assets/macbook-als-spectral.gif" width="100%" alt="macbook-als-spectral: replay of a recorded run; red, green, blue and white phone screens move the peak from c4 to c2 to c0">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b><a href="https://github.com/8rulerstar/lidtilt">lidtilt</a></b> · Python<br>
Reads the MacBook lid angle sensor to remove the lid's tilt from webcam head pitch.<br><br>
<img src="assets/lidtilt.gif" width="100%" alt="lidtilt: as the lid moves, raw head pitch follows it while the corrected pitch stays flat">
</td>
<td width="50%" valign="top">
<b>Games</b><br>
<a href="https://8rulerstar.itch.io/stella-ball">Stella Ball</a>, a top-down billiards battler with 34 stages in the browser · <a href="https://8rulerstar.itch.io/runecast">RuneCast</a>, a Unity auto-battler in development where you trace runes instead of moving heroes (third-party art and audio, credited) · <a href="https://8rulerstar.itch.io/riposte">RIPOSTE</a>, a parry-first bullet-hell roguelite in development. Their itch.io pages disclose AI assistance: code for all three, and graphics for Stella Ball and RIPOSTE.<br><br>
<img src="assets/stella-ball.gif" width="100%" alt="Stella Ball gameplay: a shot chains through the party and defeats the boss">
</td>
</tr>
</table>

<details>
<summary><b>Research (computational, not peer reviewed):</b> Ramsey-number lower bounds, a spin-glass energy boundary</summary>

- **[ramsey-lower-bounds](https://github.com/8rulerstar/ramsey-lower-bounds):** constructions that raise lower bounds for several classical Ramsey numbers, e.g. R(7,16) ≥ 708 where the survey *Small Ramsey Numbers* (rev. 18) lists 629, with graphs and checkers ([Zenodo](https://doi.org/10.5281/zenodo.24128875)). Listed in [Leaps in Bounds](https://leapsinbounds.org) (R(7,12) ≥ 420); [quantavane-ramsey-records](https://github.com/arhancanli/quantavane-ramsey-records) corrected its R(7,16) entry to credit both my earlier colouring and my later bound to me. Others build on the gluing theorems: 99 of the 144 bounds in [Galyavin's R(4,t) deposit](https://doi.org/10.5281/zenodo.24765909) come from graphs glued with my Theorems H and B, and [ramsey_records](https://github.com/jamesal1/ramsey_records) independently formalizes a special case of my heptagon construction in Lean and cites my bounds as the previous records, some of which it has since raised.
- **[gaussian-sk-energy-boundary](https://github.com/8rulerstar/gaussian-sk-energy-boundary):** a computer-assisted proof (interval arithmetic) that b<sub>×</sub> ≈ 0.2861 is the exact margin at and above which (up to the existence threshold h<sub>*</sub> ≈ 0.3513) the maximum energy of stable bisections in the Sherrington–Kirkpatrick spin glass reaches its first-moment upper bound, matching a BBP outlier transition and a threshold Dandi, Gamarnik and Zdeborová estimated numerically.

</details>

### More open source

- [ultralytics#26934](https://github.com/ultralytics/ultralytics/pull/26934): objects at Mosaic canvas corners could flip into image-sized boxes under perspective augmentation; the maintainer folded my filter into the existing box filter ([v8.4.193](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.193)).
- [ultralytics#26651](https://github.com/ultralytics/ultralytics/pull/26651): SAM prompts for a folder or video reached only the first image; the maintainer moved prompt forwarding to the streaming entry point and kept my out-of-place scaling. It was the highlight of [v8.4.177](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.177).
- [ultralytics#26635](https://github.com/ultralytics/ultralytics/pull/26635): every DataLoader worker drew the same Albumentations augmentations; the maintainer simplified my fix by dropping the init-time seed and the test.
- [rf-detr#1653](https://github.com/roboflow/rf-detr/pull/1653), [#1654](https://github.com/roboflow/rf-detr/pull/1654): warnings on loading pretrained models that did not match what loading does ([1.12.0](https://github.com/roboflow/rf-detr/releases/tag/1.12.0)).
- [Improve YouTube#4347](https://github.com/code-charity/youtube/pull/4347): a sped-up livestream kept rebuffering at the live edge; it now drops back to 1x there, as YouTube's own menu does ([v4.2400](https://github.com/code-charity/youtube/releases/tag/v4.2400)).
