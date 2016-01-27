(in progress)

## Where to Start

In our paper, we propose a randomized experimental design (section 2) to evaluate the online display ad effect on the probability of online user conversions. To collect this data, we collaborate with AOL (Advertising.com) ad network to run the randomized experiments in their proprietary system. 

In this repository, we provide the Matlab code to replicate the paper results given the aggregate data from a previously run experiment. As result the focus of this code is at the effect estimation and user targeting phases. 

### Data Description

As a result of the randomized experiment, we collect the data user conversion and ad exposure indicators for all the visiting users of the study, placebo (in case of design 3(d)), and control groups. We note that all the visiting users must be consider as the experiment population. 

    % Table 3 data input:
    %
    % Row 6: outMat(6) = N_{1S}^1 
    % Row 5: outMat(5) = N_{1S}^0
    % Row 4: outMat(4) = N_{0S}^1
    % Row 3: outMat(3) = N_{0S}^0
    % Row 2: outMat(2) = N_{{0,1}C}^1
    % Row 1: outMat(1) = N_{{0,1}C}^0


### Campaign effect on the overall visiting users

To estimate the campaign effect on the overall visiting users, based on Eq 6, we need to run the function [AB_campTreat.m](./../tree/master/Matlab/AB_campTreat.m). 

## Replicating Results

## Function Index

File description in alphabetical order:

- [AB_campTreat.m](./../tree/master/Matlab/AB_campTreat.m)

Campaign effect on the overall visiting users, Eq 6
<br>Table 3 data input

- [ATE_t_test.m](./../tree/master/Matlab/AB_t_test.m)

Function to estimate the confidence intervals for ATE for Bernoulli likelihood

- [CE_mixture_features_weight.m](./../tree/master/Matlab/CE_mixture_features_weight.m)

Algorithm 2 impletation
<br>**Input**:
<br> data matrix where the columns 1:p are the feature vector X,
<br> last column of counters_trans represents the user count set 
<br> **Output**:
<br> regression vector samples Eq 14 (beta_samples, gamma_d0_samples, gamma_n_samples)

- [CE_mixture_init.m](./../tree/master/Matlab/CE_mixture_init.m)

<br> Algorithm 1 implementation.
<br> Gibbs Sampling Algorithm based on the joint distribution of Eq. 5
<br> Table 3 data input

- [countEst_given_param.m](./../tree/master/Matlab/countEst_given_param.m)

<br> We generate the counts of Table 3 assuming the point estimate from Eq 19 is perfect 
<br> given a set of model parameters used to perform the power analysis of Appendix D.

- [pointEst_moments.m](./../tree/master/Matlab/pointEst_moments.m)

<br> Method of moments point estimate (Eq 19 Appendix C) 

- [run_mixture_priorAnal.m](./../tree/master/Matlab/run_mixture_priorAnal.m)

<br> Replicates the prior analysis of Table 13
<br> Data for campaigns 1 and 2 is provided at the top of the file 
<br> Default is testing only one prior value (0.5) to replicate the results of table 7

- [run_mixture_priorAnal_Camp3.m](./../tree/master/Matlab/run_mixture_priorAnal_Camp3.m)

<br> Replicates the prior analysis of Table 13
<br> Data for campaigns 3 is provided at the top of the file 
<br> If tested only for cr_prior = 0.5, this code replicates the results of Table 10

- [sampleProbReg_Approx.m](./../tree/master/Matlab/sampleProbReg_Approx.m)

<br> Laplace approximation of regression fitting used by Algorithm 2 to sample 
<br> the regression coefficient vector in the Gibbs sampling

- [sim_Fig6_bayesian_lift.m](./../tree/master/Matlab/sim_Fig6_bayesian_lift.m)

<br> Code to replicate the simulation of Figure 6 (c) using the Bayesian method of Algorithm 1

- [sim_Fig6_bayesian_Nt.m](./../tree/master/Matlab/sim_Fig6_bayesian_Nt.m)

<br> Code to replicate the simulation of Figure 6 (a) using the Bayesian method of Algorithm 1

- [sim_Fig6_bayesian_pd.m](./../tree/master/Matlab/sim_Fig6_bayesian_pd.m)

<br> Code to replicate the simulation of Figure 6 (b) using the Bayesian method of Algorithm 1

- [sim_Fig6_moments_lift.m](./../tree/master/Matlab/sim_Fig6_moments_lift.m)

<br> Code to replicate the simulation of Figure 6 (c) by sampling pseudo data counts and using 
<br> the method of moments of Eq 19

- [sim_Fig6_moments_Nt.m](./../tree/master/Matlab/sim_Fig6_moments_Nt.m)

<br> Code to replicate the simulation of Figure 6 (a) by sampling pseudo data counts and using 
<br> the method of moments of Eq 19

- [sim_Fig6_moments_pd.m](./../tree/master/Matlab/sim_Fig6_moments_pd.m)

<br> Code to replicate the simulation of Figure 6 (b) by sampling pseudo data counts and using 
<br> the method of moments of Eq 19

- [simul_data.m](./../tree/master/Matlab/simul_data.m)

<br> Simulate data counts (Table 3) given a set of model parameters 
<br> used to perform the power analysis of Appendix D.
<br> The count set generation is based ont he methond of moments of Eq 19

- [targetUsr.m](./../tree/master/Matlab/targetUsr.m)

<br> Algorithm 4 impletation
<br> **Input**:
<br> "counters_trans" data matrix where the columns 1:p are the feature vector X,
<br> last column of counters_trans represents the user count set 
<br> F_targ: Targeting function

- [target_algo_eval.m](./../tree/master/Matlab/target_algo_eval.m)

<br> -- Training in the first half of the campaign given results of Algorithm 2
<br> From algorithm 2: beta_samples, gamma_d0_samples, gamma_d1_sample, gamma_n_sample
<br> -- Testing in the second half of the campaign
<br> "counters_trans" data matrix where the columns 1:p are the feature vector X,
<br> last column of counters_trans represents the user count set 

- [target_eval_func_marg.m](./../tree/master/Matlab/target_eval_func_marg.m)

<br> Function to generate the targeting evaluation metrics of section 3.3
<br> The input are the vectors of Gibb samples from Algorithm 1 (Eq 5)
<br> The output are the posterior intervals for the metrics of section 3.3

