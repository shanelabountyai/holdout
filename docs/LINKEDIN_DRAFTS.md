# Holdout: LinkedIn drafts

**Status: Drafted, unposted.** Both are for Shane to edit in his own voice before anything goes out. Each one rests on
one recorded decision. Holdout is a sample build on synthetic data, not deployed, with no users. The drafts say it is
synthetic and not live, and claim no results. Apart from the two approved background lines, the only figures about
Holdout are its own design settings (80% power, 9,835 units) and its output on seeded, synthetic traffic, labelled that
way.

Bracketed notes are for Shane to fill with a true detail or cut. No anecdote from his past work was invented.

Rules these drafts follow:
- no founder-journey framing;
- no metrics invented about Holdout;
- the background lines used are only the two approved ones;
- no former employer is named.

---

## Draft 1: don't call a winner before you can see a broken test (built on D-41)

**Status: Drafted, unposted.**

> A check for a broken traffic split is only as good as the sample it runs on. How big does the test have to be before
> that check can actually see anything?
>
> I governed a $100M+ marketing budget through a three-person governance model, so "is the number we're acting on
> trustworthy?" is a question I've asked a lot. [Shane: add one true sentence here from that work, or cut this line.]
>
> I built a sample experimentation tool to test that question: made-up data, a fictional coffee shop, not live, no
> users.
>
> In a seeded run where the tracking lost 8% of one variant's visitors, the readout said "Ship" from day 4. The split
> check was there the whole time. It just couldn't see an 8% loss on that little traffic.
>
> So the rule we recorded (D-41): no variant ships until the split check has 80% power to catch that loss. For a 50/50
> test that's 9,835 visitors. Before that, a winner is shown as "Keep running: SRM not yet checkable."
>
> It isn't perfect, and the write-up says so. At 80% power the check still misses about one broken test in five, and
> the same seeded run showed "Ship" again for a few days before the check caught it.
>
> A guardrail you can't trip isn't a guardrail.
>
> What checks in your reporting look reassuring but couldn't actually fail?
>
> #marketingoperations #experimentation #abtesting #analytics

---

## Draft 2: "inconclusive" is an answer (built on D-40)

**Status: Drafted, unposted.**

> The most useful word a test report can learn is "inconclusive."
>
> I led a remote, global team of 26 across four disciplines, so I've sat in plenty of reviews where a result was
> rounded up into a decision. [Shane: add one true sentence here from that work, or cut this line.]
>
> In a sample tool I built (synthetic data, not live), the readout had a state called "No detectable effect at planned
> sample size."
>
> Then a seeded test with a real lift built in ended exactly there, while a reference p-value on the same page sat
> below 0.05. "No effect" was the wrong thing to tell anyone.
>
> The fix we recorded (D-40) changed no statistics. It changed the words: "Inconclusive at planned sample size," with
> the reference number shown and labelled "reference only, not a decision." A later review added one plain sentence
> under it: there may be a smaller effect than this test was sized for, and this test can't confirm it.
>
> Same data. A more honest sentence. A better next step: plan a test for the smaller lift.
>
> Where does your reporting turn "we don't know yet" into "no"?
>
> #marketingoperations #experimentation #analytics #decisionmaking

---

Before posting, read each one out loud. Check every claim about Holdout against `README.md` (case study) and
`docs/holdout/DECISIONS.md`.
