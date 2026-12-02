# Academic positioning

Where blinkrate sits in the literature, what it adds, where it falls short, and
where a paper drawn from it could be submitted. Every work named here is already
cited in [LITERATURE.md](../LITERATURE.md), which records how and when it was
found and what it changed. Question and attack numbers refer to
[FINDINGS.md](../FINDINGS.md) and [FALSIFICATION.md](../FALSIFICATION.md).

## Closest literature

**The major event day method itself.** Christie, "Statistical classification of
major event days in distribution system reliability" (IEEE Transactions on Power
Delivery 18(4), 2003), and Warren, Bouford, Christie and colleagues,
"Classification of Major Event Days" (IEEE PES General Meeting, 2003), define and
motivate the 2.5-beta method and frame it as a target frequency of qualifying
days. The working group paper reports more qualifying days on donated data than
the log-normal model predicts.

**Critiques of the threshold.** The IEEE letter "2.5 Beta Methodology: Impact of
'Zero SAIDI' Days" (IEEE Transactions on Power Delivery, 2013, DOI
10.1109/TPWRD.2013.2243918) and Hann and Daly, "Investigation of the 2.5 Beta
Methodology" (IEEE Transactions on Power Systems, 2011), show threshold
instability and right-tail misfit on daily utility data. LBNL's "Evaluating the
Performance of the IEEE Standard 1366 Method for Identifying Major Event Days"
finds that no tested alternative reduces year-to-year variability for every
utility.

**Tail shape.** Fumagalli, Lo Schiavo, Salvati and Secchi (IEEE Transactions on
Power Systems 21(2), 2006) test log daily SAIDI across Italian districts and find
tails thinner than normal, the main contrary evidence. Ahmad and Dobson (IEEE
Transactions on Power Systems 40(6), 2025, DOI 10.1109/TPWRS.2025.3612225)
measure heavy event-level tails for US utilities.

**Reporting practice and comparability.** Eto and LaCommare, "Tracking the
Reliability of the U.S. Electric Power System" (LBNL, OSTI 941540), document
incompatible major event definitions across state commissions and note that the
two national averages rest on different sets of utilities. Their assessment of
reporting practices (IEEE PES General Meeting 2012; LBNL-1092E) and Larsen,
LaCommare, Eto and Sweeney (LBNL-188741, 2015) are the nearest work on rank
effects and on weather attribution. APPA's benchmarking reports supply the
customer-weighting convention.

**Data.** Brelsford and colleagues (Scientific Data, 2024, DOI
10.1038/s41597-024-03095-5) describe the EAGLE-I county outage record, the
national daily source this repository could not reach.

## What this repository adds

LITERATURE.md records that two searches did not find the following. That is a
statement about the searches, not about the literature.

- **A route to the threshold sweep without daily data.** Inverting the exclusion
  identity on the published annual pair, then replacing the closed form with a
  simulated median-realization surface that Q7 validates against the procedure
  the standard specifies.
- **Rank reversal, quantified** (Q3), including the test that it survives
  stratification by storm exposure, which is part two of the repository's
  falsification criterion.
- **The aggregation spread** (Q8), and its compounding with the threshold.
- **A geographic placebo** separating weather spikes from methodological drift
  (Q4), with the leave-one-state-out attack (A7) that scoped its customer-weighted
  share to the Gulf coast.
- **A test of the standard's distributional assumption** on two utilities'
  daily outage-map series (A14), with a reusable tool for any other daily series.
- **A bounded null** for advanced metering within utilities (Q5), in a design
  with stated power.

Beyond results, the repository is built so that every quoted figure is
regenerated from code and checked against the prose, and so that a failed claim
is withdrawn in place. Its original central comparison, between one utility's
threshold sweep and the spread between utilities, fails on every
evidence-grounded window (A13) and is reported as withdrawn. A paper should lead
with that record rather than bury it.

## Honest limits

- Q1 and Q8's combined space are model-implied under the standard's own
  log-normal assumption, which the only daily data found rejects for both
  utilities tested. The magnitudes are assumption-dependent.
- Daily data covers two utilities, as outage-map estimates rather than reported
  SAIDI.
- No spending variable (FERC Form 1 was unreachable) and no weather severity
  index.
- The 2019-2021 filings are missing, so 2022 is a single later observation.
- Model-implied figures carry Monte Carlo error that ROADMAP.md documents and
  that is not yet shown beside each figure.
- Several contributions are measurements of problems the literature already
  named; Q1 and Q2 are corroboration at national scale.
- The work has not been peer reviewed.

## Candidate venues

- **Utilities Policy.** Publishes work on the regulation and performance of
  utility sectors; the closest fit for Q2, Q3 and Q8 framed as a reporting and
  benchmarking problem for regulators.
- **The Electricity Journal.** A practitioner-facing outlet on electricity policy
  and regulation; suited to a short paper built on the practitioner brief, with
  the recommendation to state both rules beside every figure.
- **IEEE Transactions on Power Delivery.** Published Christie's 2003 paper and the
  2013 threshold letter; the natural home for the inversion method and the A14
  test against daily data, aimed at the reliability engineering readership that
  maintains the standard.
- **IEEE PES General Meeting.** Where the working group paper and the Eto and
  LaCommare assessment appeared; a lower-cost route to put the method and the
  withdrawn comparison in front of that same community before a journal version.
- **Energy Policy.** Publishes policy analysis across the energy sector; a fit
  only if the paper leads with the national-figure and benchmarking implications
  rather than the statistical method.
