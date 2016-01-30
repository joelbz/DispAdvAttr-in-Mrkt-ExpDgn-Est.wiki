(in progress)

## Introduction

In our paper, we propose a randomized experimental design (section 2) to evaluate the online display ad effect on the probability of online user conversions. To collect this data, we collaborate with AOL (Advertising.com) ad network to run the randomized experiments in their proprietary system. 

In this repository, we provide the Matlab code to replicate the paper results given the aggregate data from a previously run experiment. Consequently, the focus of this code is at the effect estimation and user targeting phases. 

## Data Description

As described in the section 2.3 of the paper, we randomized all visiting users to a set of publisher websites where the ad is potentially displayed. As a result, the focal ad (or placebo ad) is displayed to a subset of these users in the study group (or placebo group). 

As a result of the randomized experiment, we collect the data user conversion and ad exposure indicators for all the visiting users of the study, placebo (in case of Fig 3(d) design), and control groups. We note that all the visiting users must be considered as the experiment population. See section 4.1 of the paper for details of the data collection. 

In section 3, we consider the two-arm randomized design of Fig 3(c). Algorithm 1 and the results of table 7 require the vector of user counts depicted by Table 3. The vector should be in the ordered displayed by this table as follows:

    % Table 3 data Notation
    %
    % Control group Z=C, 
    % vect(1) = N_{{0,1}C}^0
    % vect(2) = N_{{0,1}C}^1
    %
    % Study Group Z=S
    % vect(3) = N_{0S}^0
    % vect(4) = N_{0S}^1
    % vect(5) = N_{1S}^0
    % vect(6) = N_{1S}^1 

For the case of the data analyzed by the paper (Campaign 1 and Campaign 2 of Table 4), we have:

    % Data Campaign 1
    vect_camp1 = [1560146;400;12010058;2387;5708558;2599];
    
    % Data Campaign 2
    % vect_camp2 = [2803640;734;18681097;3170;2584728;2685];

We consider the 3-arm randomized design of Fig 3(d) for campaign 3. In this design, we include a Placebo treatment arm to estimate the effect of the campaign presence in the marketplace (see section 2.3). Similar to the notation of Table 3, we assume the user counts of this design based on Table 8 as follows:
 
    % Table 8 data Notation
    %
    % Control group Z=C, 
    % vect(1) = N_{{0,1}C}^0
    % vect(2) = N_{{0,1}C}^1
    %
    % Placebo Group Z=P
    % vect(3) = N_{0P}^0
    % vect(4) = N_{0P}^1
    % vect(5) = N_{1P}^0
    % vect(6) = N_{1P}^1 
    %
    % Study Group Z=S
    % vect(7) = N_{0S}^0
    % vect(8) = N_{0S}^1
    % vect(9) = N_{1S}^0
    % vect(10) = N_{1S}^1 

Thus, campaign 3 data (Table 8) becomes:

    % Campaign 3 data
    vect_camp3 = [5492247,8131,9817552,1182,3713430,583,9938896,1246,3618467,607];

Section 5 of the paper employs the user counts of Table 3 estimated for all user feature value combinations assuming these values are discrete (countable). We analyze user demographic features grouped in ranges (e.g. Male, 35-44 years old, 50K-75K). 

This dataset is needed to execute Algorithms 2,3 and 4 of Appendices E and F. The dataset the code assumes these feature value combinations to be repeated 8 times to capture each of the user counts of Table 3 given a vector. For simplicity, we assume a countset of size 8 (as opposed to the 6 counts of Table 3) to filled the unobserved targeting indicator during the Gibbs sampling process.
  
    % Given X_i (i=0:feat_Combinations-1) and p vector size, we assume:
    % counters_trans(i*8+1,p+1) = N_{{0,1}C}^0
    % counters_trans(i*8+2,p+1) = N_{{0,1}C}^1
    % counters_trans(i*8+3,p+1) = 0
    % counters_trans(i*8+4,p+1) = 0
    % counters_trans(i*8+5,p+1) = N_{0S}^0
    % counters_trans(i*8+6,p+1) = N_{0S}^1
    % counters_trans(i*8+7,p+1) = N_{1S}^0
    % counters_trans(i*8+8,p+1) = N_{1S}^1

