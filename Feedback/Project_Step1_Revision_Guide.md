# Final project (Option C): revision guide

**Due: Tuesday, December 15, 2026**

Jamie, your question is a good one: two cities of the same size, one more
crowded than the other, linked by travel. Does cutting travel help, and where
should a limited supply of vaccine go? The way the model was set up, though,
made the results hard to read and in some places misleading. This guide
explains what to fix. The new file `FinalProject/Project_Step2_Two_Cities_Guided.Rmd` does
the fixing for you, step by step.

## What went wrong in the first version

1. **City A had half the transmission it should have.** Each city started
   at $S = 0.5$, but the model still used $\beta S I$. That makes
   $R_0 = 0.68 \times 0.5 \times 4.1 \approx 1.4$ instead of $2.80$, which is
   why the equal-cities epidemic peaked at only about 1.5%. In Option C,
   $s_k, e_k, i_k, r_k$ are proportions of **each city's own** population, so
   each city starts at 1 (Week 5, Section 3).
2. **Travel was too fast.** $m = 0.25$ per day moves a quarter of each city
   every day. Even 10% of that (0.025) mixes the cities within a few weeks.
   This is why "vaccinate A", "vaccinate B" and "equal" gave identical
   numbers for 3x, 4x and 5x. It is a side effect of the setup, not a result.
3. **Vaccination did not follow the rules.** 35% of the whole population
   was removed from city A's $S$ (70% of that city), and the vaccinated
   people disappeared from the model. The rule is 30% of the whole
   population, with vaccinated people kept (they travel too).
4. **The outcome measure.** You added the two cities' peak percentages, but
   the peaks happen on different days. The "curious result" (less travel
   gives more disease) most likely comes from this and from point 1. Use
   the final size (proportion ever infected), plus the peak of the
   **total** prevalence.
5. **Missing required parts:** $R_0$ from the next-generation matrix and the
   common output table (project Rule 4).
6. **Numbers were copied by hand** (Excel to R), with mistakes (1.5155 vs
   1.5115; repeated values such as 7.3082, 10.5146 and 13.277; placeholder
   0.01 values for B1).
7. **Figures:** curves on top of each other, a hidden line (`lty = 0`),
   y-axes far too tall, Excel screenshots instead of tables, and 15 small
   panels with no summary figure.

## Where exactly, in your code (`MathModeling_Stage2_C.Rmd`)

- **Lines 19–39 (model):** the equations themselves are right for Option C,
  but there is no compartment for vaccinated people, so vaccination can only
  be done by changing the starting values.
- **Line 56 (`y0`):** `S1 = 0.5 - .35 - 1e-4, S2 = 0.5`. Two problems here.
  Each city starts at 0.5 instead of 1 (point 1 above), and the 35% is
  removed from city A only. For the other strategies this line had to be
  edited by hand between runs, so nothing in the file records which
  strategy produced which numbers.
- **Lines 43–47 and 100–104 (`m = 0.25*(0.1*i)`):** the travel rate goes from
  0.25 down to 0.025 and never reaches 0, so "no travel" was never tested.
  The PDF calls 10% of the travel rate "fully reducing travel".
- **Lines 62 and 74:** two chunks have the same label (`first-plot`). R
  Markdown refuses to knit a file with duplicated chunk labels. Both plots
  also have the same title, "One SEIR epidemic".
- **Lines 86–115:** only the peak size and peak day are computed. The final
  size (proportion ever infected) is never computed, and neither is $R_0$.
  The loop prints the results as text, and they were then copied into
  Excel and back into R by hand.
- **Lines 117–157 (equal cities, "B1"):** the vaccinated curves are typed in
  as `0.01` repeated ten times (placeholders, not results).
  `A00` is the same value, `1.5155`, for every travel level. `B00` starts
  with `1.5155` and then switches to `1.5115` (a typo).
- **Typed values copied twice:** line 194 (`7.3082` twice), line 204
  (`10.5146` twice), line 236 (`13.277` twice). These are the kind of
  mistakes that copying by hand produces.
- **Lines 130, 144, 156:** `lty = 0` means "no line", so the equal
  vaccination curve is invisible in the B1 figures, while the legend shows
  it as dotted (`lty = 3`).
