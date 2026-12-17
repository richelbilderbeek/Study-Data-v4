# My criticism

- [Figure 1 is misleading, because initial skill level differs](#figure-1-is-misleading-because-initial-skill-level-differs)

- [Figure 1 is misleading, because the skill gain is 'only' 11%](#why-the-difference-is-11)

- [No difference for learners that score a 2 or higher on both tests](#why-there-is-no-difference-for-non-flunking)

- [Hiding which class was attended is a problem](#why-hiding-which-class-was-attended-is-a-problem)

## Figure 1 is misleading

Figure 1 is misleading:

![Figure 1](kestin_et_al_2025_fig_1.svg)

The claim 'The median learning gains for students, relative to the pre-test
baseline (M = 2.75, N = 316), in the AI-tutored group were over double
those for students in the in-class active learning group'.

Instead, I will conclude that

- The effect size is 11% (still big!)
- This is only explained by non-AI learners flunking their tests

## Figure 1 is misleading, because initial skill level differs

Figure 1 suggests that there is no difference in initial skill
per category (i.e. active learning versus AI)

Plotting the initial skills per category
shows that the AI people have a higher initial skill:

![Initial pre scores](pre_scores_all.svg)

## Why the difference is 11%

=== "1"

    Here we have Alice and Bob:

    Parameter|![Alice](alice.svg)|![Bob](bob.svg)
    ---------|-------------------|-----------------
    Name     |Alice              |Bob

    Both represent the group of learners.
    This includes learners that only did 1 test and learners that
    flunked neither test.

    Alice uses AI, Bob does not.

=== "2"

    They both did a pre-test. Alice got a grade
    that was a little bit higher, so we assume
    she is a little bit smarter.

    Parameter|![Alice](alice.svg)|![Bob](bob.svg)
    ---------|-------------------|-----------------
    Name     |Alice              |Bob
    Pre-score|2.796948           |2.55795
    Smartness|1.093433           |1.0

=== "3"

    They both did a post-test. As expected, Alice got a grade
    that was a little bit higher too.

    Parameter |![Alice](alice.svg)|![Bob](bob.svg)
    ----------|-------------------|-----------------
    Name      |Alice              |Bob
    Pre-score |2.796948           |2.55795
    Smartness |1.093433           |1.0
    Post-score|4.310446           |3.565613

=== "4"

    To normalize on the smartness, we correct Alice's post-score:
    4.543103 / 1.065899 = 4.262228.

    Parameter           |![Alice](alice.svg)|![Bob](bob.svg)
    --------------------|-------------------|-----------------
    Name                |Alice              |Bob
    Pre-score           |2.796948           |2.55795
    Smartness           |1.093433           |1.0
    Post-score          |4.310446           |3.565613
    Corrected post-score|**3.94212**        |3.565613

    Corrected for smartness, Alice performed
    `(3.94212 - 3.565613) / 3.565613 =` 10.5593905% better.

=== "5"

    ![Corrected post scores](post_scores_corrected.svg)

    The paper does correctly mention a ceiling effect: Alice
    her pre-corrected post-score could not be much higher.

## Why there is no difference for non-flunking

=== "1"

    Here we have Alice and Bob:

    Parameter|![Alice](alice.svg)|![Bob](bob.svg)
    ---------|-------------------|-----------------
    Name     |Alice              |Bob

    Both represent the group of learners that
    **scored a 2 or higher at both tests**.
    Alice uses AI, Bob does not.

=== "2"

    They both did a pre-test. Alice got a grade
    that was a little bit higher, so we assume
    she is a little bit smarter.

    Parameter|![Alice](alice.svg)|![Bob](bob.svg)
    ---------|-------------------|-----------------
    Name     |Alice              |Bob
    Pre-score|3.654215           |3.428295
    Smartness|1.065899           |1.0

=== "3"

    They both did a post-test. As expected, Alice got a grade
    that was a little bit higher too.

    Parameter |![Alice](alice.svg)|![Bob](bob.svg)
    ----------|-------------------|-----------------
    Name      |Alice              |Bob
    Pre-score |3.654215           |3.428295
    Smartness |1.065899           |1.0
    Post-score|4.543103           |4.212209

=== "4"

    To normalize on the smartness, we correct Alice's post-score:
    4.543103 / 1.065899 = 4.262228.

    Parameter           |![Alice](alice.svg)|![Bob](bob.svg)
    --------------------|-------------------|-----------------
    Name                |Alice              |Bob
    Smartness           |1.065899           |1.0
    Pre-score           |3.654215           |3.428295
    Post-score          |4.543103           |4.212209
    Corrected post-score|**4.262228**       |4.212209

    And suddenly, both performed equally well when corrected for initial smartness.

=== "5"

    The paper does correctly mention a ceiling effect: Alice
    her pre-corrected post-score could not be much higher.

    ![Corrected scores](post_scores_corrected_took_two_tests_without_flunking.svg)

## Why hiding which class was attended is a problem

These are the columns of the data:

Parameter              |Description
-----------------------|------------------------
`rid`                  |learner ID
`lect_AI`              |Used AI yes/no
`post_score`           |Post-score
`pre_score`            |Pre-score
`engaged_score`        |Engaged score
`enjoyed_score`        |Enjoyed score
`effort_learn_score`   |Effort-to-learn score
`feel_difficult_score` |Feeling-difficult score
`new_total_total_time2`|Time spent with AI tutor

Each learner is present twice, due to the crossover design.

However, which topic a learner takes, is not stored.

Another study shows us why this is important `[Bastani et al., 2025]`:

<!-- TODO: add bastani_et_al_2025_grades.svg, the grades per class of [Bastani et al., 2025] -->
See the grades per class in [Bastani et al., 2025](https://doi.org/10.1073/pnas.2422633122).

## Appendix

## How did the paper calculate a 2x effect?

Here we have Alice and Bob:

Parameter|![Alice](alice.svg)|![Bob](bob.svg)
---------|-------------------|-----------------
Name     |Alice              |Bob

They both did a pre-test and post-test.

Parameter |![Alice](alice.svg)|![Bob](bob.svg)
----------|-------------------|-----------------
Name      |Alice              |Bob
Pre-score |2.797              |2.558
Post-score|4.31               |3.566

:warning: here I use the mean, instead of the median. :warning:

As their pre-score is not significantly different, we use a
mean pre-score instead:

Parameter     |![Alice](alice.svg)|![Bob](bob.svg)
--------------|-------------------|-----------------
Name          |Alice              |Bob
Pre-score     |2.797              |2.558
Mean pre-score|2.665348           |2.665348
Post-score    |4.31               |3.566

We can calculate the difference between post-score and pre-score:

- Alice: 4.31 - 2.665348 = 1.644652
- Bob: 3.566 - 2.665348 = 0.900652

Parameter     |![Alice](alice.svg)|![Bob](bob.svg)
--------------|-------------------|-----------------
Name          |Alice              |Bob
Pre-score     |?                  |?
Mean pre-score|2.665348           |2.665348
Post-score    |4.31               |3.566
Difference    |1.644652           |0.900652

How much more did Alice gain: `1.644652 / 0.900652 =` 1.826068226 ~ 2x

Problems:

- Pre-score and post-score are incomparable. This is easy to see:
  assume the pre-score test was too easy and everybody would get a perfect
  (i.e. 5 out of 5) score. Then we would be comparing learning
  reductions :monocle:


## References

<!-- markdownlint-disable MD013 --><!-- Make references easily copy-pasteable, hence will break 80 characters per line -->

- `[Bastani et al., 2025]` Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. Proceedings of the National Academy of Sciences, 122, e2422633122-e2422633122. <https://doi.org/10.1073/pnas.2422633122>
- `[Kestin et al., 2025]` Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. Scientific Reports, 15, 17458-17458. <https://doi.org/10.1038/s41598-025-97652-6>

<!-- markdownlint-enable MD013 -->
