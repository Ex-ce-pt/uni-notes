
Way to modify:
- Add DNA permanently or transiently.
- Edit own genome.

==link to genetics of development==
Want to inject transformation plasmids into the posterior end of the syncytial blastoderm.
The posterior end has future germ cells.
Syncytial blastoderm has lots of open nuclei.
The grown organism doesn't exhibit the expected phenotype but the offspring does.

## DNA transposons

Inverted repeats in the edges.
**Transposase** - enzyme that cuts the transposon out and incorporates in somewhere else.

After cutting out transposons leave gaps in the DNA.
Depending on which chromosome is used to repair the cut, the transposon may or may not appear in the same place again.

Can encode a transposon on a transformation plasmid & transposase on a helper plasmid and inject.

**Ti transformation** - in plants; use bacteria to insert the genes into the plant cells.

## Retroviral transduction

**Retrovirus** - has RNA, uses reverse transcriptase to incorporate own DNA into host cells.

Recombinant retrovital DNA - long terminal repeats + packaging signal + gene of interest.
Helper plasmid - reverse transcriptase + integrase + capsid proteins; no LTRs, so can't pack into virions.
Put both into packaging cells → get virions with only recombinant DNA.

Infect the host, the genes get incorporated.

## Using transgenes

If the gene is missing and a phenotype is lost, try adding it back & see if it rescues the phenotype.

Make sure to include the promoters & enhancers so the gene is actually transcribed.

Can introduce whole new genes into the organism, e.g. to synthesise chemical compounds.


## CRISPR

Break the double strand, connect the ends.

**Non-homologous end joining (NHEJ)** - just joins the 2 ends together; error-prone, short deletions/insertions.
**Homology-directed repair (HDR)** - uses the homologous strand as a primer to resolve the cut.

CRISPR/Cas9 system - currently the preferred technology.

> Bacteria store viral genome in regularly interspaced repeats and use it to match to the viral genome in the cell.
> PAM site - NGG site recognised by Cas9; this is where the cut is made.

If a lot of DNAs that are homologous to the ends of the cut DNA strand are present, HDR allows to integrate new genes.

#### Edited Cas9

Can modify the structure of Cas9 to do other things.

Can remove one of the active sites & pair it w/ deaminase/glycosylase.
One strand is cut, the other changes a single base pair.

Prime editors - Cas9 fused w/ reverse transcriptase to add or remove nucleotides; very precise & selective.

## Conditional knock out

Cross heterozygous individuals to make homozygous mutants.
If the gene is essential, the homozygous mutant never develop.

**Conditional knock out gene** - gene is functional, but can be deactivated in certain conditions.

**Cre/loxP** - phage replication system; brings 2 homologous sites together & cuts it out.

Introduce loxP sites around the gene using CRISPR/Cas9.
Put *cre* gene under a specific promoter.
When expressed, cre protein cuts out the genome in between of homologous loxP sites.