- **Axis labels:** "Rate of Travel reduction from base" in B1 (lines 127, 141,
  153) but "Fraction of Travel Allowed" in the others. They should say
  the same thing, and the x-axis runs from 1 down to 0.1.

## Where exactly, in your document (`MM_Project_Two_Cities (complete).pdf`)

- **Section 2:** the parameter table says 35% vaccination and travel
  "decreased in stages of 10%". It should be 30% (project rule). The
  travel rate was actually set to 100%, 90%, …, 10% of 0.25, which is
  not the same thing as reducing it by 10% each time.
- **Section 2:** there is no next-generation matrix and no $R_0$. These are
  required for every pair.
- **Section 3 (Figures 1–5):** the tables are Excel screenshots. Their
  headers (`0-0`, `35-0`, `0-35`, `17.5-17.5`, "Difference") are not
  explained, and it is not clear what the numbers are differences of.
- **Section 3.2:** the explanation that cutting travel increases disease
  ("forces any infected in city B to remain among more infectious
  persons") is built on the sum of peaks, which mixes two different
  days. Check whether it still holds with the final size.
- **Sections 3.3–3.5:** the conclusions ("equal vaccination is best",
  "reducing travel only lessens the impact of vaccination") come from the
  setup problems above (fast travel, unequal city sizes). Redo them with the
  new results before you keep any of them.
- **Pages 5–9 (Figures 6–10):** fifteen small base-R plots with curves on top
  of each other. None of them is discussed in the text.
- **Missing parts:** no conclusion or discussion section, no comparison with
  the base model ($R_0 = 2.80$, 64% critical coverage), and no reference to
  Mills et al. (2004).
- **Spelling:** "susceptable" → susceptible; "cites" → cities (twice);
  "harme" → harm; "rate of travel for between the two cities" → drop "for".

## What to do

1. Open `FinalProject/Project_Step2_Two_Cities_Guided.Rmd` in RStudio and run it from the
   top (or knit it to HTML).
2. Check the two checks in Section 3 first. If they do not come out as
   described, stop and ask me.
3. Answer every **"For your report"** box in your own words, using the
   numbers and figures the file produces.
4. Write your report in LaTeX, like the other groups, following Section 9 of
   the file: Introduction, Model, $R_0$, Results (Figures 1–5 and Table 1),
   Discussion.
5. Push the knitted HTML (or your R file), the figures and the report PDF to
   `FinalProject/` by Tuesday, December 15.

You can change the crowding factors or the baseline travel rate $m_0$ in
Section 1. If you do, explain why in your report.

**Questions are welcome.** Email me whenever something is unclear, a check does not
work, or you want me to look at a draft. It is much better to ask early than
to get stuck.

## The figures and table you will make

The Rmd builds these for you. Each one answers one question, and your report
should have one paragraph for each.

| | What it shows | The question it answers |
|---|---|---|
| Figure 1 | $R_0$ against the travel rate (log scale), one line per crowding factor | Does reducing travel change $R_0$, or only the timing? (the Option C question) |
| Figure 2 | Infectious % in city A and city B over time, no vaccine and equal split, city B 2x as crowded | Which city peaks first, and what does the vaccine change? |
| Figure 3 (main figure) | Final size against the fraction of travel allowed (0 to 1), one panel per crowding factor, one colour per strategy | When does cutting travel help, and which strategy is best? |
| Figure 4 | Days between the peak in city A and the peak in city B, against travel (no vaccine) | How much does cutting travel delay the second city? |
| Figure 5 | Final size against the share of the 30% given to city B, at baseline travel and at 10% travel; best split marked | Where should the vaccine go? |
| Table 1 | Common outputs: $R_0$, doubling time, critical coverage, final size and peak with random and best-split vaccination | The table every pair reports, to compare with the other projects |

## Files, in order

1. `Feedback/Project_Step1_Revision_Guide.md` (this file): read it first.
2. `FinalProject/Project_Step2_Two_Cities_Guided.Rmd`: run it in RStudio.
3. Your report (LaTeX PDF) in `FinalProject/`.
