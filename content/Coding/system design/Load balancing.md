---
title: Load balancing
date: 2026-12-22
tags:
  - loadbalancer
  - system-design
type: note
status: draft
source: https://learnsystem.design/learn/scaling-a-service/load-balancing/
publish: "false"
---

## Why queues form

### One server is a ceiling

A server can finish only so much work per second. past that point the requests
wait and a request that waits is a slow request. So you add servers and now you
need a rule for which request goes where. That rule is load balancer.

### arrivals are not evenly spaced

Requests dont arrive in a neat line. They arrive at random, sometimes in the
same instant, sometimes none for a while Requests also differ in const.Most are
cheap and few are expensive. When an expensive one starts on a server,
everything queued behind waits. The lab controls how uneven the cost is with the
service-time variace setting.

Two facts togather causes the trouble.Arrival are bursty, and server works
through its queue one request at a time.A burst that lands on one server stays
there.

> [!NOTE]
> Random assignment evens out only on average. Over any short window one server
> gets more arrivals than its share while another gets fewer, and a server with
> extra arrivals cannot lend work to the idle one. Capacity is enough in total
> but not where the burst landed.

## Four ways to pick a server

### The decision

A balancer makes one decision per request: which server gets it. The strategies
in how much they look at before deciding

#### Round robin

It's is the next server in the fixed order. It doesnot look at the queues at
all.

#### Random

A random server. It also ignores the queues.

#### Power of two choices

Pick two servers at random, compare their queues,take the shorter. Two lookups
steer the request away from the worst queues.

#### Least connections

Look at every server and take the shortest queue. Best placement, but it needs a
fresh count from all of them for every request.

### What each strategy needs

Round robin keeps a counter and walks through the servers in order. It needs no
information about the servers, and it spreads request counts perfectly evenly.
But it counts requests, not work. If requests differ in cost, or servers differ
in speed, even counts are not even load.

Random is the same idea with a coin flip instead of a counter. It needs nothing,
and it has no memory, so it cannot avoid a server it just overloaded.

Least connections asks every server how many requests it has right now and picks
the smallest. It reacts to real load, including slow servers and expensive
requests. The price is a fresh count from every server before every decision.
With many servers or many balancers, that is a lot of coordination, and the
counts go stale the moment they are read.

Power of two choices picks two servers at random and takes the shorter queue. It
asks two servers, not all of them. The idea comes from research on balls and
bins, where a second random choice turns out to be worth far more than the cost
of one extra lookup. The sources listed at the end of this lesson go through the
proof.

> [!Note] The Key trade

> The more a strategy knows about current request, the better it places reuqests
> Power of two choices sits in a useful spot: nearly all the benefits of knowing
> every queue, for the price of knowing two.

### Why light load hides a bad balancer

| Strategy             | p99 latency |
| -------------------- | ----------- |
| Random               | 5.67 t      |
| Round robin          | 49.6 t      |
| Power of two choices | 16.4 t      |
| Least connections    | 12.2 t      |

Round robin has a better median than random (3.5 tmeasured against 5.7
tmeasured), because it spreads arrivals evenly. At p99 the two are close. A
plausible reason is that the tail here is made by long requests blocking the
queue behind them, and round robin does nothing about that. Queue-aware
strategies cut the tail by a large factor. Power of two choices gets most of the
way to least connections while asking two servers per request.

#### Light load hides the problem

At 0.40 of capacity the same experiment gives random a p99 of 16.5 t against 8.9
t for power of two choices. The gap is still there but much smaller than at high
load. if you only benchmark a lightly loaded system you will conclude the
strategy doesnot matter.

#### Unequal servers

Round robin is perfectly fair in request count, which is wrong thing to be fair
about when servers differ in speed. With the speed spread raised to 0.30, round
robin's p99 after a short run is 87 t and after a run four times longer it is
266 t. It keeps rising because the slowest server is recieving more work than it
can finish, so its queue never stops growing. Power of two choices under the
same coditions reads 18 t and then 18 t. it adapts because a slow server's queue
is longer and it loses the comparision.

> [!Note] A number without a run length is half number

> A tail percentile for a system that is not a steady state depends on how long
> you measered. Always say how long the run was, and check whether the number is
> still moving.

#### What no strategy fixes

Past capacity, nothing helps. At an arrival rate of 9.43 per t against a
capacity of 7.86 per t, least connections finishes 7.89 per t. Throughput sits
at the capacity, and the rest of the work piles up in the queues. The fix there
is more servers, less work or shedding load.

#### Stale information

Queue-aware strategies rely on queue counts beign fresh. If many balancers act
on the same old numbers, they can all send their next request to the same
apparently quiet server at once. Power of two choices softens this because each
balancer looks at a different random pair. The simulator keeps one balancer with
perfect information, so it doesnot show this failure. It is a real one, and
worth knowing for interviews.

#### Why the tail matters

A single user request often fans out to many servers and waits for the slowest
answer. Then the tail of each server decides the typical user experience.