For instance, if the feature value combinations are 84 (assume the possible feature values are 3,4,7 leading to 3 * 4 * 7=84), then the size of the user counter matrix would be 8*84=672 rows by 3+1=4 (p=3 features + count column). 

We are not allowed to share user demographic data, thus we are not providing the data matrix used by the paper.

## Effect estimation

To execute the model fitting of Eq 5 (Algorithm 1), we will need the user counts of Table 3 as input. For the case of Campaing 1, we can execute the algorithm as follows:

	vect_camp=[1560146;400;12010058;2387;5708558;2599];
	alpha_0 = 0.5;
	beta_0 = 0.5;
	N_burnin = 2000;
	N_samples = 10000 
    [psel_samples,theta_11_samples,theta_10_samples,theta_0_samples]=CE_mixture_init(vect_camp,N_burnin,N_samples,alpha_0,beta_0);

The output of the function is a vector of posterior distribution samples for each of the parameters of the model. To estimate credible intervals from these samples, each vector needs to be ordered and we select the appropriate percentiles (5,50,95). For the case of the effect estimation of Eq 7, we could run the following

    % ----------- Eq 7 Metrics ------------------
    sortDiff = sort(theta_11_samples - theta_10_samples);
    conf_ATE_D1(i,:) = [sortDiff(round(0.05*N_samples)),median(sortDiff),sortDiff(round(0.95*N_samples))];
    
    sortDiff = sort((theta_11_samples - theta_10_samples)./theta_10_samples);
    conf_lift_D1(i,:) = [sortDiff(round(0.05*N_samples)),median(sortDiff),sortDiff(round(0.95*N_samples))];

See [run_mixture_priorAnal.m](./../tree/master/Matlab/run_mixture_priorAnal.m) lines 47-65 for one example of how to use the vectors of samples in the estimation of the effect estimations and their credible intervals.

To estimate the effect estimation of the overall campaign (Eq 6), we aggregate the user counts by the random treatment assignment indicator keeping the conversion indicator (see Section 3.2). We assume Beta prior distributions, which are updated with the user counts. The script Matlab script [AB_campTreat.m](./../tree/master/Matlab/AB_campTreat.m) executes this estimation given the data of Table 3.  

    % For campaign 1 (data)
    outMat=[1560146;400;12010058;2387;5708558;2599];
    AB_campTreat;
    % Output Eq 6
    % ATE_Camp
    print([lowCD_b,medCD_b,highCD_b])
    % lift_Camp
    print([lowCL_b,medCL_b,highCL_b])
    % Eq 8 (Attribution)
    print(actAtt_int)

## User Selection Characterization

Given the output of Algorithm 1 (CE_mixture_init), the user selection metrics (Eqs 9-11), are estimated by [target_eval_func_marg.m](./../tree/master/Matlab/target_eval_func_marg.m) function. 

	vect_camp=[1560146;400;12010058;2387;5708558;2599];
	alpha_0 = 0.5;
	beta_0 = 0.5;
	N_burnin = 2000;
	N_samples = 10000 
    [psel_samples,theta_11_samples,theta_10_samples,theta_0_samples]=...
	CE_mixture_init(vect_camp,N_burnin,N_samples,alpha_0,beta_0);
	[Pd1_CE_pos,Pd1_CE_neg,Pd1_NCE_pos,Pd1_NCE_neg, ...
    PCE_pos_int,PCE_neg_int,PNCE_pos_int,PNCE_neg_int,CDT,CRDT]=...
    target_eval_func_marg(theta_10_samples,theta_11_samples,theta_0_samples,psel_samples);

The output vectors are credible intervals for each of the metrics of section 3.3. The output variable mapping is the following:

    % SelfEff-> CDT			Eq 9
    % lift_sel-> CRDT		Eq 9
    % P(D=1|U=Per+)-> Pd1_CE_pos	Eq 11
    % P(D=1|U=Per-)-> Pd1_CE_neg	Eq 11
    % P(D=1|U=AB)-> Pd1_NCE_pos	Eq 11
    % P(D=1|U=NB)-> Pd1_NCE_neg	Eq 11
    % P(U=Per+)-> PCE_pos_int	
    % P(U=Per-)-> PCE_neg_int	
    % P(U=AB)-> PNCE_pos_int	
    % P(U=NB)-> PNCE_neg_int

