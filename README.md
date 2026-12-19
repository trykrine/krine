<div align="center">

<img alt="Krine: Engineering judgement for real production. Diagnose. Review. Deploy." src="docs-lite/hero.svg" width="100%">

<img alt="Read the logs. Trace the bug. Review the diff. Ship the fix." src="docs-lite/tagline.svg" width="100%">

<a href="https://www.trykrine.com"><img alt="Start today's Daily Bug" src="docs-lite/cta.svg" width="460"></a>

[**Website**](https://www.trykrine.com) &nbsp;·&nbsp; [Instagram](https://www.instagram.com/krine_official) &nbsp;·&nbsp; [X](https://x.com/trykrine) &nbsp;·&nbsp; [Join the team](#join-the-team)

![free](https://img.shields.io/badge/practice-free-2BDC94?style=flat-square) ![web](https://img.shields.io/badge/web-Next.js-ffffff?style=flat-square&logo=nextdotjs&logoColor=black) ![api](https://img.shields.io/badge/API-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![db](https://img.shields.io/badge/database-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)

<br>

<img alt="3 arenas, 90 second daily bug, 10 levels, 40 badges" src="docs-lite/stats.svg" width="100%">

</div>

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## Why Krine exists

> **Engineering is judgement, not algorithm trivia.**

Most coding platforms test one thing: writing a fresh function in a blank file. Real engineering work rarely starts there. It starts with a log, an alert or a pull request in code someone else wrote. **Krine is built around that work.**

<img alt="A blank coding-test file versus a real Tuesday incident: alert, logs, hotfix review, safe fix" src="docs-lite/versus.svg" width="100%">

### We practise one skill. The job asks for another.

Coding platforms and hiring tests lean heavily on writing new code from scratch. That skill matters, but it is a small slice of the week. The bigger slice is reading, debugging and reviewing code that already exists, and almost nobody practises it on purpose.

| The usual test | The job, and Krine |
|---|---|
| Write a function from a blank file | Work inside code that already exists |
| A puzzle you will rarely meet at work, solved from zero | Read a production log and find the root cause |
| Clean input, one right answer, a hidden test that says pass or fail | Review a pull request and point to the line that will break |
| Rewards recalling tricks over reading, tracing and judging code | Choose the patch that is safe to ship, not just one that compiles |
| Experienced engineers who don't grind puzzles get filtered out | See a breakdown of skills, not a single pass or fail |

### Look at an ordinary engineering week

<img alt="An ordinary engineering week. Most tasks are reading, reviewing and debugging. Only a few are writing new code." src="docs-lite/week.svg" width="100%">

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## So Krine practises the rest of the week

Every challenge follows the same three steps an engineer takes when something breaks. Each step unlocks after the one before it, just like on call.

<img alt="Product tour: home, Bug Hunt, PR Arena, Ghost Duel, profile and roadmaps" src="docs-lite/tour.svg" width="100%">

<img alt="Bug Hunt, PR Arena and Ghost Duel" src="docs-lite/arenas.svg" width="100%">

| | What you do | Where |
|---|---|---|
| **1. Diagnose** | Read the live log and the stack trace. Pick the real root cause from the plausible ones. | Bug Hunt and the Daily Bug |
| **2. Review** | Find the exact line that fails, or review a pull request and flag the risky change. | Bug Hunt and PR Arena |
| **3. Deploy** | Choose the patch you would actually ship. Safe and correct beats clever. | Every incident ends here |

**Bug Hunt.** One incident, three steps, about 90 seconds for the Daily Bug. You can open only 3 of 5 evidence sources (the same limit for everyone), and your first attempt is the one that counts.

**PR Arena.** You get the ticket, deploy context, CI checks, discussion and a GitHub-style diff. Point at the exact lines, name the flaw, and make the call: approve, request changes or block. Then production plays your decision out before the verdict.

**Ghost Duel.** Race another engineer's recorded solve, whenever suits you. No lobby, no waiting.

**Programming Docs.** Learn the concept behind the bug you just fixed.

<img alt="Production replay: pipeline, error rate and event feed" src="docs-lite/pipeline.svg" width="100%">

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## Try one right here

A real Bug Hunt incident, in about 90 seconds. No account needed.

> **SEV-2 · order-service · production**
> After a deploy, a few customers report seeing someone else's order history. The cache was hit, the request looked normal, and the wrong user's data came back.

**Evidence: logs**

```text
14:02:11 INFO  GET /api/orders user=4471 -> cache MISS key=orders
14:02:11 INFO  GET /api/orders user=4471 -> 200 (12 orders), cached key=orders
14:02:13 INFO  GET /api/orders user=8810 -> cache HIT  key=orders
14:02:13 INFO  GET /api/orders user=8810 -> 200 (12 orders)
14:02:14 WARN  user=8810 opened order A-55120, owner=4471
14:02:19 ERROR support ticket #6031 "I can see someone else's orders"
```

**Evidence: code**

```java
@Service
public class OrderService {

  @Cacheable(value = "orders", key = "'orders'")
  public List<Order> findOrders(Long userId) {
    return repo.findByUserIdOrderByCreatedAtDesc(userId);
  }

  @CacheEvict(value = "orders", allEntries = true)
  public Order place(Long userId, Cart cart) {
    return repo.save(Order.from(userId, cart));
  }
}
```

**Your turn.** Where is it failing? What went wrong? Which log line proves it?

<details>
<summary><b>Show the diagnosis</b></summary>
<br>

- **Where:** the cache.
- **What went wrong:** a key collision. The cache key is the constant `'orders'`, so every user shares one cache entry.
- **Proof:** log line 5. User 8810 opened an order owned by 4471, served from the entry user 4471 cached.
- **The patch to ship:** `key = "#userId"`, so each user gets their own entry. Switching the cache off would also stop the leak, but it hides the cause and costs you the cache.

</details>

This is one of the incidents in the Daily Bug. [Play the next one on Krine →](https://www.trykrine.com)

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## What we believe

<img alt="Production first. Judgement over recall. One signal for both sides." src="docs-lite/principles.svg" width="100%">

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## Who it is for

| For developers | For companies (coming later) |
|---|---|
| **Practise the job you will actually do.** A new Daily Bug every day, pull requests to review and duels to race. Free to play, and every solve earns K-Bits. | **Hire on how people debug, not what they memorised.** Assess candidates on real incidents and pull requests, then compare them on one clear report each. |

## Practice stays free

No subscriptions. No single-number verdicts. No trick puzzles. Developers play for free and can top up K-Bits when they want extras.

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## Roadmap

<img alt="Roadmap: now, next and later" src="docs-lite/roadmap.svg" width="100%">

<sub>The roadmap shows our current plans. It can change.</sub>

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## How it is built

- **The server is the judge.** The client never decides correctness, time taken or XP. Answers, traps and accepted ranges are not sent to a player until they have earned the reveal.
- **Additive migrations.** Every schema change is a new Flyway migration with nullable columns, so older content keeps working.
- **Evidence, not verdicts.** Where Krine shows a skill breakdown, it shows evidence and leaves the decision to people.

```mermaid
flowchart LR
  W[Next.js web app] --> API[Krine API]
  A[Admin tools] --> API
  API --> DB[(PostgreSQL)]
  API --> P[Payments]
  API --> M[Email]
  A -. read-only PR import .-> G[GitHub App]
```

<img alt="Built with Next.js, Java 22, Spring Boot, Spring Security, PostgreSQL, Hibernate, Flyway, a GitHub App, Razorpay and Cloudinary" src="docs-lite/stack.svg" width="100%">

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## FAQ

<details>
<summary><b>Is Krine free?</b></summary>
<br>
Yes. Practice is free: no subscriptions, no single-number verdicts, no trick puzzles. Every solve earns K-Bits, and you can top them up if you want extras.
</details>

<details>
<summary><b>How long does a challenge take?</b></summary>
<br>
The Daily Bug is one incident in three steps, about 90 seconds. PR Arena reviews take longer because you read a whole pull request.
</details>

<details>
<summary><b>Do I have to write code?</b></summary>
<br>
Not today. You diagnose the cause, point at the line, and choose the patch you would ship. A sandbox tier, where you write and run your own fix, is on the roadmap.
</details>

<details>
<summary><b>What is Ghost Duel?</b></summary>
<br>
You race another engineer's recorded solve of the same incident. There is no lobby, so you never wait for anyone to be online.
</details>

<details>
<summary><b>Who writes the incidents and pull requests?</b></summary>
<br>
Admins with real engineering experience, reviewed by hand. If that is you, see <a href="#join-the-team">Join the team</a>.
</details>

<details>
<summary><b>Is there a version for companies?</b></summary>
<br>
It is planned for later: assess candidates on real incidents and pull requests and compare them in one clear report each. It is not part of the first launch.
</details>

<p align="center"><img src="docs-lite/divider.svg" width="100%" alt=""></p>

## Join the team

Krine's content is written by admins who have real engineering experience. If that is you, we would like to hear from you.

| Role | What you would do |
|---|---|
| **Arena admin** | Write Bug Hunt incidents and PR Arena pull requests |
| **Docs admin** | Write and maintain programming docs and learning roadmaps |
| **Blog admin** | Write posts and changelog entries |

**Applications open soon.** Follow [@trykrine](https://x.com/trykrine) on X to hear first. Every application is reviewed by hand.

## Contributing and security

Found a wrong fact, or have an idea for an incident or a PR? Open an issue and **do not include personal details**. Report security problems privately to **security@trykrine.com**, never in a public issue.

This repository is the public home of the Krine product overview. The screens in the tour come from the product design and use sample data.

<a href="https://www.trykrine.com"><img alt="Better engineering starts with better signals. Start your first incident." src="docs-lite/closing.svg" width="100%"></a>

<div align="center">

[www.trykrine.com](https://www.trykrine.com) &nbsp;·&nbsp; © 2026 Krine. All rights reserved.

</div>
