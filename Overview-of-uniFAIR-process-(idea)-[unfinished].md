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
        * To get all data for a table (double-check this): https://www.encodeproject.org/experiments/@@listing?format=json&frame=object
        * Download all tables directly.
  * Import data from database
  * Import data from files
* Transform original content into tables in at least second normal form ([2NF](https://en.wikipedia.org/wiki/Database_normalization#Satisfying_2NF)):
  * Check API limitations on request rate
  * Recursively, for each table:
    * Create a cleaned copy of the table
    * For each attribute:
      * If the attribute contains content which is part of the original table, keep it as it is
      * If the attribute contains a reference or list of references to another table:
        * Record the (table_from, attr_from) -> (table_to, attr_to)-mappings for joins, using a specific identifier ( (ENCODE: @id?):
          * Example: ("experiment", "replicates") -> ("replicate", "@id")
          * ENCODE update: We previously assumed we needed to extract the identifiers from the objects from other tables that the API embeds into the main table (the one in the URL). However, adding "frame=object" returns the content with identifiers directly as specified in the main table, making this task much simpler
        * Create a specific table for this reference, in order to support lists:
          * Example: Table "experiment-replicate" with columns "experiment.@id", "replicate.@id"
        * Store the identifier for all referenced records in such a reference table
        * Once this is done, delete the complete row from the cleaned table
        * For each identifier in other table (NB: no need for this for ENCODE, just download all tables directly):
          * If we haven't already done so for the identifier in question:
            * Download JSON object from specific API call using identifier and add to table (creating it if it does not already exist)
              * Example: Create a new table "replicate" and add all attributes from the result of the URL https://www.encodeproject.org/replicates/f0e1ccf6-fe24-4c5c-b332-9727baea48db/?format=json
              * Recursively clean the new table once 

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


