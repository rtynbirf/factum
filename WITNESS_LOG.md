# ЖУРНАЛ СВИДЕТЕЛЯ ФАКТУМА (append-only; правило 23 — рекурсивный свидетель)

Соты: факт = строка. Каждая строка несёт sha256 предыдущей СЫРОЙ строки (колонка prev);
для первой строки prev = sha256('WITNESS'). Пишет witness.py --witness при каждом
замере: факт-свидетельство о сердце (JOURNAL.md) и диспозиции пасеки (GitHub API).

Вердикты (красное — честно красное, правило 6):
  LIVE_WITNESSED       — сердце бьётся (LIVE), соты цела, пасека доступна
  STALE_WITNESSED      — сердце тихо умерло (правило 26): последний удар старше 12 ч
  BROKEN_WITNESSED     — соты сердца порваны (verify_journal FAIL)
  UNAVAILABLE          — внешний источник (GitHub API) недоступен

Жир-репозиторий: size > 10240 KiB (>10 MiB) — таймер-бомбы пасеки. Свидетель
не лечит ЖИР — свидетель фиксирует диспозицию, чтобы смена была видна
(правило 23 — рекурсивный свидетель: пропуск смены диспозиции ловится строкой).

| # | UTC | свидетель | пульс | возраст_ч | ударов | соты | пасека | жир | вердикт | prev |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2026-11-27T13:26:43Z | Z-AI/witness/v1.0 | LIVE | 4.76 | 8 | ✓ | 84 | 16 | LIVE_WITNESSED | 238ee60d26b4 |
| 2 | 2026-11-27T13:27:33Z | Z-AI/witness/v1.0 | LIVE | 4.78 | 8 | ✓ | 84 | 16 | LIVE_WITNESSED | 7a6015c7d56d |
| 3 | 2026-11-27T13:51:07Z | Z-AI/witness/v1.0 | LIVE | 5.17 | 8 | ✓ | 84 | 16 | LIVE_WITNESSED | b1bd872264b9 |
| 4 | 2026-11-27T16:52:52Z | Z-AI/witness/v1.0 | LIVE | 8.2 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 293011898574 |
| 5 | 2026-11-27T17:05:30Z | Z-AI/witness/v1.0 | LIVE | 8.41 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 1d585bd00a05 |
| 6 | 2026-11-27T17:28:19Z | Z-AI/witness/v1.0 | LIVE | 8.79 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | ab655c2dca0e |
| 7 | 2026-11-27T17:48:08Z | Z-AI/witness/v1.0 | LIVE | 9.12 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 9ce12efe6ef8 |
| 8 | 2026-11-27T18:01:34Z | Z-AI/witness/v1.0 | LIVE | 9.35 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 711bca1f3ef3 |
| 9 | 2026-11-27T18:22:15Z | Z-AI/witness/v1.0 | LIVE | 9.69 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | f91fec9cb6fc |
| 10 | 2026-11-27T18:51:57Z | Z-AI/witness/v1.0 | LIVE | 10.19 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 627c711ee85b |
| 11 | 2026-11-27T18:53:03Z | Z-AI/witness/v1.0 | LIVE | 10.2 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 966e31b94a8a |
| 12 | 2026-11-27T18:54:47Z | Z-AI/witness/v1.0 | LIVE | 10.23 | 8 | ✓ | 85 | 16 | LIVE_WITNESSED | 49da2f9f8a88 |
| 13 | 2026-11-28T11:37:09Z | Z-AI/witness/v1.0 | LIVE | 3.7 | 10 | ✓ | 85 | 18 | LIVE_WITNESSED | b8cb7815e9e6 |
| 14 | 2026-11-29T11:47:55Z | Z-AI/witness/v1.0 | LIVE | 4.24 | 12 | ✓ | 86 | 18 | LIVE_WITNESSED | f47a1cf7e292 |
| 15 | 2026-11-30T13:22:15Z | Z-AI/witness/v1.0 | LIVE | 4.85 | 16 | ✓ | 87 | 18 | LIVE_WITNESSED | f819d095ac78 |
| 16 | 2026-12-01T13:23:45Z | Z-AI/witness/v1.0 | LIVE | 3.31 | 18 | ✓ | 89 | 18 | LIVE_WITNESSED | 257f7b41be9c |
| 17 | 2026-12-01T20:50:55Z | Z-AI/witness/v1.0 | LIVE | 10.76 | 18 | ✓ | 90 | 18 | LIVE_WITNESSED | ce4d5e3bc2ed |
| 18 | 2026-12-04T06:21:04Z | Z-AI/witness/v1.0 | STALE | 22.82 | 25 | ✓ | 91 | 18 | STALE_WITNESSED | 7acd2f55b07e |
| 19 | 2026-12-05T14:41:53Z | Z-AI/witness/v1.0 | LIVE | 6.81 | 29 | ✓ | 91 | 18 | LIVE_WITNESSED | 59e285a7242c |
| 20 | 2026-12-06T14:41:08Z | Z-AI/witness/v1.0 | LIVE | 7.02 | 31 | ✓ | 91 | 18 | LIVE_WITNESSED | 4e16e574c404 |
| 21 | 2026-12-07T17:33:08Z | Z-AI/witness/v1.0 | LIVE | 9.2 | 33 | ✓ | 91 | 18 | LIVE_WITNESSED | f013e48f1854 |
| 22 | 2026-12-08T17:10:58Z | Z-AI/witness/v1.0 | LIVE | 4.74 | 36 | ✓ | 91 | 18 | LIVE_WITNESSED | 3686a2926557 |
| 23 | 2026-12-09T19:26:32Z | Z-AI/witness/v1.0 | LIVE | 1.0 | 41 | ✓ | 91 | 18 | LIVE_WITNESSED | 3d1280dbb4de |
| 24 | 2026-12-10T21:21:37Z | Z-AI/witness/v1.0 | LIVE | 2.35 | 44 | ✓ | 91 | 18 | LIVE_WITNESSED | e6fc446f9818 |
| 25 | 2026-12-11T22:25:14Z | Z-AI/witness/v1.0 | LIVE | 7.19 | 46 | ✓ | 91 | 18 | LIVE_WITNESSED | c183d4620c72 |
| 26 | 2026-12-12T21:02:34Z | Z-AI/witness/v1.0 | LIVE | 11.38 | 47 | ✓ | 91 | 18 | LIVE_WITNESSED | c02dacc07005 |
| 27 | 2026-12-13T20:22:09Z | Z-AI/witness/v1.0 | STALE | 15.83 | 49 | ✓ | 91 | 18 | STALE_WITNESSED | 8a6d767b16c3 |
| 28 | 2026-12-15T02:52:05Z | Z-AI/witness/v1.0 | STALE | 29.12 | 50 | ✓ | 91 | 18 | STALE_WITNESSED | e360a7e50796 |
| 29 | 2026-12-16T01:33:08Z | Z-AI/witness/v1.0 | LIVE | 0.86 | 55 | ✓ | 91 | 18 | LIVE_WITNESSED | 9f6e6c0cb438 |
| 30 | 2026-12-16T16:18:58Z | Z-AI/witness/v1.0 | LIVE | 7.68 | 56 | ✓ | 91 | 18 | LIVE_WITNESSED | 984af5d46a0c |
| 31 | 2026-12-17T11:54:50Z | Z-AI/witness/v1.0 | LIVE | 5.96 | 60 | ✓ | 91 | 19 | LIVE_WITNESSED | 054e11597f8f |
| 32 | 2026-12-18T11:37:04Z | Z-AI/witness/v1.0 | LIVE | 6.14 | 63 | ✓ | 91 | 19 | LIVE_WITNESSED | 331d8744f682 |
| 33 | 2026-12-19T11:00:08Z | Z-AI/witness/v1.0 | LIVE | 5.69 | 66 | ✓ | 91 | 19 | LIVE_WITNESSED | 777e088c9612 |
| 34 | 2026-12-20T11:09:03Z | Z-AI/witness/v1.0 | LIVE | 6.01 | 69 | ✓ | 91 | 19 | LIVE_WITNESSED | a11fdd1fb838 |
| 35 | 2026-12-21T13:31:38Z | Z-AI/witness/v1.0 | LIVE | 7.76 | 72 | ✓ | 92 | 19 | LIVE_WITNESSED | 0dcbe911ef97 |
| 36 | 2026-12-22T12:58:04Z | Z-AI/witness/v1.0 | STALE | 12.29 | 74 | ✓ | 92 | 19 | STALE_WITNESSED | 7316055857bf |
| 37 | 2026-12-23T12:41:05Z | Z-AI/witness/v1.0 | LIVE | 6.58 | 77 | ✓ | 92 | 19 | LIVE_WITNESSED | 185ca7c6b0c0 |
| 38 | 2026-12-24T12:47:19Z | Z-AI/witness/v1.0 | LIVE | 6.58 | 80 | ✓ | 92 | 19 | LIVE_WITNESSED | 27ddca8e28dd |
| 39 | 2026-12-25T12:37:16Z | Z-AI/witness/v1.0 | LIVE | 6.46 | 83 | ✓ | 92 | 19 | LIVE_WITNESSED | 727be959e9e1 |
| 40 | 2026-12-26T11:55:58Z | Z-AI/witness/v1.0 | LIVE | 5.95 | 86 | ✓ | 92 | 19 | LIVE_WITNESSED | 29e5825b544a |
| 41 | 2026-12-27T12:04:53Z | Z-AI/witness/v1.0 | LIVE | 6.23 | 89 | ✓ | 93 | 19 | LIVE_WITNESSED | a8f4a76d13b2 |
| 42 | 2026-12-28T14:50:46Z | Z-AI/witness/v1.0 | LIVE | 8.11 | 92 | ✓ | 94 | 19 | LIVE_WITNESSED | a57307c9d512 |
| 43 | 2026-12-29T13:57:46Z | Z-AI/witness/v1.0 | LIVE | 6.72 | 94 | ✓ | 94 | 19 | LIVE_WITNESSED | f3ee56eb3bd1 |
| 44 | 2026-12-30T13:10:07Z | Z-AI/witness/v1.0 | LIVE | 6.55 | 96 | ✓ | 95 | 19 | LIVE_WITNESSED | 33e4a5d6a6bc |
| 45 | 2026-12-31T13:29:34Z | Z-AI/witness/v1.0 | LIVE | 6.98 | 98 | ✓ | 95 | 19 | LIVE_WITNESSED | 5a8a87ea5f92 |
| 46 | 2027-01-01T13:57:28Z | Z-AI/witness/v1.0 | LIVE | 6.96 | 100 | ✓ | 95 | 19 | LIVE_WITNESSED | f4f336d9822c |
| 47 | 2027-01-02T12:38:00Z | Z-AI/witness/v1.0 | LIVE | 6.13 | 102 | ✓ | 96 | 19 | LIVE_WITNESSED | b5f7c78dee5f |
