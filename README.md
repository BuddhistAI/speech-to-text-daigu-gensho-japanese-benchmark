---
pretty_name: Speech to text, Daigu Genshō (Japanese)
license: mit
language:
- ja
tags:
- buddhism
- benchmark
- speech
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/v1/test.jsonl
---

# Speech to text, Daigu Genshō (Japanese) benchmark

**Version:** 0.1.0 · **Maturity:** Example · **Task:** speech-to-text · **Scorer:** `scorer/score.py` 0.2.0

This benchmark measures how well a model writes down the Japanese speech of one teacher, Daigu Genshō.
It is **not ready to use**: 150 candidate clips are cut, but nobody has listened to them and nothing is transcribed.

## Data

- `review/sources.jsonl`: 20 candidate videos (10.5 hours), 8 with human-made Japanese subtitles.
- `review/clips.jsonl`: 150 candidate clips of 16 to 24 seconds (49 minutes) from 20 videos.
- `data/v1/test.jsonl`: one item per checked clip. Empty for now.
- `audio/`: the clips, 16 kHz mono FLAC. `python3 scripts/get_audio.py` can rebuild a missing clip from YouTube.

## Coverage target

About 150 kept clips of 16 to 24 seconds (50 minutes), from at least 12 videos.
Include formal teachings and questions and answers, older and newer recordings, and good and poor audio.

## How the clips are picked

By script, from the first 20 minutes of each video: cut at pauses, skipping the first minute, and kept only where Whisper detects Japanese and the voice matches the one heard in the most videos of this set.
The script can be wrong. Check that every kept clip really is Daigu Genshō, speaking Japanese.

## Sources

Found by searching YouTube on 23 December 2026 and filtering titles and channel names by script.
Nobody has watched them yet, so some may contain another speaker, chanting, a translation or another language.
The videos belong to their publishers and do not state an open license. See [License and credit](#license-and-credit) before you reuse the audio.

| Video | Channel | Title | Minutes | Subtitles |
|---|---|---|---|---|
| [VjYUMFNkKxk](https://www.youtube.com/watch?v=VjYUMFNkKxk) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 乱れた感情を整え《心のマスター》になる方法 | 30 | yes |
| [4WgHLHF5mGA](https://www.youtube.com/watch?v=4WgHLHF5mGA) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 「寝る」「自然に触れる」「触れてもらう」が心を癒す | 35 | yes |
| [3-5XEpwjGbg](https://www.youtube.com/watch?v=3-5XEpwjGbg) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | どこに行っても人間関係が上手くいかない人に贈るブッダの言葉 | 20 | yes |
| [EF7rkN8WQxc](https://www.youtube.com/watch?v=EF7rkN8WQxc) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 葬儀を行うことの意味 | 57 | yes |
| [MvebmFSpVDs](https://www.youtube.com/watch?v=MvebmFSpVDs) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 禅が教える「人生のどん底」からの抜け出し方 | 45 | yes |
| [qPUD8r3AWp0](https://www.youtube.com/watch?v=qPUD8r3AWp0) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 人生の「新たな一歩」を踏み出す勇気が欲しいあなたへ | 43 | yes |
| [ldabZdJ7rJE](https://www.youtube.com/watch?v=ldabZdJ7rJE) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 日常こそ修行！毎日の生活の中で自分を磨く方法 | 27 | yes |
| [4SuvzuWP4l4](https://www.youtube.com/watch?v=4SuvzuWP4l4) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | Attitude of heart to soften tension and anger/taigu Zen 【composure】 | 5 | yes |
| [AAKZ2znMb0w](https://www.youtube.com/watch?v=AAKZ2znMb0w) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 自分のまいた種の結果が返ってくる「因果応報の法則」 | 40 |  |
| [qa0KaTkhTIk](https://www.youtube.com/watch?v=qa0KaTkhTIk) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 究極の日常｜人生で大切なことは、毎日の繰り返しの中にある | 31 |  |
| [oL7n5EObg-s](https://www.youtube.com/watch?v=oL7n5EObg-s) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | ストレスに負けない”心”の鍛え方 | 34 |  |
| [dO_movg3sbY](https://www.youtube.com/watch?v=dO_movg3sbY) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | Don’t look for the “meaning of your life” in others – you should give meaning to your life | 33 |  |
| [VkVhZ6ceOBA](https://www.youtube.com/watch?v=VkVhZ6ceOBA) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 自分の使命・天命を見つける方法 | 37 |  |
| [BpwFUz51grg](https://www.youtube.com/watch?v=BpwFUz51grg) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 暗い妄想を捨て、明るく楽しく生きる知恵 | 27 |  |
| [jB_ZsJLJE1o](https://www.youtube.com/watch?v=jB_ZsJLJE1o) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 人間関係の悩みなどどうでもいい、本来の自己と向き合いなさい | 26 |  |
| [_H81PIZJNSI](https://www.youtube.com/watch?v=_H81PIZJNSI) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 大愚和尚は「霊」の存在をどのようにとらえているのか | 45 |  |
| [eTv0eM--pqo](https://www.youtube.com/watch?v=eTv0eM--pqo) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 今この瞬間から「苦」を手放し、明るく生きるための教え | 30 |  |
| [BpePBJpOeR0](https://www.youtube.com/watch?v=BpePBJpOeR0) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 正しく生きるな！楽しく生きよ！ | 12 |  |
| [CJ67FHWnflI](https://www.youtube.com/watch?v=CJ67FHWnflI) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 習慣は人格となり、人格が運命をつくる | 40 |  |
| [S9bpFrTuzMQ](https://www.youtube.com/watch?v=S9bpFrTuzMQ) | 大愚和尚の一問一答/Osho Taigu’s Heart of Buddha | 一緒にいて楽しい人 / 疲れる人のたった一つの違い | 5 |  |

## Transcribe and check

1. Download this repo with its `audio/` folder.
2. In `review/transcripts.tsv`, listen to each clip. Put `y` in `keep` if only the teacher speaks Japanese in it. Fill in `setting`, `topic`, `audio_quality` and `transcript`.
3. Write what is said. Keep repeated words. Do not correct the grammar. A `draft`, taken from the video's subtitles where it has any, is only a starting point.
4. Run `python3 scripts/build_test.py`, then `python3 scripts/check.py`.

## Compare systems

```bash
python3 scorer/score.py --data data/v1/test.jsonl --predictions predictions.jsonl > scores.json
python3 scorer/compare.py systems/*.jsonl
```

`predictions.jsonl` has one line per item: `{"id": ..., "output": ...}`. Lower error rates are better. The main score is `cer`.

## License and credit

MIT for the code and lists in this repo. **The MIT license does not cover the audio.** The clips in `audio/` are short excerpts from public videos, shared here to test speech-to-text systems. The rights stay with their owners. If you own the rights to a clip and want it removed, open an issue in this repo. Transcribers and reviewers: none yet.
