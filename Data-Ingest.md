# Criminal Justice Data

Criminal justice data is notoriously difficult to manage, even more so to put into action to power reform efforts.  Getting data that’s fresh and granular enough to change policy and practice is a herculean task. Products that could drive behavior change and improve outcomes are rare because the data to power them isn’t in a usable state. Several key barriers inhibit access, understanding, and utility of criminal justice data, including friction in obtaining access, insufficient sharing and tracking across systems, infrequent and irregular collection, lack of standards in collection and measurement, and impenetrable reporting.

We ingest data from fragmented criminal justice data silos, including jails, probation, prisons, and parole. In each jurisdiction, we establish an automated process that brings in new, raw data nightly or weekly and runs it through a pipeline that transforms it into a standardized, universal format for analysis.

The ingest pipeline is designed to take lossy, uneven data across many silos, that exists in various organizational structures with various assumptions, and produces a unified and generalized dataset. There are currently three classes of channels for ingest: scrape-based individual-level ingest, scrape-based aggregate-level ingest, and direct ingest.

# Ingest Channels

## Scraping

Most correctional systems in America provide search engines, used to look up someone's location within the system, when they might be released, why they are there, and so forth. These vary in function and in how you query from them -- some require just a last name, others require a full first and last name. Some show people who've been released, others don't. Some of them provide a flat list of people who matched a particular query, their birth dates, but some require navigating a page-tree structure.

Our scraping platform provides a configuration-driven way to declare how a particular jurisdiction's data systems are structured and pull that information into our system at scale: **we scrape corrections data from nearly 1,000 counties and counting, every night.** Most of these scrapers require little code beyond boilerplate, just yaml.

### General scraper structure
All individual level scrapers have a corresponding data system that they are scraping.  The flow for a scraper looks like this:

1. A nightly cron job (typically 9pm in the region's local time) will call the `start` command on a scraper.
1. Upon receiving start, a region opens a new `Session` and adds the first task for a region to its task queue
1. Every task makes a request to a page and either adds more work on to the queue, or scrapes data from the page and puts it into the structured `ingest_info` object.
   1. For more information on the task types and what the individual level scrapers need to implement, see [Create a Scraper](https://github.com/Recidiviz/pulse-data/wiki/Create-a-scraper).
1. Each outbound request goes through a proxy so as to protect the Google Cloud Platform IP reputation and reduce odds of accidentally trigger DDoS protection.
1. For every task that scrapes data meant to be persisted (as opposed to merely passing through navigational structure), it throws the `ingest_info` on a Pub/Sub topic for [batch persistence](https://github.com/Recidiviz/pulse-data/wiki/Batch-Persistence).
1. Once a scrape session is complete, a batch persistence process is triggered which reads all of the messages from the topic and persists it all in one transaction. Every person's entity graph goes through entity matching, data conversion, and validation. The output is a standardized set of related objects that are written to the database.

### General scraper structure for aggregates

In addition to ingesting individual-level data via scraping, we also regularly scrape agency-published aggregate reports. The state aggregate reports follow a different flow to deal with a different, simpler kind of informational structure. These reports tend to be PDFs that contain tables with mostly consistently structured numbers: we persist these into dedicated aggregate tables which are stitched together in our data warehouse with aggregates calculated from individual-level data.

1. Scrape the site where the aggregate reports are published and return links to all published reports
1. Check each link against the Cloud Storage bucket that contains already processed aggregate reports
1. If it does not exist, download it to the Cloud Storage bucket that temporarily holds reports to be ingested
1. Once downloaded, a Cloud Function is triggered which calls an endpoint in our PDF Parsing service (hosted on Google App Engine)
1. The endpoint downloads the file to local memory and passes the file to the Java-based [Tabula](https://tabula.technology/) process (installed alongside our Python app in the Docker container)
1. Via Tabula and Pandas, the file is converted into a `dataframe` that contains key-value pairs for the ingested numbers, as well as contextual information to aid in downstream analysis and stitching, such as the publish timestamp and report granularity (e.g. weekly, monthly)
1. Once processing is complete, the file is moved to the "processed" bucket so it is not downloaded again by future ingest pipelines

We have aggregate-based scraping for approximately 10 states. Those numbers are stitched together with aggregates rolled up from individual-level ingest for the counties in those same states, where there is overlap.

#### First time runs for new aggregate jurisdictions
The first time a state is run, the call to the endpoint may timeout because it must downloading many PDFs. If this happens, just run it again: the process is idempotent, and subsequent attempts will only need to download fewer and fewer PDFs. One important thing to note is that if a report fails to parse, and you don't intend to fix it, you must move the file to the "processed" bucket so that it doesn't re-download it every night.

### Authentication
All scraper actions are made through server requests to our main platform application layer in Google App Engine, with options passed as query parameters. **All request handlers within the Recidiviz data tools require authentication** to be callable only from platform services themselves (e.g. a cron job or a scraping task),
or from an explicit API request by an authenticated admin user.

This is trivial to configure by adding the `@authenticate_request` decorator to request handler functions.

### Respecting other corrections system users
Since data systems are intended to benefit the public and agency staff, it's absolutely critical that we
work in good faith to preserve the responsiveness of these systems for other users. We strive our hardest to be good citizens.

#### Policy restrictions
Corrections systems often mention specific restrictions on automated use of these systems in either a `robots.txt` file directly under the top-level domain, or in site Terms and Conditions. Whenever we add a new scraper, we verify that it adheres to the latest version of both of these two documents.

#### Rate limiting
By default we restrict our queries to the highly conservative 5 queries per minute.

We also automate scraping for times of day when other users of data systems are less likely to be using
them (i.e. starting at 9pm local time and stopping at 9am local time if the session is not yet complete) to further protect other intended user groups of these systems from any potential impact.

#### Contact info
We provide a contact e-mail address in the scraper's user agent string to allow administrators of a search
system to reach out to us if they notice any problem. It's important for us to be accessible to these groups in case issues develop that we aren't aware of.

#### Proxying
As mentioned under _General scraper structure_ above, we pass each outbound request through a proxy to ensure we don't damage the IP reputation of Google Cloud Platform, and avoid accidentally triggering DDoS protection and generating unnecessary late-night pages.