## Effect Estimation Given User Features

To execute the model fitting of Eq 14 (Algorithm 2), we will need the user counts of Table 3 for each feature combination. These feature value combinations need to be repeated 8 times to capture each of the user counts of Table 3 given a vector. For simplicity, we assume a countset of size 8 (as opposed to the 6 counts of Table 3) to filled the unobserved targeting indicator during the Gibbs sampling process.

       % Given X_i (i=0:feat_Combinations-1) and p vector size, we assume:
       % Recall user feature data format
       % data_features(i*8+1,p+1) = N_{{0,1}C}^0
       % data_features(i*8+2,p+1) = N_{{0,1}C}^1
       % data_features(i*8+3,p+1) = 0
       % data_features(i*8+4,p+1) = 0
       % data_features(i*8+5,p+1) = N_{0S}^0
       % data_features(i*8+6,p+1) = N_{0S}^1
       % data_features(i*8+7,p+1) = N_{1S}^0
       % data_features(i*8+8,p+1) = N_{1S}^1
       alpha_0 = 0.5;
       N_burnin = 2000;
       N_samples = 10000 
       [beta_samples, gamma_d0_samples, gamma_d1_samples,gamma_n_samples]= CE_mixture_features_weight(data_features,N_burnin,N_samples,alpha_0);

Similarly to the case of Algorithm 1, the output of the function is a vector of posterior distribution samples for each of the parameters of the model. The output variable mapping is the following:

    % regression vector samples Eq 14 (beta_samples, gamma_d0_samples, gamma_n_samples)
    %
    % Variable mapping
    %
    % gamma_1C -> gamma_d0
    % gamma_1S -> gamma_d1
    % gamm_0 -> gamma_n
    % beta_sel -> beta

## Replicating Results

### Attribution and Effect results for Campaign 1 and 2 (Table 7)

To replicate the campaign attribution results of Table 7, we run  [run_mixture_priorAnal.m](./../tree/master/Matlab/run_mixture_priorAnal_Camp3.m). The code is self-contained and includes the data in the first lines of the file. The default is the use of campaign 1. To analyze campaign 2 data, uncomment the lines 7-8. 

    % Campaign 1 results of Table 7
    run_mixture_priorAnal
    % Results are saved in the file 'Camp1_priorAnal_Result_done.mat'
    
    % output to base saved in the nameFile - Eq 7 Metrics
    % conf_ATE_D1: credible intervals of the campaign effect on the targeted users
    % conf_lift_D1: credible intervals of the campaign lift on the targeted users

To estimate the effect estimation of the overall campaign (Eq 6), the Matlab script [AB_campTreat.m](./../tree/master/Matlab/AB_campTreat.m) executes this estimation given the data of Table 3.  

    % For campaign 1 (data)
    outMat=[1560146;400;12010058;2387;5708558;2599];
    AB_campTreat;
    % Output Eq 6
    % ATE_Camp
    print([lowCD_b,medCD_b,highCD_b])
    % lift_Camp
    print([lowCL_b,medCL_b,highCL_b])
    % Eq 8 (Attribution)
    print(actAtt_int)


### Selection Effect Testing and Campaign Presence Effect (Table 10)

To replicate the validation of the placebo treatment arm of campaign 3 and the campaign presence effect, run  [run_mixture_priorAnal_Camp3.m](./../tree/master/Matlab/run_mixture_priorAnal_Camp3.m). The code is self-contained and the data is included in the first lines of the file.

    % Campaign 3 results of Table 10
    run_mixture_priorAnal_Camp3
    % Results are saved in the file 'Camp3_priorAnal_full_Result_done.mat'
    
    % Output: credible intervals for the ATE and lifts
    % conf_ATE_ad
    % conf_ATE_market
    % conf_ACL_ad
    % conf_ACL_market
    % conf_Delta_select
    % conf_Delta_select_lift
    % conf_Delta_convert
    % conf_Delta_convert_lif

### Campaign Effect for Different Targeting Policies (Table 12)

