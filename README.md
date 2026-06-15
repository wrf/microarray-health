# health info from microarray data #
Extract health-relevant information from the [23andme.com](https://www.23andme.com/) raw microarray data

## data sources ##
Using SNP catalogs from [NCBI ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/)

## processing steps ##
The 23andme raw data is given as a tab-delimited text file, with 4 columns. 
The RSID and genotype are essentially the only two that matter, since the RSID will match to the right position in the current human genome build.
Otherwise, `chromosome` and `position` can be useful later for visualization or sorting purposes.

```
# rsid	chromosome	position	genotype
rs548049170	1	69869	TT
rs13328684	1	74792	--
rs9283150	1	565508	AA
```

In my version, they state:

> "We are using reference human assembly build 37 (also known as Annotation Release 104)"

