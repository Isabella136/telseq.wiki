## Rationale for This Change
The introduction of the new `find_overlap.py` script meant that it was no longer necessary for the `gen_resistome_and_mobilome.py` script to identifying MGE sequences that overlapped with ARG sequences. Instead, the list of overlapped MGEs—which is outputted during the `overlap` rule—was added as input to the `resistome_and_mobilome` rule.

However, the introduction of the overlapped MGEs list was far from enough; one of the primary reasons why the pipeline had to be updated in the first place includes the fact that in a few cases, an overlap between an ARG alignment and an MGE alignment occured due to a homologous fragment of DNA shared between the two sequences. The key here is to identify which alignment should be kept, which could only be done through the reorganization of the `gen_resistome_and_mobilome.py` script.

## Technical Explanation of the Script
### First Half of Resistome Analysis
The previous version of the `gen_resistome_and_mobilome.py` script oversaw the completion of resistome analysis before the initiation of mobilome analysis. This has however changed due to the need of determining which alignment should be kept in the scenario provided in the rationale.

The first half of resistome analysis didn't change; the script still traverses the SAM file that was generated in the `align_to_megares` rule, skipping the reads that are unmapped and, if specified by the user, secondary alignment. If using the long-read strategy, the alignment will be skipped if its length doesn't pass the specified threshold. Otherwise, the alignment is kept, and information on the gene, antimicrobial class, resistance mechanism, and ARG group is updated. 

However, one the SAM file has been traversed, the script pauses resistome analysis and goes right ahead with mobilome analysis
### Mobilome Analysis
