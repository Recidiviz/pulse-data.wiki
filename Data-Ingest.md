# Criminal Justice Data

Criminal justice data is notoriously difficult to manage, even more so to put into action to power reform efforts.  Getting data that’s fresh and granular enough to change policy and practice is a herculean task. Several key barriers inhibit access, understanding, and utility of criminal justice data, including incomplete documentation, insufficient sharing and tracking across systems, infrequent and irregular collection, and lack of standards in collection and measurement.

We ingest data from fragmented criminal justice data silos, including at least jails, probation, prisons, and parole. In each jurisdiction, we establish an automated process that brings in new, raw data nightly and runs it through a pipeline that transforms it into a standardized, universal format for analysis and product development.

The ingest pipeline is designed to take lossy, uneven data across many silos, that exists in various organizational structures with various assumptions, and produces a unified and generalized dataset.

# Ingest Channels
Broadly speaking, ingest is the direct exchange of data from justice agencies to the Recidiviz platform. This can take a number of forms, either push-based or pull-based, among many protocols and through various transfer mechanisms. Either way, we create one to many yaml files to control the mapping of their data into our schema and extend the appropriate controller logic.
* For push-based ingest, we create a secured upload location to which only the agency is permitted to write, and provide an encryption key and a simple upload command to agency IT staff, assisting them in integration testing. They set up a cron schedule to execute this command with their existing tools.
* For pull-based ingest, we schedule regular polls of the agency's system with whichever authentication scheme is made available. We only provide desired credential information to the agency IT staff and/or ensure they open up any firewall exceptions, as required.

## Protocols
Regardless of ingest channel, we can parse information provided in many different protocols. At present, this includes at least:
* **Flat files** - `csv`, `json`, `html`, and `xml` via our [data extractors](https://github.com/Recidiviz/pulse-data/wiki/Data-Extraction). Extending support to other flat file protocols is simply a matter of building a new implementation of the data extractor interface.
* **API requests** - requests directly to APIs that expose data with structured responses, typically as `json` or `xml`. Once the response is received, it is passed into the relevant data extractor as described above.
* **Database dumps** - for either push- or pull-based direct ingest, we are able to take in database dumps of a source data system, save it to a dedicated/isolated instance in our Cloud SQL cluster, and then query result sets out of that database dump to be processed.
* **PDF files** - via Tabula and Pandas, we can parse PDFs into structured tables of data as key-value pairs. This is a somewhat static setup as it relies on an understanding of how the PDFs are structured ahead of time. These PDFs are parsed via our PDF Parsing service hosted in Google App Engine.