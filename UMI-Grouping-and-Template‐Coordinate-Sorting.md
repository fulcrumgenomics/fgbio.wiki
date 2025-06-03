# Overview
 
Identify reads or read pairs that originate from the same source molecule based on their genomic positions and UMI. Broadly this process consists of:
* Grouping reads together by mapping coordinates and UMIs into templates sorted in the template-coordinate order.
* Filtering the templates.
* Sub-grouping the templates by their UMI sequence.

## Template-Coordinate Sorting
`GroupReadsByUmi` internally sorts reads into templates in template-coordinate order. Template-coordinate sorts reads by:

1. the earlier unclipped 5' coordinate of the read pair
1. the higher unclipped 5' coordinate of the read pair
1. library (from read group)
1. the unique molecular identifier (MI tag)
1. read name
1. if R1 has the lower coordinates of the pair

Reads assigned to templates and grouped together by `GroupReadsByUmi`, having the same MI, will also have the same outer start/stop. Because the 5′ coordinate is strand-aware (based on read orientation) the reads from opposite strands, even with the same UMI and position, will not be in the same template and not grouped together. 

The SAM header represents sort order (SO) is `unsorted`, the group order (GO) is `query`, and sub-sort (SS) is `template-coordinate`.

## Filtering reads and templates
GroupReadsByUmi applies filtering of reads and templates to try and avoid the grouping (and thus creation of consensus reads) of reads from a single original molecule into two or more separate groups. During grouping, reads and templates are filtered out as follows:

* Templates are filtered if all reads for the template are unmapped
* Templates are filtered if any non-secondary, non-supplementary read has mapping quality < 'min-map-q'
* Templates are filtered if R1 and R2 are mapped to different chromosomes and '--allow-inter-contig' is false
* Templates are filtered if any UMI sequence contains one or more 'N' bases
* Templates are filtered if '--min-umi-length' is specified and the UMI does not meet the length requirement
* Reads are filtered out if flagged as secondary and '--include-secondary' is false
* Reads are filtered out if flagged as supplementary and '--include-supplementary' is false

## Grouping of UMIs
The grouping of reads from their UMIs is performed by one of four strategies:

1. identity: only reads with identical UMI sequences are grouped together. Internally, the identity method has a different implementation than the edit or adjacency methods. It's much simpler and likely faster. The edits value should be set to zero. This approach can help with data exploration, but it should usually be avoided because errors in the UMI can split reads from the same original molecule into multiple groups.
1. edit: reads are clustered into groups such that each read within a group has at least one other read in the group with <= edits differences and there are inter-group pairings with <= edits differences. Effective when there are small numbers of reads per UMI, but breaks down at very high coverage of UMIs.
1. adjacency: a version of the directed adjacency method described in umi_tools (http://dx.doi.org/10.1101/051755) that allows for errors between UMIs but only when there is a count gradient.
1. paired: similar to adjacency but for methods that produce a template such that a read with A-B is related to but not identical to a read with B-A. Expects the UMI sequences to be stored in a single SAM tag separated by a hyphen (e.g. 'ACGT-CCGG') and allows for one of the two UMIs to be absent (e.g. 'ACGT-' or '-ACGT'). The molecular IDs produced have more structure than for single UMI strategies and are of the form '{base}/{A|B}'. E.g. two UMI pairs would be mapped as follows AAAA-GGGG -> 1/A, GGGG-AAAA -> 1/B. The paired method is intended for duplex sequencing applications where the two ends of the molecule (seen in R1 and R2 respectively) each contain a UMI and the UMIs are applied in such a way during library construction that the top and bottom strand of the same molecule end up with the same UMIs (albeit inverted between R1 and R2). 

Strategies 'edit', 'adjacency', and 'paired' make use of the '--edits' parameter to control the matching of non-identical UMIs.

Here we've shown how `GroupReadsByUmi` assigns reads to groups. Look to `CallMolecularConsensusReads` to use those groups to create families and output one consensus read per family in [Calling Consensus Reads](https://github.com/fulcrumgenomics/fgbio/wiki/Calling-Consensus-Reads).