# Project Schedule (Dec 11 - Dec 18, 2026)

Report due **Friday, Dec 18**. Six working days (Dec 11-16), Dec 17 is buffer, target submission Dec 17.

Workflow: one branch + pull request per day (split into more PRs if a day gets large). Each PR body summarizes the day's work and results. PRs are merged into `main` by the author.

Page budget (solo, 10-12 pages): Intro 1.5, Background 2.5, Problem 0.5, Methods 1.5-2, Experiments 1, Results 2, Analysis 1.5, Conclusion 0.75, plus references.

---

## Day 0 - Thu Dec 10 (tonight): setup
- [x] Repo scaffold, README, `.gitignore`, paper skeleton, bibliography
- [x] LaTeX toolchain installed; skeleton compiles
- [x] GitHub repo created and pushed
- [x] Design decisions settled (rules, agents, state, betting, grid, metrics)

## Day 1 - Fri Dec 11: simulator engine (`day1-engine`)
Built on top of the open-source py21 engine, with corrections in `src/blackjack/table.py`.
- [x] House rules (S17, 3:2, DAS, split to 4 hands, one card on split aces) and payout tests
- [x] Fix: a natural tied a dealer who drew to 21
- [x] Fix: ace + ten after a split was treated as a natural, so the dealer did not draw
- [x] Betting sees only the count from before the round is dealt
- [x] Fix: the Hi-Lo count ignored aces
- [x] Shuffle the discards when the shoe runs out mid-round
- [x] Infinite deck; decks remaining visible to agents
- [x] Speed test on 10 processes, 6 decks: 185k / 63k / 37k rounds per second with 1 / 4 / 7 players

## Day 2 - Sat Dec 12: baselines + validation (`day2-baselines`)
- [ ] Basic strategy chart (hard / soft / pairs) for S17 DAS (py21 ships the H17 chart)
- [ ] Random agent; Hi-Lo agent = basic + Illustrious 18 (no insurance)
- [ ] Betting rules: flat, Martingale ($25 base, $1,000 cap, reset rule), Hi-Lo spread (1-8 units)
- [ ] **Validation:** basic-strategy house edge at 6D within published range; cross-check vs Gymnasium (infinite deck, hit/stand)
- **Paper:** Problem Statement draft, moved from Day 1 (rules, observation, objective)
- **Paper:** Methods - simulator section + "simulators surveyed" paragraph (answers Writing 3 feedback)

## Day 3 - Sun Dec 13: Monte Carlo learner (`day3-mc-learner`)
- [ ] State encoding: (total 4-21, dealer up-card, usable ace, TC bin x7, decks-remaining bin x3) -> 7,560 states x 3 actions
- [ ] Every-visit MC control, incremental averages, eps 1.0 -> 0.05 over first 80%; splits from chart; flat bet in training
- [ ] Greedy frozen policy for evaluation; unvisited cells fall back to basic strategy; log coverage
- [ ] Sanity run: infinite deck learned policy approximately matches basic strategy
- [ ] Kick off training for all 15 table setups (5M hands each), in the background / multiprocessing
- **Paper:** Methods - agents, state representation, Q-table size (answers Writing 3 feedback)

## Day 4 - Mon Dec 14: experiments (`day4-experiments`)
- [ ] Experiment runner from configs (seeded, common random numbers across agents)
- [ ] Main runs: 4 agents x 3 betting rules x 15 table setups, 400 sessions each of up to 5,000 rounds from $10,000. The same rounds give both the average result (EV) and the bankroll results, P(profit) and P(ruin)
- [ ] Once the results look right: add 600 more sessions per setup overnight (1,000 total)
- [ ] Side experiment: first vs third base, 6D / 7 players
- [ ] Results to `results/*.csv`; plotting scripts to `figures/`
- **Paper:** Experimental Design section

## Day 5 - Tue Dec 15: results + writing (`day5-results`)
- [ ] Final figures: EV vs decks (per agent), EV vs players, bankroll distributions, learned-vs-basic policy heatmaps
- [ ] Results section with tables (EV +/- 95% CI, win/push/loss %)
- [ ] Introduction expanded from Writing 3; Background revised from Writing 4 (incorporate feedback)

## Day 6 - Wed Dec 16: analysis + polish (`day6-paper`)
- [ ] Analysis section (what the learner uses the count for; where it beats/loses to Hi-Lo; deck/player effects)
- [ ] Conclusion + future work (learned splits/betting, insurance, players joining/leaving)
- [ ] Abstract; AI-use disclosure; README "Reproducing results"
- [ ] Full-paper check (see below)

## Day 7 - Thu Dec 17: buffer + submit
- [ ] Final proofread, compile, submit PDF + repo link

---

## Pre-submission checklist (zero-grade rules)
- [ ] Written in LaTeX, submitted as **PDF** (not zip)
- [ ] Explicit sections (not one long essay)
- [ ] Author name on the paper
- [ ] Every `\cite{}` placed in the sentence it supports; no orphaned citations
- [ ] No "I" statements; objective voice; no contractions
- [ ] 10-12 pages
- [ ] Generative AI disclosure included
- [ ] Repo link in paper/submission; repo public and pushed
