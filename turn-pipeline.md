# Конвейер хода: 22 стадии (`TURN_PIPELINE.svg`)

> Отдельный подробный лист по стадиям обработки одного хода игрока.
> Порядок стадий — реестр `Pipeline.stages()` (`internal/turn/stages.go`).
> Текстовое описание конвейера: [Описание архитектуры](architecture-description), §5.2.

[TURN_PIPELINE.svg](TURN_PIPELINE.svg) — векторная схема (3400×2050). Клик
открывает оригинал: в браузере он увеличивается колесом мыши / `Ctrl +` без
потери качества — читайте по стадиям на любом зуме.

![](TURN_PIPELINE.svg)

## Что внутри

22 стадии в порядке реестра `Pipeline.stages()` (`internal/turn/stages.go`),
змейкой слева направо. У каждой стадии: номер, функциональное название, файл
(`returnStage · stages.go` и т.д.), вход → что делает → **что пишет в
`TurnState`** с реальными типами:

1. **return** — продвижение мира за паузу 1:1 → `AbsenceReport{FatesAdvanced, DeferredFired}`, `AbsentFor`
2. **cut** — резка на сегменты, `Embedder.Embed` → `Cut{Segments, Whole, Words}`, `TurnID`
3. **troupe** — состав сцены → `Roster{NPCs, Places}`, `Troupe`
4. **secret** — секреты лиц → `[]AssignedSecret` (флаги не меняет)
5. **tools** — инструменты героя → `HeroTools{Tools[], LastEventID}`
6. **prepath** — гипотеза намерения, настроение, рамка, биндер → `Prepath{Intent, Mood, Frame, Preselect, Template, Prompt}`, `HypothesisLemmas`, `Bindings`, `ChapterClosed`
7. **scene** — граница сцены/арка → `SceneBoundary`
8. **composition** — скоринг без LLM (бюджет 100 мс) → `Composition{FamilyPrimary, …}`
9. **confirm** — два голоса: словарь ≥0.6 / вектор cos ≥0.75 → `Confirmation{Decision, DictMatch, Cosine, Disagreement}`
10. **select** — Пи́ла советует (`SawRecommendation` 1/2/0), Селектор решает → `Path`, `SelectorDecision`, `WillHook`
11. **feedback** — дизлайки: мягкая регенерация / откат → `FeedbackPlan{Level, Streak, SceneID, Reason, Rollback}`
12. **execute** — стрим через `OnChunk` или банк → `Reply`, `Degraded/DegradeReason`, `Candidates[]SedimentCandidate`
13–22 (зелёные) — `timejump`, `safety` (fallback), `digest`, `position`,
`death`, `finale`, `commit` (транзакция core + постановка sediment/колец в
очередь), `body_stats`, `psychotype`, `audit`

Снизу — плашки входа (`TurnInput{SessionID, PlayerText, At}`) и выхода
(`TurnOutput{ReplyText, Path, Degraded, LatencyMS}`) и инвариант: ошибка
стадии ≠ провал хода, деградация помечается, ответ всегда доставляется.
