# Authi 1.0: Clinical Note Analysis System

## Overview
Authi 1.0 is an AI system designed to analyze clinical notes to identify and extract medical entities (terminology, symptoms, and family history indicators) for specific medical conditions. This system leverages a predefined knowledge base of medical terms associated with target conditions and employs a keyword-matching approach to extract relevant information from raw clinical text.

## Target Conditions
Authi 1.0 is currently configured to identify entities related to the following conditions:
- Cardiac Failure
- Hypertension
- Diabetes insipidus
- Diabetes mellitus type 1
- Diabetes mellitus type 2

## Functionality
1.  **Medical Entity Knowledge Base**: A structured dictionary (`medical_entities`) serves as the core knowledge base, mapping each target condition to a list of associated medical terms, symptoms, and family history indicators.
2.  **Clinical Note Preprocessing**: Although a ClinicalBERT tokenizer is loaded, the current keyword matching logic operates on the raw, lowercased text of the clinical notes for case-insensitive matching.
3.  **Keyword/Entity Matching**: The system iterates through the provided clinical note, identifies occurrences of terms from its `medical_entities` knowledge base, and links them back to their respective conditions.
4.  **Analysis Output**: The system outputs identified conditions along with the specific medical terms extracted from the note that triggered the identification.

## How to Use

### Prerequisites
-   Python 3.x
-   `transformers` library (installed via `pip install -U transformers`)

### Setup
Ensure you have executed all the code cells in the notebook, which include:
1.  Installation of the `transformers` library.
2.  Loading of the ClinicalBERT model (though not directly used in the current keyword matching logic).
3.  Definition of the `medical_entities` dictionary.
4.  Definition of the `preprocess_note` function (tokenizer). However, the `authi_1_0_analyze_note` function primarily uses the `match_entities` function, which performs case-insensitive string matching on the raw text.
5.  Definition of the `match_entities` function for keyword extraction.
6.  Definition of the `authi_1_0_analyze_note` core function.

### Running Authi 1.0
To analyze a clinical note, simply call the `authi_1_0_analyze_note` function with your note as a string:

```python
sample_note = (
    "Patient presents with a history of high blood pressure (HTN) and recent complaints of shortness of breath (SOB). "
    "Family history includes FHx heart disease. "
    "Recent labs show elevated glucose levels, indicating possible DM2. "
    "Patient also reports excessive urination and polydipsia, which could suggest DI. "
    "There is no indication of juvenile diabetes."
)

analysis_results = authi_1_0_analyze_note(sample_note)

print("--- Authi 1.0 Analysis Results ---")
if analysis_results:
    for condition, entities in analysis_results.items():
        print(f"Condition: {condition}")
        print(f"  Identified Terms: {', '.join(entities)}")
else:
    print("No relevant medical conditions or entities identified.")
print("------------------------------------")
```

This will output the identified conditions and the corresponding terms found in the note.

## Example Output
```
--- Authi 1.0 Analysis Results ---
Condition: Cardiac Failure
  Identified Terms: FHx heart disease, shortness of breath
Condition: Hypertension
  Identified Terms: HTN, high blood pressure
Condition: Diabetes insipidus
  Identified Terms: DI, excessive urination, polydipsia
Condition: Diabetes mellitus type 1
  Identified Terms: juvenile diabetes, polydipsia
Condition: Diabetes mellitus type 2
  Identified Terms: DM2, polydipsia
------------------------------------
```

## Future Enhancements
-   **Advanced Entity Recognition**: Integrate the loaded ClinicalBERT model for more sophisticated Named Entity Recognition (NER) or semantic similarity matching to capture nuanced or implied medical entities and improve contextual understanding (e.g., negation detection).
-   **Confidence Scoring**: Develop a mechanism to assign confidence scores to identified conditions based on the number, specificity, and context of extracted keywords.
-   **User Interface**: Create a simple interface for easier interaction with the system.
