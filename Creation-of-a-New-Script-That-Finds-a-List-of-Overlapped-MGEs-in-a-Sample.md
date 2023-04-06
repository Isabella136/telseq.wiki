# Creation of a New Script That Finds a List of Overlapped MGEs in a Sample

## Rationale for This Change

The role of the `find_overlap.py` script in the overall `telseq` pipeline is to use the list of reads retrieved from the sample to identify listed MGEs that are significantly overlapping with an ARG. The necessity of this step comes from the fact that MGE databases aren't well-curated and therefore may include ARG sequences. In comparison, the MEGARes database is constantly updated and regulated; therefore, all reference sequences in the database have been confirmed to be ARGs. 

To eliminate the risk of misidentifying ARG sequences as MGE sequences, the previous version of the `telseq` pipeline would remove any MGE alignment that had at least one base of overlap with and ARG alignment in the same read. However, this solution wasn't ideal since it also could remove valid MGE sequences that only overlapped ends with and ARG—a phenomenon known as a overlapping chimeric sequence. Additionally, it also removed valid MGE sequences that contained a relatively small fragment of DNA that was homologous to another small fragment of DNA in an ARG alignment.

## Technical Explanation of the Script

The new solution consists of using the new `find_overlap.py` script which has been added to the `telseq/workflow/scripts` directory.  Using the alignment information from SAM files generated in the `align_to_megares` and `align_to_mges` rules, the script organizes all overlaps by pairs of ARGs and MGEs. Then, for each pair of genes, the script iterates through all reads that aligned to both genes and calculate the overall coverage of the overlap:
* If the same threshold is specified for ARGs and MGEs, the script will calculate the overlap coverage with respect to the smaller sequence.
* If two different thresholds are specified, it multiplies the length of the ARG with the ARG threshold as well as the length of the MGE with the MGE threshold. The script will then calculate the overlap coverage with respect to the sequence of the gene that yielded the lower value.

If the overall coverage of the overlap reaches the specified threshold, the script will then add the current MGE to the list of MGE accessions that significantly overlapped with an ARG. This list will then later be used in the `resistome_and_mobilome` and `find_colocalizations` rules
