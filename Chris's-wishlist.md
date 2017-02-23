This is @ck37's draft wishlist, generally under revision.

SuperLearner Improvements

- Learner: kernel SVM - need to clean up and submit PR
- SuperLearner: SE of risk estimate for learners in the results table, just like CV.SL.
    * See ck37r::sl_stderr
- SuperLearner: plot just like CV.SuperLearner but without SL and Discrete SL.
    * Working code in ck37r::plot.SuperLearner
    * Could plot empirical risk for SL and Discrete SL, but warn about bias
- sl_fit_libraries and sl_analyze_libraries for fitting & analyzing sets of libraries.
- Iteratively add learners to the ensemble, esp. for cumulative analysis
- partial dependence plots and/or individual conditional expectation
- weight table for CV.SuperLearner (see ck37r::cvsl_weights)
- SL.glmnet: needs to pass "..." to cv.glmnet, e.g. to tweak maxiter.
   * SL.caret also needs to pass through the "..."
- Support for repeated cross-validation
- Unify parallelization under SuperLearner() - deprecate mcSuperLearner and snowSuperLearner
- Support nested (external) cross-validation directly within SuperLearner() - deprecate CV.SuperLearner
- metalearner functions in method.R should be in separate files.
- metalearner functions need documentation and examples.
- Progress indicator! (progress package)
- screening by correlation could be improved for binary outcomes (polychoric).
- CVFolds and SuperLearner: return an error if cvControl folds is not defined.
- Rewrite ?SuperLearner help page.
- RF-style varimp for SL and CV.SL  - although Mark doesn't like this unless via TMLE.
- CV.SuperLearner with multiple meta-learners fit for comparison.
   - Also for SuperLearner
- CV.SuperLearner plot should insert the # of folds, rather than print "V-Fold".
- Fix learners that save model data in their objects unnecessarily, increasing RAM. (via Jeremy)
- Fix xgboost from saving its model to disk, or at least investigate more. May have replicability issues.
- Better default output for print.CV.SuperLearner
- Time full function execution automatically.
- Convert ck37/superlearner-guide to a full vignette
- Time each algorithm, report time and percentage of total computation time.
- Improve parallelization approach: SL currently parallelizes over each fold, rather than each fold * each learner.
- SL meta-learner should work even if some learners are NAs.
- create.Learner() - option to pass in full grid, e.g. when you want to use
   a restricted set of parameter combinations.
- Overfitting diagnostic(s)
- Random hyperparameter search, possibly via create.Learner()

## Low priority

- Diversity metrics, e.g. Yule's Q-statistic.
    * See Meynet, J., & Thiran, J. P. (2010). Information theoretic combination of pattern classifiers. Pattern Recognition, 43(10), 3412-3421.
    * Unclear how to implement or if this is actually useful.
