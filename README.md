<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/intelligence-field.png">
    <img src="./assets/intelligence-field.gif" alt="" width="100%">
  </picture>
</p>

<div align="center">

# Haily Stevens

**Engineering the systems behind intelligent software.**

</div>

I build software that turns structured data into searchable offline manuals. I’m exploring how AI agents can help maintain them and where to draw the line on autonomy.

**What does an AI agent have to prove before it can change a manual on its own?**

<p align="center">
  <a href="#the-second-pen">The&nbsp;failure</a> ·
  <a href="#resolving-a-reference">Lookup</a> ·
  <a href="#where-the-agent-stops">Authority</a> ·
  <a href="#the-missing-reply">Recovery</a> ·
  <a href="#six-seconds-worth-finding">Scaling</a> ·
  <a href="#the-first-offline-launch">Offline&nbsp;use</a>
</p>

## The second pen

Imagine an AI agent repairing a broken link in the manual for the P1, a fictional pen plotter. The new link opens, the heading reads *Align the pen*, and the link checker reports success.

The first instruction says **“Select pen 2.”**

The P1 has one pen.

<p align="center">
  <img src="./assets/plotters.png" width="680" alt="The P1 plotter has one pen. The P2 has two.">
</p>

The agent picked the P2 procedure. Both machines use the same heading, and the checker did its job. The release process mistook **reachability** for **applicability**.

When a defect turns up late, I ask which earlier check had enough information to catch it. The software that builds the manual knows which machine the release covers. That’s where I’d enforce the rule.

## Resolving a reference

The file moved, but the source still names procedure `CAL-17` and step `zero`. The P1 release manifest pins that procedure to revision 4. The lookup key is `(P1, 4, CAL-17, zero)`.

<p align="center">
  <img src="./assets/resolution.png" width="680" alt="All three candidates contain CAL-17, step zero. P2 revision 4 is for another machine. P1 revision 3 is out of date. Only P1 revision 4 matches the requested key.">
</p>

With that key, I can skip the model. **An automatic repair requires exactly one matching destination.** If the catalog returns none, the target is missing. If it returns several, the reference is ambiguous. Both cases stop the repair.

If the only clue is *align the pen*, I’d ask the model to rank plausible passages and show the source behind each suggestion. The editor decides which procedure the author meant.

<details>
<summary><strong>Try it in Python</strong> · Two pages claim the same ID</summary>

Assigning `index[key] = path` twice silently replaces the first value. A set keeps conflicting paths visible and ignores repeated copies of the same mapping. This example assumes the catalog has already resolved aliases to canonical paths.

```python
def resolve(rows, key):
    paths = {path for ref, path in rows if ref == key}
    if len(paths) != 1:
        raise LookupError(f"{len(paths)} destinations")
    return next(iter(paths))


p1 = ("P1", 4, "CAL-17", "zero")
p2 = ("P2", 4, "CAL-17", "zero")
old = ("P1", 3, "CAL-17", "zero")

other = [(p2, "p2/align#zero"),
         (old, "v3/align#zero")]
valid = other + [(p1, "p1/align#zero")]
conflict = valid + [(p1, "p1/setup#zero")]

for rows in (other, valid, conflict):
    try:
        print(resolve(rows, p1))
    except LookupError as error:
        print(error)
```

The three runs print `0 destinations`, `p1/align#zero`, and `2 destinations`. This example scans the catalog for each lookup. For a full manual I’d build a dictionary of sets once per release.

</details>

## Where the agent stops

The agent reads version 12 of a draft page. While it works, an editor corrects the link and saves version 13. Even an otherwise valid repair could now overwrite the editor’s work.

<p align="center">
  <img src="./assets/authority.png" width="680" alt="The agent read version 12 of the source page. The editor saved version 13. A write conditional on version 12 fails and preserves the editor’s change.">
</p>

The agent can request a change to one link in a draft. The publishing service checks the target against the approved manifest, then writes the change **only if the page is still at version 12**. The agent has no permission to change the manifest or publish a release.

This is **optimistic concurrency control**. The version check and the write happen in one atomic operation. Doing them separately would leave time for another edit to slip through. Here the service rejects the stale request and preserves version 13.

## The missing reply

On another run, the worker handling the repair records its intended edit, sends the request, then crashes. On restart, the log still says *pending*. Two different histories fit that one word.

<p align="center">
  <img src="./assets/recovery.png" width="680" alt="A lost request leaves the page unchanged. A lost reply can leave the page updated. In both cases the job log still says pending.">
</p>

Before retrying, I’d read the stored page.

- **The intended link is present.** Verify it against the release and finish the job.
- **The original version is unchanged.** Allow one more conditional write.
- **The page changed and the link still needs repair.** Stop for review.

The page tells me whether the desired result is in place. To know *who put it there*, I’d record the request ID and the writer’s identity in the same transaction as the change.

## Six seconds worth finding

Suppose the manual takes 96 seconds to build on one worker. Of those, 32 seconds must run in sequence. The remaining 64 split evenly across workers. Starting with eight workers, would you double the worker count or eliminate a duplicate six-second scan in the serial stage?

<p align="center">
  <img src="./assets/build-time.png" width="680" alt="Illustrative rebuild times. Eight workers take 40 seconds. Sixteen take 36 seconds. Eight workers with a redundant six-second scan removed take 34 seconds.">
</p>

Doubling the workers saves **four seconds**. Reusing the scan result saves **six**. I’d reuse it if both scans read identical inputs and enforce identical rules. A scan of the finished package earns its place because packaging itself can break a link.

The first two bars apply [Amdahl’s law](https://cvw.cac.cornell.edu/parallel/efficiency/amdahls-law) to a fixed workload. Build time in seconds is `32 + 64 / workers`. The third bar cuts the serial part to 26 seconds. These illustrative times assume ideal parallel scaling and no coordination overhead.

## The first offline launch

I’d keep the model on the publishing side. Once the guide ships, the reader should be able to follow that link without a model, an account on the build server, or a network connection.

<p align="center">
  <img src="./assets/offline.png" width="680" alt="The reader uses local pages, an index and a link map to open P1, revision 4, procedure CAL-17, step zero while offline.">
</p>

For the acceptance test, I’d disconnect the machine **before the first launch**. A warm cache can hide a missing file. In a fresh profile, I’d find the source page through local search, follow the repaired link, and check the destination against all four fields in the approved P1 reference.

Then I’d run the regression test I care about most. **Remove the correct P1 target and leave its most convincing substitute in place.** The build should stop and name the missing step.

What if the *approved P1 page itself* says “Select pen 2”? Every link check above would pass. If that error kept recurring, I’d store the pen number as a field on the step, validate it against the machine’s available pens, and generate the instruction from the validated value.

<details>
<summary><strong>Would I keep the AI in this system?</strong></summary>

I’d compare two workflows on matched cases with known answers, including some with no valid target. Both would give editors exact lookup and search. One would also offer ranked suggestions from the model.

I’d measure time to a verified repair, the share of resolvable cases fixed correctly, and how often a missing target leads to an accepted bad link. An agent that declines every task can look flawless on that last measure alone.

I’d keep the model where it saves editors time on ambiguous references without increasing the rate of incorrect repairs.

</details>

**I want to be able to replace the model without changing what counts as a correct repair.**

---

<p align="center"><a href="https://www.linkedin.com/in/hailystevens/">LinkedIn</a> &nbsp;·&nbsp; <a href="#haily-stevens">Back to top</a></p>
