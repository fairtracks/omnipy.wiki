Born out of the needs of the FAIRtracks project (Webpage: https://fairtracks.github.io/. Publication: https://doi.org/10.12688/f1000research.28449.1), uniFAIR (the Universal FAIRification Engine) is a general data and metadata processing framework with reusable modules (e.g., import/export, identifier matching, ontology mapping, batch string error correction, model conversion, validation) that allows users to create pipelines customized to their specific FAIRification process.

As initial use cases, we will consider the following two scenarios:
* Transforming ENCODE metadata into FAIRtracks format
* Transforming TCGA metadata into FAIRtracks format

Nomenclature:
* uniFAIR is designed to work with content which could be classified both as data and metadata in their original context. For simplicity, we will refer to all such content as "data".

Overview of the proposed FAIRification process:
* Import data from original source:
  * Import data from API endpoints providing JSON content
    * General interface to support various API endpoints
    * ENCODE and TCGA implementations of this interface
      * ENCODE:
        * Identify where to start (Cart? Experiment?)
  * Import data from database
  * Import data from files
* Transform original content into tables in at least second normal form ([2NF](https://en.wikipedia.org/wiki/Database_normalization#Satisfying_2NF)):
  * Check API limitations on request rate
  * Recursively, for each table, store top-level attributes, and for each 2-level attribute:
    * For all attributes that reference other tables:
      * Record the (table_from, attr_from, table_to, attr_to)-mappings for joins:
        * Example ("Experiment", "Biosample", "Biosample", "@id")
      * Create a specific table for this reference, in order to support lists:
        * Example: experiment-biosample: Experiment.@id, Biosample.@id
      * Store the identifier (ENCODE: @id?) for all referenced records in the specific reference table
      * Delete the rest
      * For each referenced record in other table:
        * If we haven't already done so:
          * Download JSON object from specific API call using identifier and add to table
* Create FAIRtracks tables based upon downloaded tables:
  * For each FAIRtracks table:
    * Define a starting table in the original data
    * For each FAIRtracks attribute:
      * Manually find the path in the original data that this maps to (possibly with some logic)
        * Experiments:organism (FAIRtracks) -> Experiments.Biosamples.Organism.scientific_name
      * Automatically join tables to get primary keys and attribute value in the same table:
        * Example: experiment.biosample JOIN biosample.organism JOIN organism:
          * Experiments.local_id, Organism.scientific_name
      * Add values for that attribute to the FAIRtracks table
* For all FAIRtracks attributes with ontology terms: Convert terms using required ontologies
* Other FAIRtracks specific value conversion
* Manual batch correction of values (possibly with errors), probably using Open Refine
* Validation of FAIRtracks document
 


  * Suggestion: we will use Pandas DataFrames as the core data structure for tables, given that the library provides the required features (specifically Foreign key and Join capabilities)


