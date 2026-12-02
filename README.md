[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000551-blue)](https://doi.org/10.82901/nemar.nm000551)

# NIRS Transfusion data set

Source dataset: "NIRS Transfusion data set" (Mendeley Data v1, https://doi.org/10.17632/68g278cx8t.1, CC-BY-4.0). Authors as listed by the source: Kiran Kumar Balegar V.
Associated data article: https://doi.org/10.1016/j.dib.2022.108824

Cerebral and splanchnic regional oxygen saturation in stable preterm infants receiving an elective red blood cell transfusion, 1 sample per second.

This BIDS-NIRS conversion holds 29 recording(s) from 29 participant label(s). Dataset type: derivative.

## What the data are
- One recording per infant: cerebral rSO2 (sheet 'Head') as the SNIRF data channel with label StO2, unit %.
- Splanchnic rSO2 (sheet 'Abdomen') is kept as a SNIRF aux channel named StO2_splanchnic_abdomen_not_brain.
- Time is the source's 'Time in sec' shifted to start at the first sample with data; the event time_zero marks the source's time 0 (the transfusion reference; negative times were before it).

## What was changed in conversion
- Spreadsheet columns converted to SNIRF; values unchanged; missing samples stay NaN.
- Leading and trailing rows with no data for an infant are not copied.
- The 'Abdomen' sheet has its own time column; its values are placed on the 'Head' time base by exact time stamp (no interpolation); abdomen times absent from the Head sheet are not copied.

## Not stated by the source (left n/a, NaN or nominal)
- Device and wavelengths: probe/wavelengths is [0, 0], a placeholder required by readers.
- Optode positions (NaN).

## Reading the files
StO2 has no channel type in released MNE (1.13.2), which cannot open these files; mne-python PR #14608 reads them as misc. h5py or pysnirf2 read them directly.

## Ethics
Ethics statement, verbatim from Europe PMC full text PMC9803924 (doi:10.1016/j.dib.2022.108824, Data in Brief data article for this dataset), section Ethics Statements:

> The study protocol, including parental consent, was approved by the human research ethics committee, Nepean Blue Mountain Local Health Committee (Approval number: Study 12/67 - HREC/12/NEPEAN/148).
