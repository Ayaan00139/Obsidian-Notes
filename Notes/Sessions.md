# Study Sessions

## 2026-12-06
- **Studied:** `~5h`
- **What I did:** C++ notes, CodeSync video, freeCodeCamp Go Basics (`0:00:00` → `1:27:55`)

## 2026-12-07
- **Studied:** `~7h`
- **What I did:** freeCodeCamp Go Basics (`1:27:55` → `3:40:00`) + Go calculator & matrix multiplication practice

## 2026-12-08
- **Studied:** `~5.5h`
- **What I did:** freeCodeCamp Go Basics (`3:40:00` → `5:30:00`) + Maps, Defer, Closures, Pointers, Local Devlopement

## 2026-12-09
- **Studied:** `~3.5h`
- **What I did:** freeCodeCamp Go Basics (Ch 12–15: Packages, Concurrency, Mutexes, Generics) (`05:30:00` -> `07:27:00`) + RSS Aggregator setup

## 2026-12-10
- **Studied:** `~3h`
- **What I did:** Codealong Advanced Go: Building Redis (`00:00` → `01:02:00` — Store, maps, TDD, error handling)

## 2026-12-11
- **Studied:** `0h`
- **What I did:** Nothing

## 2026-12-12
- **Studied:** `~5h`
- **What I did:** Codealong Advanced Go: Building Redis (`01:02:00` → `01:56:00` — max capacity, TTL store, interfaces, logging middleware) + OmniSearch Windows/Linux release CI


## 2026-12-13
- **Studied:** `~3.75h`
- **What I did:** Codealong Advanced Go: Building Redis (`01:56:00` → `03:11:00` — MetricsMiddleware, pointers, cloning a store, goroutines, WaitGroups, race conditions)

## 2026-12-14
- **Studied:** ~8h
- **What I did:** Finished Codealong Advanced Go (`03:11:00` → `04:15:00` — Mutex, RWMutex, Channels, Context); unified `kv-store` + `ttl-store` into one `Store` with variadic TTL, added `Incr` + `-race` tests, and added AOF persistence (`appendonly.aof` + `ReadOnBoot`). Only TCP + RESP left.

## 2026-12-15
-  **Studied:** ~5h
- **miniredis (completed):** Built interactive CLI (`-mode=cli`) with session save/truncate, concurrent TCP server (`:6379`) + RESP parser (`redis-cli` compatible), background TTL cleanup goroutine, `REPORT` command, `-h` help flag, `README.md`, and `-race` tests (`cli_test.go`, `server_test.go`, `store_test.go`).


## 2026-12-16
- **Studied:** `~8h` (`00:42` → `08:43`)
- **What I did:** `PayGrid` (Go Microservices Payments Course) — completed Episode 1 (Docker Compose with Postgres 17, Redis 8, NATS 2.11 JetStream; `cmd/wallet/main.go` with `/healthz`, `ReadHeaderTimeout`, graceful shutdown; GitHub `main` branch) and Episode 2 up to `1:02` (double-entry ledger design, `docker-entrypoint-initdb.d`, `golang-migrate`, `accounts` / `transactions` / `entries` schema, foreign key indexes, append-only ledger).

## 2026-12-17
- **Time:** 00:00 – 07:33 (~7h, incl. break)
- **Project:** PayGrid
- **Progress:** Finished Ep 2 (double-entry ledger migration, `DEFERRABLE` triggers, derived balances) & Ep 3 up to `1:46` (`sqlc`, `pgxpool`, `Store`, cursor pagination).

## 2026-12-18
- **Time:** ~00:00 – 07:07 (~7h, incl. breaks)
- **Project:** PayGrid + Portfolio fixes
- **Progress:** Finished Ep 3 (`1:46` → `2:05:17`: `inTx`, `WithTx`, `PostTransaction`, deferred balance checks, integration tests in `store_test.go` — `make test` passing); fixed `miniredis` RESP length caps & reply types (`go test -race ./...` passing); added `UtsavHub` `ControllerUser.test.js` (`npm test` 5/5 passing).

