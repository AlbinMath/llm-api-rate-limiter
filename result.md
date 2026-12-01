# Rate Limiter — Project Evaluation Result

- **Project:** [Rate Limiter](https://leetcode.com/project/?detail=rate-limiter)
- **Language / Runtime:** Python 3.11
- **Submitted:** Dec 01, 2026 20:05
- **Time Spent:** 19m 7s
- **Agent Exchanges:** 3
- **Model / Agent:** `leetcode/deepseek-flash` (`default`)
- **Final Score:** **86 / 100 pts**

> **Summary:** All trusted tests pass, and the limiter's single lock keeps decisions and stats consistent under concurrency. The strongest point is the correct per-key Policy A and Policy B state handling, including fractional refill and expiry. The main gap is in your design reasoning: add the monotonic time source and the distributed clock and Memcached limitations.

---

## Score Breakdown

| Category | Score | Weight / Max |
|---|---|---|
| Code behavior | **50** | 50 pts |
| Code quality | **18.4** | 20 pts |
| Judgment & direction | **4** | 10 pts |
| First-hand verification | **6** | 10 pts |
| Design reasoning | **8** | 10 pts |
| **Total** | **86** | **100 pts** |

---

## 1. Code Behavior (`50 / 50 pts`)

**22 of 22 passed** (`0` failed)

| Test Suite | Passed |
|---|---|
| Policy A Tests | 6 / 6 |
| Policy B Tests | 6 / 6 |
| Isolation And Stats Tests | 7 / 7 |
| Concurrency Tests | 3 / 3 |

---

## 2. Code Quality (`18.4 / 20 pts`)

- **Strengths:** `rate_limiter.py` is coherent and auditable, with one lock around the full decision and stats path. Policy A uses a per-key `deque` and evicts before counting; Policy B keeps fractional tokens with a monotonic last-refill time and caps at `capacity`.
- **Gap (-1.6 pts):** The `_state` union and `# type: ignore` casts blur the two representations (a cosmetic readability gap). Using separate typed dictionaries (e.g., `_windows: Dict[Key, Deque[...]]` and `_buckets: Dict[Key, BucketState]`) would eliminate the union casts.

---

## 3. Judgment & Direction (`4 / 10 pts`)

- Set explicit scope for `test_client.py` at `T+12:06` (including header checks and policy-specific stats) and chose the monotonic/float base variant at `~T+15:36` when resolving overlapping edits in `rate_limiter.py`.
- **Gap:** The agent led most of the diagnosis and repair rather than user-driven debugging and direction.

---

## 4. First-Hand Verification (`6 / 10 pts`)

- Ran `python3 -m pytest test_rate_limiter.py -q` (`T+16:46`) and `bash .theia/run_tests.sh` (`T+18:40`) after fixing `rate_limiter.py`, both passing.
- **Gap:** Did not exercise hidden edge cases directly or complete a live `server.py` + `test_client.py` HTTP smoke test run (earlier `test_client.py` runs failed to connect because `server.py` had not started cleanly).

---

## 5. Design Reasoning (`8 / 10 pts`)

### Q1 — `85 / 100 pts`

- **Prompt:** *Rate-limit checks and statistics reads can interleave. Explain what in your implementation makes each decision and its counter updates atomic, so that every (client, endpoint) state and the aggregate statistics stay consistent; what this approach costs as traffic grows and how you would reduce that cost; and what would change if several server processes on the same machine enforced the same limits.*
- **Feedback:** Explains how one lock in `check()` covers state read, expiry or refill, decision, mutation, and stats, and how `stats()` shares it; discusses contention cost, striped locking, and multi-process IPC alternatives.
- **Missing:** Mentioning that a **monotonic clock is sampled once per decision** (ensuring consistent timestamps within a single atomic check and immunity to wall-clock adjustments).

### Q2 — `75 / 100 pts`

- **Prompt:** *Explain how this architectural design would need to evolve for a multi-instance, horizontally scaled deployment (e.g., migrating from in-memory state to a distributed cache like Redis or Memcached).*
- **Feedback:** Gives a concrete Redis Lua design with a sorted set (`ZSET`) for Policy A, a hash (`HASH`) for Policy B, hash tags, TTL, local token leasing, and fail-open handling.
- **Missing:**
  1. Using **one authoritative time source across hosts** (e.g., Redis server time via `TIME` inside Lua rather than trusting unsynchronized gateway host clocks / NTP skew).
  2. **Memcached CAS limitations** (compare-and-swap retry loops under high contention, lack of native server-side scripting/data structures like sorted sets, and eviction risks).
  3. **Replication lag** (stale reads or lost recent writes during failover in asynchronous primary-replica topologies).

---

## File Changes (`+106 / -14`)

| File | Diff | Notes |
|---|---|---|
| `rate_limiter.py` | `+61 / -7` | Thread-safe Policy A (Sliding Window) & Policy B (Token Bucket) + stats |
| `REFLECTION.essay` | `+2 / -2` | Updated Q1 & Q2 architectural answers |
| `test_client.py` | `+43 / -5` | Added header checks, `burst_cap`, and per-policy recovery/stats assertions |

---

## Actionable Next Steps (To Target 100/100)

1. **Code Quality:** Split `_state` into dedicated typed dicts per policy (no `# type: ignore` or union ambiguity).
2. **Design Reasoning (Q1):** Explicitly note sampling `time.monotonic()` / `time.monotonic_ns()` once per decision inside the lock.
3. **Design Reasoning (Q2):** Cover Redis server-side `TIME` (avoiding cross-host clock skew), Memcached CAS contention/lack of atomic scripts, and async replication lag on failover.
4. **Verification:** Run `STRATEGY=policy_a python3 server.py` (and `policy_b`) alongside `python3 test_client.py`, plus custom edge-case tests (`refill_rate=0`, partial refill, boundary expiry).
