# Seven Days of Silence: What Actually Breaks in a Crypto Tick Collector

Writing a market data collector is a weekend project. Operating one is not.

The weekend version is genuinely easy. Open a websocket, subscribe to a trades channel, append rows to a file. It works immediately, which is the problem, because everything that follows will look like it is still working long after it has stopped.

I run a collector against Hyperliquid: every traded pair, every tick, continuously, into date-partitioned Parquet. Roughly 180 instruments in the registry. Nobody sells this history. Tardis covers the major venues and does it well, but for a venue this young the practical options are collect it yourself starting today, or do without. There is no way to buy back the days you did not record.

That constraint changes how you think about failure. A dropped hour in a monitoring system is an annoyance. A dropped hour in a tick archive is permanent. You cannot backfill what the exchange never offers to replay.

What follows is not a build guide. It is the list of things that broke, in the order I found them, and most of them were invisible from the outside.

## The connection that was alive for seven days and delivered nothing

This is the one that still bothers me.

The collector ran. The process was up. The connection state read as open. Reconnect events were not appearing in the journal, which I read as good news. Data volume for one segment had been flat at zero for seven days, and I found it by accident.

The cause is structural, and it is worth understanding because it applies to every long-lived stream you will ever write. The read loop waits for the next message. If the server stops sending but never closes the socket, no exception is raised. Not after a minute, not after a week. The loop is doing exactly what you told it to do: waiting.

The analogy I keep coming back to is a phone left off the hook. The line is engaged. Nobody hung up. There is simply nobody talking, and no part of the telephone system considers this an error.

An external watchdog that restarts a dead process will not catch this, because the process is not dead. The fix has to live inside the read loop: a maximum tolerable silence, after which you treat the connection as failed regardless of what its state flag claims.

**The general lesson: the absence of errors is not the presence of data.** Alert on throughput, never on error count.

## The empty except that made the problem unfindable

Related, and more embarrassing.

The disconnect handler caught its exception and did not print it. Not a truncated message, not a generic string. Nothing. The variable holding the exception went unused.

For a full day the journal showed zero errors during a period with real, repeated disconnections. We treated the symptom with restarts, because the cause was physically incapable of reaching the log.

Every codebase has one of these. It is usually written during a debugging session, when the exception text is noisy and you silence it to see something else, and then it survives into production because it never breaks anything visibly. It just quietly removes your ability to diagnose the thing it is catching.

## The replay buffer that doubles your volume

Here is a trap specific to reconnecting streams, and it is the one most collectors get wrong.

When you resubscribe after a disconnect, Hyperliquid sends you a buffer of recent trades. This is helpful behaviour. It is also how you end up with inflated volume, a broken cumulative delta, and duplicate rows sitting in an archive you will be querying for years.

A naive collector counts those trades a second time. Nothing errors. Nothing looks wrong. The numbers are simply larger than reality, and you will not notice until someone compares your dataset against the exchange and asks why your volume is higher.

The fix is a ring of recently seen `(coin, trade_id)` pairs, sized generously, oldest evicted. We hold two hundred thousand keys and count every rejection under a named counter, `trade.dup_replay`. Named counters matter more than they sound: when you have a dozen reasons a row might be discarded, an aggregate "dropped" number tells you nothing, and you will eventually need to answer "is this normal or is something new happening."

There is a second-order problem hiding inside the first. Those replayed trades carry event timestamps from the past. If you feed them into your latency percentiles, you will see phantom lag of ten seconds and go hunting for a network problem that does not exist. We set a sanity ceiling on measured latency and account for anything beyond it separately, as subscription buffer rather than delay.

One more small thing in the same family: trades arriving with a trade id of zero are dust. They are not real fills, and if you keep them your cumulative delta will silently drift out of parity with the exchange's own history.

## Money is not a float

This one came from a sibling collector on a different chain, and it produced the most spectacular numbers I have seen in production.

Trade size was being derived by summing balance changes. On an honest trade those changes cancel to zero. In floating point, they cancel to something like `1e-13`.

That residue passed every validity check as a legitimate size. Price was then computed as value divided by size, which is a real number divided by a rounding artefact, which produces prices with twelve digits. Forty-two percent of instruments were showing figures in the trillions.

The fix is the one every payments engineer already knows and every data engineer learns the hard way: **subtract in integer base units, divide by decimals exactly once, at the very end.** Never subtract monetary quantities as floats. The error does not stay small. It becomes a denominator.

