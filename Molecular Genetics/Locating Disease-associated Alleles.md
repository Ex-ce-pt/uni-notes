
> Note: this note is very uninformative, because, to be completely honest, I have no idea what the lecture I just listened to was even about.

Diseases depend on both genetic & environmental factors.
Want to understand which gene/allele causes a specific disease, have the affected group to work with.
Nowadays can sequence the entire genome of patients and have lots of data to go off of.
Sometimes only sequencing the exome is sufficient.

Either way, the last step of any disease localisation study is to prove that the allele variant found is truly what is responsible for causing the disease in the first place.

**Haplotype** - genes that are inherited together.

## Monogenic disease

aka. Mendelian
- 1 gene
- [[Principles of Heredity#Extensions to Mendel|High penetrance]]
- Rare in population
- Clear inheritance pattern:
	**Autosomal dominant** - every generation, both sexes affected & transmit.
	**Autosomal recessive** - 2 affected parents transmit, common in inbreeding.
	**X-linked recessive** - males are affected, no father-to-son transmission.
	**X-linked dominant** - both sexes affected, no father-to-son transmission.

#### Step 1 - Define the inheritance pattern

Use [[Principles of Heredity#Pedigrees|pedigrees]] to get the history of the disease in the family.
Helps to rule out the X chromosome as the transmission vector.
Helps to establish the dominance relationship.
Also follow genetic markers through the [[Principles of Heredity#Pedigrees|pedigree]] (see [[#Step 2 - Positional cloning & Linkage analysis]] for genetic markers).

#### Step 2 - Positional cloning & Linkage analysis

Do genetic markers get inherited together with the disease?
Since we don't know which gene is responsible for the disease, we can define some sequences that we do know & trace them and how they correspond to the disease.
Common genetic markers: VNTR, SNP, etc.
Usually at regular distances (10 cM) so they're more likely to be inherited together.

$\theta \in [0; 0.5]$ - recombination fraction; recombinants per meiosis.
$\theta = 0$ - fully linked; always inherited together
$\theta = 0.5$ - fully unlinked; always inherited separately

Find the values of $\theta$ for recombinations between the genetic markers & the gene of interest (the gene is there when the phenotype is).

Pick the one w/ the highest $\theta$, because it's the closest to the gene of interest.

> Higher distance between 2 loci → more probable that recombination will occur between them.
> More of the chromosome's length statistically is available for recombination.
> ==TODO: mb move it to the note abt recombination

#### Step 3 - Statistical analysis

LOD score (logarithm of the odds) - measure of linkage of the gene of interest to the disease marker.
$L(x)$ - the score function ==Q: definition up to the researcher?==

$\text{LOD} = \log_{10} (\frac{L(\theta)}{L(0.5)})$
$\text{LOD} \ge 3$ - strong evidence of linkage.
$\text{LOD} \le 2$ - evidence against linkage.

#### Step 4 - Define the disease critical region

**Disease critical region** - the region of the chromosome the gene of interest may be in.
Just some neighbourhood around the genetic marker that correlated the most w/ the disease inheritance.

For all genes in the disease critical region, filter gene candidates by protein functions & expression patterns (which tissue expressed in).

#### Factors disrupting linkage analysis

1. **Heterogeneity** - different genes or alleles, same phenotype.
   Effectively different diseases manifesting very very similar symptoms.
2. **Phenocopy** - disease in a person without the risk allele.
   Maybe a person got the disease (e.g. cancer) by themselves, not through inheritance?
3. Reduced [[Principles of Heredity#Extensions to Mendel|penetrance]].

## Complex disease

aka. non-Mendelian
- Multiple genetic variants contribute to the disease.
- Strong environmental influence.
- Often very small effects in affected individuals.
- Most factors neither necessary nor sufficient to cause disease.
- Are not inherited in the Mendelian way.

**Heritability** - how well genetic difference (or similarity) line up w phenotypic difference (or similarity).
Estimated from twin studies and family occurrences.
High → the disease is usually inherited (genetically, obviously).
Low → the disease usually appears on its own, regardless of the genes.

**Concordance rate (heritability in twins)** - how often the disease is seen in both twins.

#### Linkage disequilibrium (LD)

New allele variant (disease-causing) appears in the ancestor.
The allele is changed in some places throughout the generations, but the affected individuals still have the precise disease-causing mutation.
Genetic markers still inherited with the disease.

#### Statistics for complex diseases

Use p-value to test whether the allele frequency ratio between healthy & affected individuals is significant.

==How do we get the p-value? If only I knew...==

**Odds ratio (OR)** - relative odds of developing the disease having the disease-causing allele.
$\text{OR} = 1$ - no association
$\text{OR} > 1$  - higher odds