To estimate the campaign effect results of Table 12 for different selection functions based on Algorithm
3, we use the first half of Campaign 3 as training and testing in the second half. Given the samples from Algorithm 2, we construct the targeting functions. All the process is coded in the script [target_alg_eval.m](./../tree/master/Matlab/target_alg_eval.m). 

       alpha_0 = 0.5;
       N_burnin = 2000;
       N_samples = 10000;
       %
       % Assuming data_features is the data for the first half of the campaign
       [beta_samples, gamma_d0_samples, gamma_d1_samples,gamma_n_samples]= CE_mixture_features_weight(data_features,N_burnin,N_samples,alpha_0);
       %
       % Now, counters_trans would be the data for the second half of the campaign (testing)
       target_alg_eval;

Lines 75-83 shows the policies we tested to generate the results of Table 12. Option (a) (Per^+/Per^-) is the default. To evaluate the other polices you would need uncomment the other options. Similarly, for the case of w^sig vector lines 100-103 include the different vectors values we tested. The defaults is w^sig=[1,1,1].

The Bayesian estimation is run based on the new counters generated from the user targeting policy being tested. This estimation is performed by lines 136-138.

### Prior Distribution Effect (Table 13)

[run_mixture_priorAnal.m](./../tree/master/Matlab/run_mixture_priorAnal.m) replicates the analysis of Table 3. The code headers can be modified with the set of prior rates to be tested. 

    % Data Campaign 1
    outMat_vect = [1560146;400;12010058;2387;5708558;2599];
    nameFile = 'Camp1_priorAnal';
    
    % cr_prior = [0.5,0.01,1e-3];
    cr_prior = 0.5;
    run_mixture_priorAnal; % comment the first 11 lines for this changes to be effective

    % output to base saved in the nameFile - Eq 7 Metrics
    % conf_ATE_D1: credible intervals of the campaign effect on the targeted users
    % conf_lift_D1: credible intervals of the campaign lift on the targeted users

Similarly, for campaign 3 use [run_mixture_priorAnal_Camp3.m](./../tree/master/Matlab/run_mixture_priorAnal_Camp3.m). The output is the same as for Campaigns 1 and 2. The difference is that the campaign 3 results of Table 10 are estimated too. 

### Estimation Power as Function of Model Parameters (Fig 6)

Figure 6 shows the estimation power as a function of (a) total user population in millions, (b) user selection probability, (c) campaign lift on the users selected for ad exposure. To replicate the following functions would need to be run: 

    % Based on the Bayesian Estimation of Algorithm 1
    sim_Fig6_bayesian_Nt     % Fig 6(a)
    sim_Fig6_bayesian_pd     % Fig 6(b)
    sim_Fig6_bayesian_lift   % Fig 6(c)

    % Based on the method of moments of Eq 19
    sim_Fig6_moments_Nt     % Fig 6(a)
    sim_Fig6_moments_pd     % Fig 6(b)
    sim_Fig6_moments_lift   % Fig 6(c)

Each function contains the parameters we assumed for the experiment. 

## Function Index

File description in alphabetical order:

- [AB_campTreat.m](./../tree/master/Matlab/AB_campTreat.m)

Campaign effect on the overall visiting users, Eq 6
<br>Table 3 data input
______________________________________________
- [ATE_t_test.m](./../tree/master/Matlab/ATE_t_test.m)

Function to estimate the confidence intervals for ATE for Bernoulli likelihood
______________________________________________
- [CE_mixture_features_weight.m](./../tree/master/Matlab/CE_mixture_features_weight.m)

Algorithm 2 impletation
<br>**Input**:
<br> data matrix where the columns 1:p are the feature vector X,
<br> last column of counters_trans represents the user count set 
<br> **Output**:
<br> regression vector samples Eq 14 (beta_samples, gamma_d0_samples, gamma_n_samples)
______________________________________________
- [CE_mixture_init.m](./../tree/master/Matlab/CE_mixture_init.m)

<br> Algorithm 1 implementation.
<br> Gibbs Sampling Algorithm based on the joint distribution of Eq. 5
<br> Table 3 data input
______________________________________________
- [countEst_given_param.m](./../tree/master/Matlab/countEst_given_param.m)

