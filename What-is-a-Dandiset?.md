### Suggested layout for a dandiset

```
dataset_description.yaml
dataset_provenance.jsonld
/collected_data  
  /whatever_raw_form
  /additional_metadata
/standardized_data # in some organization  
  /sample1    
    /cell1
      /file1.nwb      
      /file2.nwb
/derived_data
```
The `dataset_description.yaml` file will contain metadata reflecting the keys described [in this specification](https://docs.google.com/document/d/1WvRr9J2Ums0-CQIcdUeFZakE2RPeagRnexUBFDiiV7w/edit?ts=5defc58b). The specification is evolving so please use the DANDI tools, which will reflect the latest version.

The `dataset_provenance.jsonld` file will contain a provenance graph for the dataset. Provenance can be captured using different mechanisms, but independent of encoding, always reflects transformations by either humans or software. The interpretability of provenance records requires a consistent vocabulary for provenance as well as an expectation for a consistent terminology for the objects being encoded. At the dataset level, provenance could be about the dataset itself, or about any entity in the dataset. This provenance may evolve as new data are added, which may include `collected_data`, `standardized_data`, and `derived_data`. One option is to make use of https://w3c.github.io/json-ld-syntax/#named-graphs.

### Examples of `some_organization`