
Mendel's principles + Darwin's ideas

**Population** - a group of interbreeding individuals of a single species living in the same time & place.
**Gene pool** - all alleles of every gene in the population.

Population may change in:
- size
- geographic location
- genetic composition

Polymorphism - a gene displays variation within a population
==check==


Allele frequency - frequency of the allele in the population; $\frac{\# of A alleles}{\# of all alleles.}$
Total frequency: $p + q = 1$
Genotype frequency - frequency of the genotype in the population; $\frac{\# of individuals w/ the genotype}{total \# of indivuduals}$.
All add up to 1, again.


estimating allele frequency in population
need to make assumptions
factors that affect allele & genotype frequencies:
- population size
- mating system
- mutations
- migration (incoming individuals)
- differences in fitness


Hardy-Weinberg equilibrium (HWE)
correlates allele & genotype frequencies
5 simplifying assumptions:
- population has an infinite \# of individuals
- individuals mate at random
- no new mutations
- no migration
- genotypes have no effect on fitness

prediction: allele & genotype frequencies will be constant from one generation to the next

==the math==

for any set of allele frequencies only 1 set of genotype frequencies results in HWE


## Factors violating HWE

#### Population size

Random chance at play.
**Fixation of allele** - allele is the only one in the population; allele frequency = 1.
**Loss of allele** - none of the individuals have the allele any more; allele frequency = 0.
Both happen in small populations.
Lethal alleles are not completely lost (in infinite populations) because in an infinite population there are always carrier heterozygotes.
Small populations may loose heterozygotes by random chance.

#### Mating

**Assortative** - mating not randomly.
**Positive assortative** - mating to similar phenotypes.
**Negative assortative** - mating to different phenotypes.

**Inbreeding** - mating between genetically related individuals.
**Outbreeding** - mating between genetically unrelated individuals.

Self-fertilisation is the most extreme form of inbreeding.
$f(\text{homozygotes}) \uparrow$, $f(\text{heterozygotes}) \downarrow$, allele frequencies **constant** - alleles simply get rearranged.
![[inbreeding.png|751]]

> Random mating will give HWE in 1 generation!
> Not true for sex linked genes.

==Q: why does random mating give HWE in 1 generation?==
==Q: why treat females as a different population in example 5?==

#### Mutations

Add new alleles but **don't alter** the equilibrium.
Usually the mutation rate is pretty low: $10^{-5} - 10^{-6} /\text{generation}$
Every generation the allele frequencies change.

$$
\begin{flalign}
&f(A) = p, \space f(a) = q \\
&u \text{ - mutation rate of } A \rightarrow a \text{, assume the reverse doesn't happen} \\
&\Delta q = up \\
&q_{n+1} = q_n + \Delta q, \space p_{n+1} = 1 - q_{n+1}
&\end{flalign}
$$

After any \# of generations:
$$
\begin{flalign}
&(1 - u)^t = \frac{p_t}{p_0} \text{, where:} \\
&u \text{ - mutation rate} \\
&t \text{- \# of generations} \\
&p_0 \text{- } f(A) \text{ in the starting generation} \\
&p_t \text{- } f(A) \text{ after } t \text{ generations}
&\end{flalign}
$$


#### Migration

Also introduces new alleles, need to know the migration rate & gene pool of the migrating population.
Every generation the allele frequencies change.

==formula==


#### Selection

**Directional** - favours 1 extreme phenotype.
**Stabilising** - favours intermediate phenotype
**Disruptive (diversifying)** - favours 2 extreme phenotypes & removes intermediate phenotypes.

![[selection-types.png]]


