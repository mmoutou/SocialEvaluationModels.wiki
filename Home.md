# SocialEvaluationModels wiki - HowTo notes for modeling _Youth Social Evaluation Learning_' 
Michael Moutoussis, Christina Carlisi and teams.
Developed from Kate Button's work, and much inspired by work by Giles Story, Janina Hoffman, Alexandra Pike and others.

## Intro to the model
The key models are fomulated in terms of the Active Inference software (here, AcIn), developed by Ryan Smith, Thomas Parr, Chris Whyte, Karl Friston and others.  This modeling framework is wonderfully rich, providing powerful links between cognition and brain function, but it is computing heavy and has its own 'language', historically distinct from Reinforcement Learning. The present project makes AcIn more accessible, building on the wonderful tutorial of Ryan and team [A step-by-step tutorial on active inference and its application to empirical data](https://www.sciencedirect.com/science/article/pii/S0022249621000973).

## Does it make sense? parameters and simple descriptives 

We suggest you first have a look at one of the key simulated & re-fitted data sets, using your favourite stats program, such as R. Have a look at 
[sel_Grid04a_ldat_26May23.csv](https://github.com/mmoutou/SocialEvaluationModels/blob/main/dataFits/fittingTests/synRepDictCIs/sel_Grid04a_ldat_26May23.csv) . This contains parameters fitted to the synthetic data [ldat_gen_100_synRepDictCIs.mat](https://github.com/mmoutou/SocialEvaluationModels/blob/main/dataFits/fittingTests/synRepDictCIs/ldat_gen_100_synRepDictCIs.mat), but this doesn't matter much for now. Its columns are:
* numID: this is a numerical ID, here from 660001 to 660100 just for convenience

* Behavioural descriptives: If you open the _csv_ file as a spreadsheet, these are the last bunch of columns, from col. R in the example above. Here, the names of the columns have three parts:
1. First part, 'ea' or 'lt'. This means that the measure summarises behaviour in the first or second half of the trials. It is not a simple average, but a _tent filter_ , i.e. in 'ea' the first trial is weighed most strognly, weights declining to 0 for the middle trials. Conversely, 'lt' weighs the last trial most strognly, declining back to 0 for the middle trial.
2. Second part, 'S', 'O', 'S1', 'S2', 'O1', 'O2'. Stand for 'Self is rated' or 'Other is rated', and the number, if present, denotes the first or second repetition of the _rater_. So, for example, 'S2' means 'The self was rated in this block, and this was the second block by the same rater'.
3. Third part, 'neg', 'neu' or 'pos'. This is about whether the rater was a positive one (80% positive characteristics), a negative one (20% positive), or neutral (50% positive). 
So, if all goes well, you should be able to see that for 'pos' entries, the 'lt' value should be higher than the 'ea' value, as the participant learns that this is a positive rater; etc. Have a look and see whether everything works out, allowing for randomness and individual variability, across the simulated group!


* Parameters, which here are transformed so that they range $\in (-\infty,+\infty)$:
1. posiSelf : Initial expectation of positive ratings (=self-expectations) for blocks where the Self is rated
2. posiOther : Initial expectation of positive ratings for blocks where a third, party, is rated (=other-expectations).
3. dEvSelf : Initial certainty or confidence parameter about self-expectations (for the cognescenti, this parametrises the precision of the relevant $a$-matrix, or $a$-map, in AcIn).
4. dEvOther : as per (3.), but for beliefs about how positive the rating about other-expectations.
5. alphaPrec : mean of the prior precision distribution (key detererminant of choice variability in AcIn).
6. genLR : learning parameter, a bit like a learning rate in RL, determining how strongly the posterior beliefs following one rater affect beliefs about the next rater.
7. repLR : learning parameter with similar mathematical role as per (6.), but for learning between blocks of the same rater. Repeated blocks by the same rater is a new feature in this version of the task, as compared with the original by Kate Button's team.
8. wp0 : Positivity bias through which underlying beliefs are translated into positivity ratings. Although in the task we ask participants to report directly their estimate of the probability that the next rating will be positive, this and the next parameter allow for these reports to include demand characteristics (social desirabibility etc.) and probability-distortion effects (e.g. having an attenuated perception of one's own beliefs to report). wp0 is the intercept of a simple logistic regression doing this.
9. wAttr : The slope weight in the reporting logistic regression, by which beliefs are translated into reports. 
10 mem : memory parameter, quantifying the 'leaking', or decay to baseline, of learning from trial to trial. $\omega$ in AcIn.

* Fit measures: sum log-likelihood, log-posterior, Akaike and Bayesian Information Criteria ... The log-posterior is the posterior density at the maximum, given a maximum-a-posteriori (MAP) fit with regularizing, very weak, priors.

