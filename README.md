<a className="gh-badge" href="https://datahub.io/core/london-transport"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

London's buses carried about 1.8 billion journeys in the year to March 2026, a fifth fewer than before the pandemic; the Tube is down by about an eighth. The data counts journeys on Transport for London's buses, Underground, DLR, trams, Overground, Elizabeth line and cable car in each four-week period since 2010, or since the service opened or was first counted. Source: [London Datastore, journeys by type of transport](https://data.london.gov.uk/download/public-transport-journeys-type-transport/a7a69c22-150c-49f3-a1fd-90d4c24d98d4/tfl-journeys-type.xls) (Excel file).

The data is updated monthly by a scheduled GitHub Actions job.

### Data

The dataset is inside data folder. The data presents number of journeys on the public transport network by TFL reporting period, by type of transport. Data is broken down by bus, Underground, DLR, tram, Overground, cable car and TfL Rail. **The TfL Rail column is the Elizabeth line from May 2022**, when that service took the new name; it now carries more journeys than the Overground.

* Period lengths are different in periods 1 and 13, and the data is not adjusted to account for that.
* Docklands Light Railway journeys are based on automatic passenger counts at stations.
* Overground and Tram journeys are based on automatic on-carriage passenger counts. 
* Reliable Overground journey numbers have only been available since October 2010.

The cable car opened on 28 June 2012 as the Emirates Air Line. It is now called the London Cable Car.

### Preparation

You will need Python 3.6 or greater and dataflows library to run the script

To update the data run the process script locally:

```
# Install dataflows
pip install -r scripts/requirements.txt

# Run the script
python scripts/london_public_transport_journeys.py
```

## Automation
Up-to-date (auto-updates every month) london-transport dataset could be found on the datahub.io: https://datahub.io/core/london-transport

## Source and licence

The figures are Transport for London's, taken from the London Datastore. The [London Datastore page for the file](https://data.london.gov.uk/dataset/public-transport-journeys-by-type-of-transport-ep8ow) gives the licence as [Open Government Licence v2](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/2/), which lets you copy, publish, adapt and use the data, commercially or not, as long as you acknowledge the source.