<br> We generate the counts of Table 3 assuming the point estimate from Eq 19 is perfect 
<br> given a set of model parameters used to perform the power analysis of Appendix D.
______________________________________________
- [pointEst_moments.m](./../tree/master/Matlab/pointEst_moments.m)

<br> Method of moments point estimate (Eq 19 Appendix C) 
______________________________________________
- [run_mixture_priorAnal.m](./../tree/master/Matlab/run_mixture_priorAnal.m)

<br> Replicates the prior analysis of Table 13
<br> Data for campaigns 1 and 2 is provided at the top of the file 
<br> Default is testing only one prior value (0.5) to replicate the results of table 7
______________________________________________
- [run_mixture_priorAnal_Camp3.m](./../tree/master/Matlab/run_mixture_priorAnal_Camp3.m)

<br> Replicates the prior analysis of Table 13
<br> Data for campaigns 3 is provided at the top of the file 
<br> If tested only for cr_prior = 0.5, this code replicates the results of Table 10
______________________________________________
- [sampleProbReg_Approx.m](./../tree/master/Matlab/sampleProbReg_Approx.m)

<br> Laplace approximation of regression fitting used by Algorithm 2 to sample 
<br> the regression coefficient vector in the Gibbs sampling
______________________________________________
- [sim_Fig6_bayesian_lift.m](./../tree/master/Matlab/sim_Fig6_bayesian_lift.m)

<br> Code to replicate the simulation of Figure 6 (c) using the Bayesian method of Algorithm 1
______________________________________________
- [sim_Fig6_bayesian_Nt.m](./../tree/master/Matlab/sim_Fig6_bayesian_Nt.m)

<br> Code to replicate the simulation of Figure 6 (a) using the Bayesian method of Algorithm 1
______________________________________________
- [sim_Fig6_bayesian_pd.m](./../tree/master/Matlab/sim_Fig6_bayesian_pd.m)

<br> Code to replicate the simulation of Figure 6 (b) using the Bayesian method of Algorithm 1
______________________________________________
- [sim_Fig6_moments_lift.m](./../tree/master/Matlab/sim_Fig6_moments_lift.m)

<br> Code to replicate the simulation of Figure 6 (c) by sampling pseudo data counts and using 
<br> the method of moments of Eq 19
______________________________________________
- [sim_Fig6_moments_Nt.m](./../tree/master/Matlab/sim_Fig6_moments_Nt.m)

<br> Code to replicate the simulation of Figure 6 (a) by sampling pseudo data counts and using 
<br> the method of moments of Eq 19
______________________________________________
- [sim_Fig6_moments_pd.m](./../tree/master/Matlab/sim_Fig6_moments_pd.m)

<br> Code to replicate the simulation of Figure 6 (b) by sampling pseudo data counts and using 
<br> the method of moments of Eq 19
______________________________________________
- [simul_data.m](./../tree/master/Matlab/simul_data.m)

<br> Simulate data counts (Table 3) given a set of model parameters 
<br> used to perform the power analysis of Appendix D.
<br> The count set generation is based ont he methond of moments of Eq 19
______________________________________________
- [targetUsr.m](./../tree/master/Matlab/targetUsr.m)

<br> Algorithm 4 impletation
<br> **Input**:
<br> "counters_trans" data matrix where the columns 1:p are the feature vector X,
<br> last column of counters_trans represents the user count set 
<br> F_targ: Targeting function
______________________________________________
- [target_alg_eval.m](./../tree/master/Matlab/target_alg_eval.m)

<br> -- Training in the first half of the campaign given results of Algorithm 2
<br> From algorithm 2: beta_samples, gamma_d0_samples, gamma_d1_sample, gamma_n_sample
<br> -- Testing in the second half of the campaign
<br> "counters_trans" data matrix where the columns 1:p are the feature vector X,
<br> last column of counters_trans represents the user count set 
______________________________________________
- [target_eval_func_marg.m](./../tree/master/Matlab/target_eval_func_marg.m)

<br> Function to generate the targeting evaluation metrics of section 3.3
<br> The input are the vectors of Gibbs samples from Algorithm 1 (Eq 5)
<br> The output are the posterior intervals for the metrics of section 3.3

