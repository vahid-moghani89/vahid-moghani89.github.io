---
layout: page
title: "Research"
permalink: /research/
rdd_wp_url: "/documents/Moghani_Badri_RDD_MultipleThresholds.pdf"
firm_wp_url: "/documents/FirmsHealth.pdf"
mover_wp_url: "/documents/MoverDesign.pdf"
mover_old_wp_url: "https://papers.tinbergen.nl/26056.pdf"
disambiguating_wp_url: "/documents/Disambiguating.pdf"
---

<div class="section-intro">
  <p class="section-lead">
  This page collects current working papers and projects in progress.
  </p>
</div>

<section class="jm-box" markdown="1">
<p class="eyebrow">Job Market 2026&ndash;27</p>

<details class="accordion" id="jmp" markdown="1">
<summary>
  <span class="paper-title">Health Costs of Firms</span>
  <span class="paper-meta">Job Market Paper | <a class="paper-link" href="{{ page.firm_wp_url }}" target="_blank" rel="noopener noreferrer">Working paper</a></span>
</summary>
<div class="content" markdown="1">
**Abstract** - Firms differ in their contribution to otherwise similar workers' healthcare expenditure. I use linked Dutch employer--employee data and workers moving across firms to separate persistent worker and firm differences in healthcare expenditure. Moving a worker to a firm with a fixed effect one standard deviation higher would raise expected annual expenditure by 17.8%. The top--bottom quintile gap in firm effects is comparable to the expenditure gradients by income and wealth. Over half of the across-firm dispersion is within industry. Supporting a health-risk interpretation, moving to a firm with higher coworker expenditure increases use of pain management medication, and exposure to high-effect firms predicts disability and mortality. These firms pay higher wage premia, but mainly between rather than within industries. Because healthcare is collectively financed, firms generate a fiscal externality: healthcare expenditure they do not fully bear.
</div>
</details>

<details class="accordion" id="companion" markdown="1">
<summary>
  <span class="paper-title">Identification in Mover Designs</span>
  <span class="paper-meta">Companion Paper to the Job Market Paper | <a class="paper-link" href="{{ page.mover_wp_url }}" target="_blank" rel="noopener noreferrer">Working paper</a></span>
</summary>
<div class="content" markdown="1">
**Abstract** - Mover designs regress movers' changes in outcome on the gap in mean outcomes between destination and origin. The coefficient is read as the slope under random assignment to locations: how much better people do where residents do one unit better. That slope is the least-squares slope of place effects on mean outcomes. I show that, under the design's assumption, the mover coefficient is the instrumental-variables slope of the same regression. The instrument for each location sums the gaps in mean outcomes over its mover comparisons and divides by the location's weight. The two slopes agree for all place effects if and only if routes are aligned. Routes are aligned when the instrument is, in every location, the same multiple of what random assignment gives. Alignment can be checked using only flows and mean outcomes. Without alignment, the coefficient does not restrict the slope, even with additive effects and exogenous mobility. Under the design's assumption, mover data identify the part of place effects that the instruments of groups of movers span, and nothing else. Under nonnegative sorting between person and place effects, one coefficient gives sharp bounds: 0.25 and 0.88 for adult income of children moving across U.S. commuting zones.

*Earlier draft* - An earlier draft, titled "When Is the Mover-Design Event Study Coefficient a Place-Effect Share?", is available as <a class="paper-link" href="{{ page.mover_old_wp_url }}" target="_blank" rel="noopener noreferrer">Tinbergen Institute Discussion Paper 26-056</a>.

*Relation to the job market paper* - This paper makes precise what mover-design event-study coefficients do and do not identify, a question the literature had left implicit. The coefficient maps into a cross-sectional share only under a testable restriction on mobility patterns, and even then it recovers a share of the dispersion in firm averages, not the contribution of firms to expenditure differences across individual workers. That distinction is why the job market paper estimates the latter object directly rather than relying on the event-study share.
</div>
</details>
</section>

## Working Papers

<details class="accordion" markdown="1">
<summary>
  <span class="paper-title">Disambiguating Information Interventions</span>
  <span class="paper-meta">With Aurelien Baillon and Francesco Capozza | <a class="paper-link" href="{{ page.disambiguating_wp_url }}" target="_blank" rel="noopener noreferrer">Working paper</a></span>
</summary>
<div class="content" markdown="1">
**Abstract** - Information experiments read reported probabilities as beliefs. When the odds are unknown, a reported probability also reflects two ambiguity attitudes: aversion pushes it in the pessimistic direction; coarse perception pulls it toward one half. Information changes these attitudes as well as the belief, so a change in a reported probability is not a change in belief. We characterize the designs that identify the belief and both attitudes. A single elicited probability does not identify even the sign of the belief change; we give the threshold beyond which the sign is trustworthy. A known six-bet design identifies all three, run once in each information condition. We use it in a randomized experiment in a Dutch population panel, betting on a matched panel member's doctor visits. At face value, the reported probabilities show no detectable effect, which is not evidence about beliefs. Recovered beliefs show improved predictive accuracy and lower ambiguity aversion.
</div>
</details>

