# Calling Consensus Reads - A Brief Overview

Reads with the same source molecule id are examined base-by-base to assess the likelihood of each base in the
source molecule.  The likelihood model consists of three major steps:

<!---toc start-->

1. [Adjusting the input base qualities](#adjusting-the-input-base-qualities)
2. [Computing the maximum posterior probability base quality](#computing-the-maximum-posterior-probability-base-quality)
3. [Adjusting the output consensus base quality](#adjusting-the-output-consensus-base-quality)

<!---toc end-->

## Glossary of Symbols

| Symbol | Description | 
| --- | --- |
| <a href="https://www.codecogs.com/eqnedit.php?latex=Q" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q" title="Q" /></a> | The phred-scaled base quality for a single base.  This is assumed to measure the error during sequencing.  |
| <a href="https://www.codecogs.com/eqnedit.php?latex=S_Q" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S_Q" title="S_Q" /></a> | Subtract this base quality from the input base qualities (prior to capping) |
| <a href="https://www.codecogs.com/eqnedit.php?latex=M_Q" target="_blank"><img src="https://latex.codecogs.com/gif.latex?M_Q" title="M_Q" /></a> | Cap the maximum base quality in the input (after shifting). |
| <a href="https://www.codecogs.com/eqnedit.php?latex=Err_{pre}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Err_{pre}" title="Err_{pre}" /></a>| The Phred-scaled error rate for an error prior to the UMIs being integrated. Such an error could be introduced by deamination of the base in the template DNA or oxidation of the base during library preparation |
| <a href="https://www.codecogs.com/eqnedit.php?latex=Err_{post}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Err_{post}" title="Err_{post}" /></a> | The Phred-scaled error rate for an error post the UMIs have been integrated but prior to sequencing (does not include the error during sequencing).  Such an error could be introduced by target capture or amplification. |
| <a href="https://www.codecogs.com/eqnedit.php?latex=B_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?B_i" title="B_i" /></a> | The base of the `i`th read for a given position across all the reads. |


## Adjusting the input base qualities.

First, the base qualities are adjusted. The base qualities are assumed to represent the probability of a sequencing error (i.e. the sequencer observed the wrong base present on the cluster/flowcell/well).  A fixed value is subtracted from the phred-scaled base qualities (ex. Q30 with a shift of 10 becomes Q20).  Next, the base qualities are capped to a maximum phred-scaled value.  These adjustments should only be used if there is a reason to believe the input base qualities are systematically over-estimated, otherwise this step should be ignored. 
   
<a href="https://www.codecogs.com/eqnedit.php?latex=Q'&space;=&space;min(Q-&space;S_q,&space;M_q))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q'&space;=&space;min(Q-&space;S_q,&space;M_q))" title="Q' = min(Q- S_q, M_q))" /></a>

Next, the base qualities are converted to a probability (of error):

<a href="https://www.codecogs.com/eqnedit.php?latex=P_{Q'}&space;=&space;10^{(-Q'/10)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_{Q'}&space;=&space;10^{(-Q'/10)}" title="P_{Q'} = 10^{(-Q'/10)}" /></a>
    
Next a probability is calculated to encapsulate both the probability of a sequencing error and the probability of a base substitution between the time the source molecule ids were attached to the DNA and the time the base was sequenced.  The resulting probability is the error rate of all processes from right after integrating the molecular tag through to the end of sequencing.
      
<a href="https://www.codecogs.com/eqnedit.php?latex=P_{Q'}'&space;=&space;Err_{post}*(1-P_{Q'})&space;&plus;&space;(1-Err_{post})*P_{Q'}&space;&plus;&space;(Err_{post}&space;*&space;P_{Q'}&space;*&space;2/3))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_{Q'}'&space;=&space;Err_{post}*(1-P_{Q'})&space;&plus;&space;(1-Err_{post})*P_{Q'}&space;&plus;&space;(Err_{post}&space;*&space;P_{Q'}&space;*&space;2/3))" title="P_{Q'}' = Err_{post}*(1-P_{Q'}) + (1-Err_{post})*P_{Q'} + (Err_{post} * P_{Q'} * 2/3))" /></a>

This latter formula computes the probability of seeing an error in the base sequence if there are two independent error processes.  We sum three terms:

1. the probability of an error in trial one and no error in trial two: <a href="https://www.codecogs.com/eqnedit.php?latex=Pr(A=Error,&space;B=NoError)." target="_blank"><img src="https://latex.codecogs.com/gif.latex?Pr(A=Error,&space;B=NoError)." title="Pr(A=Error, B=NoError)." /></a>
2. the probability of no error in trial one and an error in trial two: <a href="https://www.codecogs.com/eqnedit.php?latex=Pr(A=NoError,&space;B=Error)." target="_blank"><img src="https://latex.codecogs.com/gif.latex?Pr(A=NoError,&space;B=Error)." title="Pr(A=NoError, B=Error)." /></a>
3. the probability of an error in both trials, but when the second trial does not reverse the error in first one, which for DNA (4 bases) would only occur 2/3 times: <a href="https://www.codecogs.com/eqnedit.php?latex=Pr(A=x\to&space;y,&space;B=y&space;\to&space;z)&space;*&space;Pr(x\neq&space;z&space;|&space;x\neq&space;y,&space;y\neq&space;z,&space;\left&space;\{&space;x,&space;y,&space;z&space;\right&space;\}&space;\in&space;\left&space;\{&space;A,&space;C,&space;G,&space;T&space;\right&space;\})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Pr(A=x\to&space;y,&space;B=y&space;\to&space;z)&space;*&space;Pr(x\neq&space;z&space;|&space;x\neq&space;y,&space;y\neq&space;z,&space;\left&space;\{&space;x,&space;y,&space;z&space;\right&space;\}&space;\in&space;\left&space;\{&space;A,&space;C,&space;G,&space;T&space;\right&space;\})" title="Pr(A=x\to y, B=y \to z) * Pr(x\neq z | x\neq y, y\neq z, \left \{ x, y, z \right \} \in \left \{ A, C, G, T \right \})" /></a>


## Computing the maximum posterior probability base quality.
      
Second, a consensus sequence is called for all reads with the same source molecule id base-by-base.  For a given base position in the reads, the likelihoods that an A, C, G, or T is the base for the underlying source molecule respectively are computed by multiplying the likelihood of each read observing the base position being considered.  The probability of error (from the adjusted base quality <a href="https://www.codecogs.com/eqnedit.php?latex=P'_{Q'}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P'_{Q'}" title="P'_{Q'}" /></a>) is used when the observed base does not match the hypothesized base for the underlying source molecule, while one minus that probability is used otherwise.

<a href="https://www.codecogs.com/eqnedit.php?latex=L_{Call=B}&space;=&space;\prod_i&space;\begin{Bmatrix}&space;P_{Q',i}'/3&space;&&space;if&space;B&space;\neq&space;B_i&space;\\&space;(1-&space;P_{Q',i}')&&space;if&space;B&space;=&space;B_i&space;\end{Bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?L_{Call=B}&space;=&space;\prod_i&space;\begin{Bmatrix}&space;P_{Q',i}'/3&space;&&space;if&space;B&space;\neq&space;B_i&space;\\&space;(1-&space;P_{Q',i}')&&space;if&space;B&space;=&space;B_i&space;\end{Bmatrix}" title="L_{Call=B} = \prod_i \begin{Bmatrix} P_{Q',i}'/3 & if B \neq B_i \\ (1- P_{Q',i}')& if B = B_i \end{Bmatrix}" /></a>

The computed likelihoods are normalized by dividing them by the sum of all four likelihoods to produce a posterior probability, namely the probability that the source molecule was an A, C, G, or T from just after integrating molecular tag through to sequencing, given the observations.  We apply Bayes rule and assume a uniform prior for each of the four hypotheses. 

<a href="https://www.codecogs.com/eqnedit.php?latex=Post_{Call=B}&space;=&space;\frac{LL_{Call=B}}{\sum_{C\in&space;\left&space;\{&space;A,&space;C,&space;G,&space;T\right&space;\}}&space;LL_{Call=C}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Post_{Call=B}&space;=&space;\frac{LL_{Call=B}}{\sum_{C\in&space;\left&space;\{&space;A,&space;C,&space;G,&space;T\right&space;\}}&space;LL_{Call=C}}" title="Post_{Call=B} = \frac{LL_{Call=B}}{\sum_{C\in \left \{ A, C, G, T\right \}} LL_{Call=C}}" /></a> 

The base with the maximum posterior probability is used as the consensus call, and one minus the posterior probability is used as its raw base quality.
   
## Adjusting the output consensus base quality.
   
First consensus raw base quality (the posterior) is turned into an error probability: <a href="https://www.codecogs.com/eqnedit.php?latex=Pr_{err}&space;=&space;1&space;-&space;Post_{Call}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Pr_{err}&space;=&space;1&space;-&space;Post_{Call}" title="Pr_{err} = 1 - Post_{Call}" /></a>

Next, the error probability is modified by incorporating the probability of an error prior to integrating the source molecule ids.  Such an error could be introduced by deamination of the base in the template DNA or oxidation of the base during library preparation.  These errors will present in all reads observing the same source molecule and thus will be present in the consensus.

<a href="https://www.codecogs.com/eqnedit.php?latex=Pr_{err}'&space;=&space;Err_{pre}*(1-Pr_{err})&space;&plus;&space;(1-Err_{pre})*Pr_{err}&space;&plus;&space;(Err_{pre}&space;*&space;Pr_{err}&space;*&space;2/3))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Pr_{err}'&space;=&space;Err_{pre}*(1-Pr_{err})&space;&plus;&space;(1-Err_{pre})*Pr_{err}&space;&plus;&space;(Err_{pre}&space;*&space;Pr_{err}&space;*&space;2/3))" title="Pr_{err}' = Err_{pre}*(1-Pr_{err}) + (1-Err_{pre})*Pr_{err} + (Err_{pre} * Pr_{err} * 2/3))" /></a>

This error probability is converted back to a phred-scaled quality:

<a href="https://www.codecogs.com/eqnedit.php?latex=Q_{call}&space;=&space;-10&space;*&space;log10(Pr_{err}')&space;" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q_{call}&space;=&space;-10&space;*&space;log10(Pr_{err}')&space;" title="Q_{call} = -10 * log10(Pr_{err}')" /></a>

Therefore, the probability used for the final consensus base quality is the posterior probability of the source molecule having the consensus base given the observed reads with the same molecular tag, all the way from sample extraction and through sample and library preparation, through preparing the library for sequencing (ex. amplification, target selection), and finally, through sequencing.

Finally, any consenus base having quality less than the minimum is masked ('N').

## Caveats
This assumes:

- each end of a pair is independent, and does not jointly call bases that overlap within a pair.
- indel errors in the reads are not considered in the consensus model.