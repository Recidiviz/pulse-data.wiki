# Recidiviz Data Ingest

**Table of Contents**

- [Recidiviz Data Ingest](#)
	- [Ingest](#)
		- [General structure For Individual Ingest](#)
		- [General structure For Aggregate Ingest](#)
                - [First time runs for aggregate ingest states](#)
	- [Access and security](#)
	- [Respecting other corrections system users](#)
	- [Policy restrictions](#)
	- [Rate limiting](#)
	- [Contact info](#)


All prison systems provide search engines, used to look up people's locations. These vary in function and in how you
query them - some require just a last name, other require a full first and last name. Some show people who've been
released, others don't. Most of them provide back a list of people who matched the query, their birth dates, and the
facility they're currently being held in.

The ingest pipeline in general is designed to take bad, uneven data that exists in various forms and produces a unified, and generalized jail dataset.  There are currently three forms of ingest: individual region ingest, aggregate ingest, and direct ingest.

Ingest
------
### General structure For Individual Ingest
All individual level scrapers have a corresponding jail that they are scraping.  The flow for a scraper looks like this:

* A nightly cron job (9pm in the regions time) will call the `start` command on a scraper.
* Upon receiving start, a region opens a session and adds the first task for a region to its task queue
* Every task makes a request to a page and either adds more work on to the queue, or scrapes data from the page and puts it into the structured [ingest_info](https://github.com/Recidiviz/pulse-data/wiki/Ingest-Info-object) object.  For more information on the task types and what the individual level scrapers need to implement, see [Create a Scraper](https://github.com/Recidiviz/pulse-data/wiki/Create-a-scraper)
* Each get request goes through a proxy so as to protect the appengine IP and reduce odds of getting banned from a webpage
* For every task that scrapes data, it throws the ingest_info on a pubsub topic for later processing
* Once a region is done scraping, a batch_persistence process is triggered which reads all of the messages from the topic and writes it all in one swoop.  Every person goes through entity matching, data conversion, and validation.  The output is a standardized object that is written to the database.

### General structure For Aggregate Ingest
In addition to ingesting individual regions, we also regularly ingest state aggregate reports.  The state aggregate reports follow a very different flow.  We have two GCS buckets which coordinate the aggregate behaviour.  The first is a bucket where we download the files which trigger a cloud function if that report has not been downloaded yet.  If the report is processed successfully, it is moved to the processed bucket which prevents it from being downloaded again.

* Scrape the site and return links to all existing PDF reports
* Check each link against the `processed` bucket
* If it does not exist, download it to the `reports` bucket
* Once downloaded, a cloud function is triggered which hits an endpoint
* The endpoint will cause the file to be downloaded and processed using Tabula
* Once processed, the file is moved to the `processed` bucket so it is not downloaded again

We have aggregate ingest scraping for:

* Florida
* New York
* California
* Georgia
* Tennessee
* Kentucky
* Hawaii
* Texas

##### First time runs for aggregate ingest states
The first time a state is run, the call to the endpoint may timeout because its downloading a lot of PDFs.  If this happens, just run it again, it is not a big issue because in theory there should only ever be one 'first run' of a state.  One important thing to note is that if a report fails to parse, and you don't intend to fix it, you must move the file to the `processed` bucket so that it doesn't re-download it every night.  Also note that if tables are dropped, all files must be moved out of the priocessed bucket or else no new data will be written.

#### Access and security
All scraper actions are made through server requests, with options passed as URL parameters. **All request handlers within
the Recidiviz data tools must be secured** to be callable only from the app itself (either a cron job or a scraping task),
or from a web browser by a project administrator.

Handlers which will only need to be called from the TaskQueue or by administrators in the browser can rely on setting
the `login: admin` option in `app.yaml`, which uses Google user authentication to enforce end-user requests. Project
administrators are defined in the Google Cloud Console settings.

The `login: admin` logic does not allow requests from cron jobs through. Handlers which may be called from cron jobs
should not use `app.yaml` to enforce access, and instead use the `auth.authenticate_request` decorator function on the
request handler. This will enable access from cron jobs, tasks, and administrators in the browser, and no one else.

*When testing using the local devserver, either of the two authentication types above will prompt an end-user in the browser
with fake authentication and a checkbox to 'Log in as administrator'. This enables local // offline testing.*

### Respecting other corrections system users
Since search systems are intended to benefit public and law enforcement users as well, it's critical that we
work in good faith to preserve the responsiveness of these systems for other users.

#### Policy restrictions
Corrections systems often mention specific restrictions on automated use of these systems in either a `robots.txt` file
directly under the top-level domain, or in site Terms and Conditions.

Whenever we build a new scraper, we verify that it adheres to any current versions of either of these two documents. We
don't yet have automated checking of changes to the `robots.txt`, but hope to get there in the near future.

#### Rate limiting
By default we restrict our queries to 5QPM.

We also try to automate scraping for times of day when other users of search systems are less likely to be using
them (e.g., 9pm - 9am) to further protect other intended user groups of these systems from any potential impact.

#### Contact info
Lastly, we provide a contact e-mail address in the scraper UserAgent string to allow administrators of a search
system to reach out to us if they notice a problem. It's important for us to be accessible to these groups in case
issues develop that we aren't aware of.

**Policy check**
Check for a `robots.txt` under the root domain name of the search site, and for Terms and Conditions on the
search site.

If either disallow scraping or scraping of the URL needed for search, make a note to Recidiviz administrators
and move on to working on a different region.

If scraping is allowed, make a note of the maximum rate prescribed for later.