## Self-healing that hides the disease

We had an external watchdog restarting the collector when the stream went quiet. It worked. Data resumed. Nobody was paged.

It also meant that for a stretch of time, a real underlying bug was being papered over several times a day, and the system reported itself as healthy the entire time. From the outside, continuous restarts and continuous uptime are indistinguishable.

If you have automatic recovery, count how often it fires and treat that count as a first-class metric. A watchdog that never triggers and a watchdog that triggers forty times a night produce the same graph on every dashboard you have, which is the problem.

## Three principles that make monitoring actually work

We run around forty checks across two hosts, with a heartbeat written every window. Email goes out only on state change, not on a schedule. Three ideas do most of the work.

**No email does not mean fixed.** Silence from a monitoring system is ambiguous: either everything is fine, or the monitor died, or the mail stopped sending. A once-daily "everything is alive" summary resolves the ambiguity. If that summary fails to arrive, the monitor itself is the incident. It is a dead man's switch for your own watchdog.

**Split alerts by cost of error, not by severity label.** Things that are expensive and unambiguous, meaning stream liveness, mail delivery, billing, certificate expiry, fire on the first failed check. Things that flap fire only after two consecutive failures. A single hysteresis setting applied to everything means either you drown in noise or you delay the alerts that actually matter. Those are different problems and they need different thresholds.

**Green connection with zero data gets its own check.** This is the seven-day failure again, promoted to a first-class alarm. Every layer reports healthy, the pipeline is empty. If you monitor only liveness, this class of failure is invisible by construction.

## What we deliberately do not do

An empty interval stays empty. If no trade occurred in a 100ms bucket, there is no bar. The grid resolution is a statement about precision, not a promise that every cell contains something.

Forward-filling looks better on a chart and lies. It draws volume where no volume existed and turns a gap in reality into a flat line that a backtest will happily trade against. Someone will eventually ask you to add it because their charting library expects a continuous series. The correct answer is to fill at read time in their code, not at write time in yours, because once you have written a synthetic bar into an archive you have contaminated it permanently.

Similarly: lost data during a disconnect stays lost. There is no time-range replay on this venue, so there is nothing honest to backfill with. Marking the gap is the only correct behaviour. Interpolating across it would be worse than useless, because a hole you can see is a known unknown, and a smooth line covering a hole is a mistake you will never find.

## The compression trade nobody warns you about

We compress with zstd at level 15, chosen for density. It is meaningfully tighter than the fast options and the storage saving compounds every single day.

The cost shows up somewhere unexpected. At that level, compaction pegs a core. On a box where the same core is also receiving live data, the compactor will starve the collector, and you will lose messages during exactly the window when you are trying to be efficient about storing them.

The fix is unglamorous: a hundred millisecond pause between partitions during compaction. Ingest always gets the CPU. It costs a little wall-clock time on the compaction job and it means the thing that cannot be recovered, live data, always wins against the thing that can be retried.

More generally, keep the process that writes and the process that uploads separate. Network latency on upload should never be able to touch ingest.

## The boundary problem in windowed writes

A subtle one to close on.

If you flush on a wall-clock timer, a bucket that straddles the boundary gets cut in half. You end up with two partial bars carrying the same timestamp in adjacent files, and if you concatenate naively you get duplicate rows in your final dataset.

Merging them correctly is not one rule, it is several applied per column type. Open takes the first value. High takes the maximum, low the minimum. Close takes the last. Flow quantities sum. Book state takes the last non-empty snapshot. Anything derived has to be recomputed from the merged base rather than averaged, because the average of two derived values is generally not the derived value of the merged input.

Get this wrong and the damage is quiet. Your dataset has duplicate timestamps at regular intervals forever, and nobody notices until an analysis produces a result that is off by an amount nobody can explain.

## Closing

None of this is exotic. There is no distributed systems theory here, no clever algorithm. It is a list of ordinary mistakes that share one property: they do not raise exceptions.

That is the whole difficulty of running a collector. The failure modes that matter are not crashes. Crashes are easy, a crash announces itself and a supervisor restarts it. The failures that cost you are the ones where every indicator reads green and the archive quietly stops being true.

If you take one thing from this: build your monitoring around what arrived, not around what failed. Count the rows. Alert on the absence of rows. Everything else is downstream of that.
