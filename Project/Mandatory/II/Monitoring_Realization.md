# Monitoring realization

## Setting up the monitoring

We started by setting up a public monitor on http://20.0.27.53:8080/
As our core business is displaying search results to users, we started by tracking if we are even returning results to them. We monitor 4 cases for our search results.

0 results shown
1-5 results shown
6-10 results shown
10 + results shown

## Analysis based on the monitor

We then track this over a 1 hour period, and a 24 hour period.
About 74-76% of the time over a 24hour gap, we serve 0 results.
on our server we have a /logs/app.log where we log search results.
inspecting it we see users are searching for things like

example 1
example 2
example 3

Which are not present in our db, causing the large % of results not returning anything.

(consider finding out what our users are searching for the most)

Therefore we are applying a web crawler, so find more data for our users.
