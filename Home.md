# SocialEvaluationModels wiki - HowTo notes for modeling _Youth Social Evaluation Learning_ 
By Michael Moutoussis, Christina Carlisi and teams.
Developed from Kate Button's and [Joe Barnby's work and tutorial](https://github.com/josephmbarnby/Bayesian-Mental-State-Inference-Model)', and much inspired by work by Giles Story, Janina Hoffman, Alexandra Pike and others.

## Intro to the model
The key models are fomulated in terms of the Active Inference software (here, AcIn), developed by Ryan Smith, Thomas Parr, Chris Whyte, Karl Friston and others.  This modeling framework is wonderfully rich, providing powerful links between cognition and brain function, but it is computing heavy and has its own 'language', historically distinct from Reinforcement Learning. The present project makes AcIn more accessible, building on the wonderful tutorial of Ryan and team: [A step-by-step tutorial on active inference and its application to empirical data](https://www.sciencedirect.com/science/article/pii/S0022249621000973).

These models are good for exploring _Classify-refine_ learning and compare it with simple alternatives. Classify-refine means that people make a quick inference first about whether others are positively or negatively disposed towards them, on the basis of initial data, and then do justice to the situation depending on more detailed evaluation. See '[The role of serotonin and of perceived social differences in infering the motivation of others](https://www.biorxiv.org/content/10.1101/2023.05.20.541280v1)' for mathematical details. As an intuition, over 90% of homicides are committed by men, so the prior belief that the guilty party is one murder that a male suspect is guilty is high, when we otherwise know little. It is not sexist to assume this prior, and to test it out; in fact the opposite, it is just correct. However, given the importance of the conclusion, it _would_ be very wrong not to carefully update this prior on the basis of lots of specific evidence. 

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

# Is parameter fitting reliable?
A key measure for this is the relationship between re-fitted and generative parameters. You will find the parameters that actually gave rise to the synthetic data in the example above in [ldat_gen_100_synRepDictCIs.csv](https://github.com/mmoutou/SocialEvaluationModels/blob/main/dataFits/fittingTests/synRepDictCIs/ldat_gen_100_synRepDictCIs.csv). As you will notice, parameters recover nicely, but in a sense this is a bit too easy here. One key reason is that only a minimum of parameters needed to qualitatively capture common-sense data features were allowed to vary freely. Some others, namely aEvSelf, aEvOther, genLR and mem were treated as both fixed across the group and known. It may be that to describe real people, some of these need to be freed, while variation in others (e.g. wAttr) is redundant.

# Key script to create your own synthetic data
Have a look at [syntheticData00.m](https://github.com/mmoutou/SocialEvaluationModels/blob/main/syntheticData00.m) :
<pre>
% script syntheticData00.m
% To make synthetic data for testing model-fitting and parameter recovery.`
% Change base directory (folder) baseDir , storage dir. name synDatName and` 
%        total N of sythentic 'participants', synTotN
% Will create if necessary, and make a subdir to write within, dataFits/fittingTests
%
% Works well enough as per tests to 1 June 23, but labelled 00 as it uses the same
% stimuli for all generated data - would be better to use stimuli generated 
% either by constrained randomisation or as seen by a set of real participants.
</pre>

# Fitting parameters

The heart of this is the likelihood function,
<pre>function [fitM, Par8, MDP8] = sel8bl03( pTr8, inp8, resp8, modStruc8, repoFn, details)
% sel8bl puts together all 8 blocks of an experiment. pTr8 are the participant param (transf. -> -INF to INF),
%        inp8 the inputs (stimuli) that the participant saw over all 8 blocks, resp8 the responses 
%        they gave. If resp8 (or both resp8 and inp8) are not given, then the function runs in
%        generative mode and simulates an experiment. parPri are the priors on the parameters,
%        which are optional.
%            The function outputs are as per learnReportXX, but now for 8 blocks, plus fitM
%        are the fit measures sum-log-likelihood and a posteriori density </pre>

This is used in a grid-search algorithm which provided. This takes a long time to fit, and you are still advised either to let it crunch away on a fast PC overnight, or better to write a cluster script for it. However, as per June '23, it works much better than gradient descent / Newton / nonlinear optimisation methods :( . On past experience with similar methods, users are advised to first fit a model with the minimum necessary number of parameters based on your scientific question, and then improve on it by using the parameter values that you estimated as _initial conditions_ (not fixed values!) for more elaborate models. The parameter estimation script offered here is:

<pre>
function optPetc = SEL2_Grid04a_xiii(selAIFile, batch2fit, initTrParFile, grN, grSc, batchSize, fitDir, codeTest )
%  optPetc = SEL2_Grid04a_xiii(datFile, batch2fit, initTrParFile, grN, grSc, batchSize, fitDir, codeTest ))   :
%                              MAP fitting, with weakly informative priors 
%  Fitting of YSELT data, Carlisi et al, over a grid, supplemented with key descriptives.
</pre>

## Arguments:

selAIFile: data file name, with the data in the same format as the the synthetic data in [dat100_synRepDictCIs.mat](https://github.com/mmoutou/SocialEvaluationModels/blob/main/dataFits/fittingTests/synRepDictCIs/dat100_synRepDictCIs.mat) .

batch2fit: We may not want to fit all the data in the data file one after the other. In fact, the user is advised to divide the data into batches, and fit these in parallel (e.g. run several instances of this function in parallel, each _single thread_ ). So if we have batches of 10 participants, batch2fit=2 means 'fit participants 21 to 30'.

initParFile : file name with initial conditions for parameters. Optional.

grN : number of grid points along each parameter, per sweep. See below.

grSc : Scaling parameter for the grid. As the parameters are in transformed space, with 0 being an importan reference point, and absolute values above 6 or so are psychologically meaningless (Oh my God, the chance that I win her heart is 1E-9 ! And I hoped it was 1E-8 ...), we can adopt a grid step of $abs(\theta)+1/grSc$ and have the grid range from $-grN$ to $+grN$. 

batchSize: In the example given for batch2fit, batchSize would be 10.

fitDir: Working directory, where to find copy of the data file and write the results.

codeTest : flag to use quick-ish version of function for debugging.

## Outputs:
optPetc means 'optimized parameters etc', meaning also the simple descriptives mentioned above.

Look for the following lines for how the 'tent filter' is used (and make your own ;)) :
<pre>
     % Derive some descriptives. For each of 
     % self-veRepeated, self+Repeated, self-_unrep, self_neut_unrep self+_unrep , other similar ,
     % derived linearly weighed early and late averages. 
</pre> 

Further info on some of the arguments and outputs of this function:
<pre>
%                  initTrParFile has initial vals of params in fitting (transf. space, as per
%                  [numID,'posiSelf','posiOther','dEvSelf','dEvOther','aEvSelf','aEvOther','alphaPrec','genLR','repLR','wp0','wAttr','mem'... ]  
%                         BIC derived fairly rigorously from iBIC approx:
%                 BIC_kc := -2 ln Lopt + (k-c) ln(n/2*pi) + (c/N) ln (nN)
%                         = -2 ln Lopt + (k-c)*(ln n - ln(2*pi)) + (c/N) ln (nN)
%                        AIC_kc derived rather more roughly:
%                 AIC_kc := -2 ln Lopt + 2*((k-c)  + c/N)
%                         k being the number of params fitted for each pt, and c the number of
%                         params derived (supposedly optimally ...) for the whole sample. 
%                        Fitting being done with learning from one block to the other,
%                        adding admixture of the posterior to the prior.
%                        Estimate over a grid. xiii is the version of the likelihood fn used.
</pre>

# Hard hat areas ...

It would be nice to use the likelihood function to do hierarchical bayesian fitting, e.g. to follow the Smith et al tutorial and do
<pre> % MDP inversion using Variational Bayes
% FORMAT [DCM] = spm_dcm_mdp(DCM)</pre>
However the present model and data is considerably more complex than the one in the Smith et al tutorial, and <pre>spm_dcm_mdp</pre> doesn't seem to cope well - it takes for ever (like, 700 sec per EM iteration on a UCL workstation) and seems to get stuck in local minima. 

# 'Copyleft' and good wishes

Have lots of fun, and please be careful and discrete - this is very much work in progress, so please **make sure we have pre-printed it and made it open to use before you use it in other labs / for work outside the Carlisi - Moutoussis teams**.


Very best,

_Michael et al._

