# awesome-pii
List of repos related to PII detection and anonymization

[![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Tools](#tools)
  - [Tabular / structured](#tabular--structured)
  - [Text](#text)
  - [Image](#image)
  - [Other](#other)
- [ML models for PII detection and association](#ml-models-for-pii-detection-and-association)
- [Anonymization / Pseudonymization](#anonymization--pseudonymization)
- [Evaluation and analysis](#evaluation-and-analysis)
- [Datasets](#datasets)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Tools

### Tabular / structured

1. [ARX](https://arx.deidentifier.org/)
1. [k-Anonymity](https://github.com/Nuclearstar/K-Anonymity)
1. [DICOM-anonymizer](https://github.com/KitwareMedical/dicom-anonymizer) 
1. [PII Catcher](https://github.com/tokern/piicatcher): PIICatcher is a scanner for PII and PHI information. It finds PII data in your databases and file systems and tracks critical data.
1. [Tools for Health Data Aninymization](https://github.com/microsoft/Tools-for-Health-Data-Anonymization) 
1. [PII Application](https://github.com/PovertyAction/PII_detection): This application identifies likely PII (personally identifiable information) in a columnar dataset. 
1. [Data profiler](https://github.com/capitalone/DataProfiler): The DataProfiler is a Python library designed to make data analysis, monitoring and sensitive data detection easy.

### Text

*  [Microsoft Presidio](https://github.com/microsoft/presidio)
*  [Deduce](https://github.com/vmenger/deduce): de-identification method for Dutch medical text
*  [pii-filter](https://github.com/HabaneroCake/pii-filter): A library for detecting, parsing, and removing personally identifiable information from strings and objects. (experimental)
*  [presidio-redefiner](https://github.com/Jungroo-AI/presidio-redefiner): A Presidio recognizer that uses ReDefiNER, so the kinds of PII to detect are defined in a plain-English rulebook.

### Image

1. [Dicom DEID](https://github.com/pydicom/DEID) 
1. [Microsoft Presidio Image Redactor](https://github.com/microsoft/presidio/tree/main/presidio-image-redactor)



### Other

## ML models for PII detection and association
1. [BERT transfer learning](https://github.com/arnobiomorelix/berttransferlearning)
2. [ReDefiNER PII](https://huggingface.co/jungroo-ai/redefiner-pii): A 0.8B rule-following model with a ready-made rulebook for detecting and masking 20 kinds of personal data in text; runs on a CPU.


## Anonymization / Pseudonymization
1. [piidetect](https://github.com/edwardcooper/piidetect): Detect and pseudoymize PII in text.
1. [Presidio Anonymizer](https://github.com/microsoft/presidio/tree/main/presidio-anonymizer)

## Evaluation and analysis

1. [Microsoft Presidio Evaluator](https://github.com/microsoft/presidio-research) 
1. [Text Anonymization Benchmark (TAB)](https://github.com/NorskRegnesentral/text-anonymisation-benchmark):  Open-source corpus for text anonymization. It comprises 1,268 English-language court cases from the European Court of Human Rights (ECHR).
1. [Nerevaluate](https://github.com/MantisAI/nervaluate): nervaluate is a python module for evaluating Named Entity Recognition (NER) models as defined in the SemEval 2013 - 9.1 task.

## Datasets

1. [JobStack](https://github.com/kris927b/JobStack)
1. [Text Anonymization Benchmark (TAB)](https://github.com/NorskRegnesentral/text-anonymisation-benchmark):  Open-source corpus for text anonymization. It comprises 1,268 English-language court cases from the European Court of Human Rights (ECHR).
1. [Email datasets](https://github.com/Mithileysh/Email-Datasets): Email datasets such as the Enron dataset and Hillary Clinton's emails dataset.
1. [Name Dataset](https://github.com/philipperemy/name-dataset): Provides information about names: Popularity (rank), country (105 countries are supported) and gender.
1. [A DICOM dataset for evaluation of medical image de-identification (Pseudo-PHI-DICOM-Data)](https://wiki.cancerimagingarchive.net/plugins/servlet/mobile?contentId=80969777#content/view/80969777): A DICOM dataset that can be used to evaluate the performance of de-identification algorithms.
