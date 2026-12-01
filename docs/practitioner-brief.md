# Practitioner brief

A reported SAIDI figure carries at least three choices that rarely appear next to
it: which of the two published series is used, how filings are averaged into one
number, and where the major event day threshold sits. The first two are measured
directly from EIA-861 filings in this repository and change both rankings and
national figures; the third matters too, but its size is model-implied and the
only daily data found points to the lower end of the range. The practical
consequence is to state the measurement rule alongside every reliability number
that is compared, ranked or targeted.

Entries follow the numbering in [FINDINGS.md](../FINDINGS.md), where every
figure is kept and checked against the code. ISO/RTOs and project developers are
not direct users of these results. This brief is part of an independent personal
project; the notice in the README applies.

## Q1. The threshold parameter

**Decision.** Reliability engineers and commission staff setting or reviewing
performance targets that use SAIDI without major event days.

**What to do differently.** Treat the threshold as a policy choice with a
material effect on the reported level, and discuss alternatives as qualifying
days per year, as the standard's authors framed it. Where daily outage records
exist, compute the sensitivity on them rather than inferring it.

**Caveat.** The size of the effect is model-implied and depends on the shape of
daily outage tails. On the two utilities with daily data (attack A14, outage-map
estimates rather than reported SAIDI), the standard's own model overstated the
effect in most scored years. Use the low end of Q1's range when in doubt.

## Q2. The zero-exclusion mass point

**Decision.** Commission staff reviewing filings, and EIA or benchmarking bodies
deciding how to treat utilities that report identical with- and
without-major-event values.

**What to do differently.** Do not read an identical pair from a large IEEE 1366
filer as non-compliance; EIA's instructions make it the way to report removing
nothing, and that group's rate fits genuine years without a qualifying day. For small utilities and for filers using
a self-defined standard, ask which method was applied and whether it changed
between years.

**Caveat.** A filed pair cannot distinguish a genuine zero year from a utility
that did not segment at all. The pattern runs in the unflattering direction and
is not evidence that anyone is working the rule to their advantage.

## Q3. Rank reversal between the two series

**Decision.** Benchmarking bodies, consumer advocates and commission staff
comparing utilities.

**What to do differently.** State which series every ranking uses, and publish
both where the comparison carries consequences. One describes the everyday system,
the other what customers experienced.

**Caveat.** Measured for large investor-owned utilities. A large move in rank
usually reflects real storm exposure, which is what the exclusion exists to
remove, not misreporting.

## Q4. Weather versus classification

**Decision.** Commission staff and consumer advocates interpreting long-run
trends; utility planners explaining them.

**What to do differently.** Track the series without major events as the
everyday signal; its upward drift is the clearest trend in the panel. Treat
claims about how much national deterioration sits in the excluded portion as
findings about Gulf coast utilities, not national ones.

**Caveat.** There is no weather severity index here; the geographic placebo is
suggestive rather than a direct test, and the rate of the everyday trend depends
on the averaging rule (Q8).

## Q5. Advanced metering and reported reliability

**Decision.** Utility planners and commission staff reviewing the reliability
case in metering cost recovery.

**What to do differently.** Do not expect a meter rollout to show up in reported
everyday SAIDI within a utility on the timescale observed; argue its reliability
benefit through outage detection and restoration metrics instead.

**Caveat.** This is physical deployment, not spending, and a bounded null: it
rules out large effects, not small ones, and says nothing about distribution
capital in general.

## Q6. Ownership

**Decision.** Commission staff comparing investor-owned, cooperative and
municipal utilities.

**What to do differently.** Do not use ownership to explain whether a utility
excludes major event days; size explains that. Ownership is associated only with
how much is excluded among utilities that do exclude.

**Caveat.** One half of the original finding was retracted on the larger panel,
and the surviving half cannot separate regulatory scrutiny from outage
management capability.

## Q7. Internal consistency of the source

**Decision.** Anyone building analysis or benchmarks on EIA-861 reliability
data.

**What to do differently.** Treat disagreements between utilities as questions
about rules and coverage rather than arithmetic errors in the filings, and run
the same consistency check before flagging a filing as irregular.

**Caveat.** Arithmetic consistency does not validate the underlying outage
records or how days were classified.

## Q8. The averaging rule

**Decision.** EIA, benchmarking bodies, commission staff and advocates who
publish or cite a national or regional SAIDI figure.

**What to do differently.** State the averaging rule next to the exclusion rule.
The customer-weighted mean answers a different question from the median utility
or the median customer, and it is the rule most exposed to a few very large
storm-exposed utilities.

**Caveat.** The spread across averaging rules is measured from filings; the
wider space that also sweeps the threshold is model-implied.

## Undergrounding, a smaller result

**Decision.** Utility planners and commission staff reviewing undergrounding
proposals justified on reliability.

**What to do differently.** Make the case on density, wildfire risk or other
benefits rather than avoided outage minutes at average density.

**Caveat.** A payback model with literature parameters, not a measurement.