## 2026-12-19
- **Time:** ~00:00 – 06:41 (~6.5h, incl. side quests)
- **Project:** PayGrid (Ep 4) + Portfolio / Setup
- **Progress:** `PayGrid` Ep 4 up to `2:21` (`config` package: `Env`, `New`, `get`, `Invalid`, `Err`, `String`, `Required`, `OneOf`, generic `Parse`, `config_test.go`; `logging` package: `Options`, `New`, `shortTime`, `ParseLevel`, `With`, `contextHandler` + `WithAttrs`/`WithGroup`); built LinkedIn profile (About, Headline, CS50P cert, 6 Projects, 16 Skills, Education); updated GitHub `terminal.svg` + LinkedIn badge; rebuilt `metrolist-auto-pause.py` with `busctl` + Hyprland autostart.

## 2026-12-20
- **Studied:** `~40m` (skipped the 12 AM session)
- **What I did:** PayGrid  Ep 4 up to `2:25`; skipped the planned 12 AM session.

## 2026-12-21
- **Time:** 08:38 – 19:00 (incl. breaks) + 22:04 – 23:22 (~9.5h net, excl. 2h gym)
- **Project:** PayGrid (Ep 4 completed)
- **Progress:** Finished `PayGrid` Ep 4 (`2:25` → `2:55:15`): built `apperr`, `httpx` (`errors.go`, `json.go` `WriteJSON`/`DecodeJSON`, `requestid.go`, `middleware.go` `Chain`/`AccessLog`/`Recover`/`statusRecorder`), and full unit tests (`errors_test.go`, `json_test.go`, `middleware_test.go`); wired `cmd/wallet/main.go` + `wallet.go` (`loadConfig`, `httpx.Chain`, `ErrorLog`, `/readyz`, `httpx.NotFound`) and `Makefile` `run-wallet` target (`-ldflags` version); `make test` and `make run-wallet` passing. Also fixed router DNS/IPv6 issue and added `~/.config/hypr/scripts/toggle_discord_bind.py`.

## 2026-12-22
- **Time:** 16:35 – 18:37 & 22:00 – 01:00 (~5h, breaks not subtracted)
- **Project:** PayGrid (Ep 4 revision)
- **Progress:** Revised `PayGrid` Ep 4 and started ep 5 (video watched up to `3:05`).

## 2026-12-23
- **Time:** 15:00 – 18:53 & 23:05 – 01:30 (~4h 30m net, breaks subtracted)
- **Project:** PayGrid (Ep 5)
- **Progress:** Fixed and ran the `000002` wallets migration (partial unique indexes, CHECK constraint, settlement seed, index swap); started the wallet `Service` layer and fixed the `Wallet` lookup condition (`err == nil`). Night: started `Deposit`, covered request data vs `ctx`, `%v` vs `%w` for error status, keyset pagination (video watched up to `3:20`).

## 2026-12-24
- **Time:** 16:11 – 18:43, ~23:30 – 00:00 & 02:45 – 04:17 (~4h 30m net, breaks subtracted)
- **Project:** PayGrid (Ep 5 completed)
- **Progress:** Finished `PayGrid` Ep 5 (`3:20` → `3:38:59`): wallet HTTP handlers (`Register`, `HandlerFunc`, `walletID`, `limit+1` cursor pagination), fixed the `sqlc.yaml` `timestamptz` override typo, tested create / deposit / balance / entries in Postman, and wrote the handler tests (fixed the pagination check placed inside the loop; passing) and committed. Doubts cleared: why a `Store` layer, deferred balance trigger, `q` vs `s.q` in a transaction, JWT ownership check.

## 2026-12-26
- **Time:** 03:01 – 04:16 (~1h 15m)
- **Project:** PayGrid (Ep 5 exercise)
- **Progress:** Built `GET /v1/wallets?owner_id=` without hints (service, store, handler, route), verified it in Postman, added `TestListWallets` (`make test` passing), committed and pushed. Ep 6 not started yet (begins at `3:41:13`).