<details class="accordion" markdown="1">
<summary>
  <span class="paper-title">Mental Health Literacy, Beliefs and Demand for Support among University Students</span>
  <span class="paper-meta">Revise and Resubmit, <em>Experimental Economics.</em> With Michelle Acampora and Francesco Capozza | <a class="paper-link" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4261487" target="_blank" rel="noopener noreferrer">Working paper</a></span>
</summary>
<div class="content" markdown="1">
**Abstract** - This paper assesses the impact of a mental health literacy intervention on the demand for mental health support among university students. We run a field experiment with 2,978 students at a large Dutch university. The intervention raises willingness to pay and demand for a mental-health app among male respondents, and shifts information demand from psychological counselling toward coaching, driven by students with moderate distress. Increased perceived effectiveness of low-intensity therapy appears to be the mechanism. A three-week follow-up suggests a moderate improvement in mental-health scores for treated female students, consistent with higher care-seeking.
</div>
</details>

<details class="accordion" markdown="1">
<summary>
  <span class="paper-title">Combining Boundary and Interior Information in Ordered Multi-Threshold Regression Discontinuity Designs</span>
  <span class="paper-meta">With Saeed Badri | <a class="paper-link" href="{{ page.rdd_wp_url }}" target="_blank" rel="noopener noreferrer">Working paper</a></span>
</summary>
<div class="content" markdown="1">
**Abstract** - Weighted averages of RD effects at ordered cutoffs decompose exactly into outer endpoint levels and smooth contrasts spanning adjacent cutoffs. Interior observations do not identify an individual RD jump, but they are informative about these segment contrasts. We estimate a contrast by integrating local-polynomial derivative estimates and derive its bias, variance, and limit distribution. We characterize its covariance with endpoint estimation and give a covariance-aware minimum-variance combination. Because the interior estimator converges more slowly under regular designs, the combination is first-order equivalent to endpoint estimation and any precision gain is higher-order. Matched-bandwidth simulations show modest finite-sample gains, particularly when endpoint information is relatively weak. The method is therefore a targeted augmentation for aggregate multi-threshold estimands.
</div>
</details>

<details class="accordion" markdown="1">
<summary>
  <span class="paper-title">Childhood Mental Health Effects of Early-Life Exposure to a Parental Job Loss</span>
  <span class="paper-meta">With Pilar Garcia-Gomez and Tom Van Ourti | <em>Draft available upon request</em></span>
</summary>
<div class="content" markdown="1">
**Abstract** - We study the mental health effects of early life exposure to paternal job loss. Using nationwide individual-level administrative register records, we focus on firm-closure-induced job losses for fathers with children below age five in the Netherlands. These children are more likely to take mental health-related medicines in their later childhood, and this increase is mainly driven by psychostimulant drugs. The increased uptake of psychostimulants ranges from 15 percent of mean uptake in the control group at age five to around 9 percent at age twelve. The effects are significantly larger for families with mothers being the main breadwinner, suggesting that the drop in paternal income resulting from displacement is not the main driver of psychostimulant uptake. We further find that the father is more likely to take mental health medication around the time of job loss, and that the children exposed to paternal job loss are more likely to live in dissolved families. We find no evidence of exposed children living in neighborhoods with different rates of psychostimulant consumption compared to control children, while parents of treated children do report more impulsive behavior and inattention symptoms.
</div>
</details>


## Work in Progress


<article class="accordion paper-card">
<div class="paper-summary">
  <span class="paper-title">Mental Models of Mental Health</span>
  <span class="paper-meta">With Sonia Bhalotra and Francesco Capozza.</span>
</div>
</article>

<article class="accordion paper-card">
<div class="paper-summary">
  <span class="paper-title">Female Practice Ownership and Women's Care: Evidence from Local Variation in Practice Owners</span>
  <span class="paper-meta">With Elisa de Weerd.</span>
</div>
</article>

<article class="accordion paper-card">
<div class="paper-summary">
  <span class="paper-title">Do Patients or Physicians Drive Variation in Medication Costs in India?</span>
  <span class="paper-meta">With Ajay Bhaskarabhatla, Owen O'Donnell, and Shalvi Thakur.</span>
</div>
</article>

<article class="accordion paper-card">
<div class="paper-summary">
  <span class="paper-title">Dutch Colorectal Cancer Screening Program: Policy Learning under Equality Concerns and Capacity Constraints</span>
  <span class="paper-meta">With I. Lansdorp-Vogelaar, O. O'Donnell, M. Robson, E. Toes-Zoutendijk, R. van Gestel, and Tom Van Ourti.</span>
</div>
</article>

## Medical and Health Policy

<article class="accordion paper-card">
<div class="paper-summary">
  <span class="paper-title"><a class="paper-link" href="https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2852117" target="_blank" rel="noopener noreferrer">Antipsychotic Exposure and Pharmacologically Treated Type 2 Diabetes in Dutch Youths</a></span>
  <span class="paper-meta"><em>JAMA Network Open</em> (with Ravish Nilish Gangapersad, Pilar García-Gómez, Birgit C. P. Koch, and Bram Dierckx).</span>
</div>
</article>
