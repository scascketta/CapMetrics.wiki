# Data Outages

### 12/19/2015 - Sat, 19 Dec 2015 19:08:26 -06:00 to Sat, 19 Dec 2015 20:47:00 -06:00.

The URL for CapMetro's vehicle positions feed changed for an unknown reason.

New URL is https://data.texas.gov/download/eiei-9rpf/application/octet-stream.


### 1/5/2016 - Tue, 5 Jan 2016 07:21:29 -06:00 to Tue, 5 Jan 2016 08:31:33 -06:00.

CapMetro's GTFS-RT vehicle position service was returning malformed protocol buffer responses.

### 3/6/2016 - Sun, 6 Mar 2016

CapMetro's GTFS-RT vehicle position service was returning empty protobuf responses.

### 3/19/2016 - 3/22/2016

The capmetricsd server has a non-root network-attached disk which ran out of space. I extended the monitoring and alerts to the disk to avoid this in the future.

### Sat, 4 Jun 2016 11:56:00 -05:00 to Mon, 6 Jun 2016 10:00:00 -05:00

CapMetro's GTFS-RT vehicle position service was responding with 404s.