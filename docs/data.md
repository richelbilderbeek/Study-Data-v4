# Data

The data of `[Kestin et al., 2025]` is in the file
[`Harvard_AI_Tutor_Study_Data.dta`](https://github.com/richelbilderbeek/kestin_et_al_2025_data_v4/blob/main/Harvard_AI_Tutor_Study_Data.dta),
a Stata file.

## Reproduce the figures

The figures on this website are created by the R script
[`analyse.R`](https://github.com/richelbilderbeek/kestin_et_al_2025_data_v4/blob/main/analyse.R).

Run it from the project root:

```bash
Rscript analyse.R
```

This needs the R packages `haven` and `tidyverse`.
The figures are saved in the `docs` folder.

## Figures

### Pre-scores

![Pre-scores, all learners](pre_scores_all.svg)

![Pre-scores, learners that took two tests](pre_scores_took_two_tests.svg)

![Pre-scores, learners that took two tests without flunking](pre_scores_took_two_tests_without_flunking.svg)

### Post-scores

![Post-scores, all learners](post_scores_all.svg)

![Post-scores, learners that took two tests](post_scores_took_two_tests.svg)

![Post-scores, learners that took two tests without flunking](post_scores_took_two_tests_without_flunking.svg)

### Corrected post-scores

![Corrected post-scores, all learners](post_scores_corrected.svg)

![Corrected post-scores, learners that took two tests](post_scores_corrected_took_two_tests.svg)

![Corrected post-scores, learners that took two tests without flunking](post_scores_corrected_took_two_tests_without_flunking.svg)

### Skill change

![Skill change, all learners](skill_change_all.svg)

![Skill change, learners that took two tests](skill_change_took_two_tests.svg)

![Skill change, learners that took two tests and did well on the second](skill_change_took_two_tests_second_done_well.svg)

## References

<!-- markdownlint-disable MD013 --><!-- Make references easily copy-pasteable, hence will break 80 characters per line -->

- `[Kestin et al., 2025]` Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. Scientific Reports, 15, 17458-17458. <https://doi.org/10.1038/s41598-025-97652-6>

<!-- markdownlint-enable MD013 -->
