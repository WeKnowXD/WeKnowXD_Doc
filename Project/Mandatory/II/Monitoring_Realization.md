# Monitoring realization

## Setting up the monitoring

We started by setting up a public monitor on http://20.0.27.53:8080/
As our core business is displaying search results to users, we started by tracking if we are even returning results to customers. 
For a start we defined 4 results we would like to keep track off.

* 0 results shown
* 1-5 results shown 
* 6-10 results shown 
* 10+ results shown  

0 results are worst case scenario, we want our users to have a good experience, and if they don't find anything at all when they are using our search engine, they won't have a good experience.

Anything 1-10 is acceptable, it can be what the user is looking for is more specific and we might lack data about the topic.

One could be fooled and therefore based on the previous cases think that 10+ results are good, but now we are entering a place where the user may be seeing too much information, and it may not even be relevant to them in the first place.

## Analysis based on the monitor

<img width="1023" height="366" alt="image" src="https://github.com/user-attachments/assets/0e87deca-aa4c-4665-b9f9-504565b7e898" />


We then track this over a 1 hour period where we serve about 65-80% 0 results, and a 24 hour period with about 74-76% 0 search results.

So to figure out the problem, we most investigate our app.log file we keep on our server.

## Investigating logs

On our server we have a /logs/app.log where we log search results.
inspecting it we see users are searching for things like

* What is the best programming language for cloud computing
* Career opportunities with SAS


And more surprisingly, we see searches for:
* margrethe 2
* brøndby kamp

Most of the issues at the time was that we simply didn't have any relevant data, so nothing would be returned to the user.
Even as most of it being programming related questions/searches, we simply don't cover enough.

Therefore we used a web crawler, to search for a few things, one being general data such as programming languages, and then more specific data depending on 
trending topics our users are searching for, to find more data for our users are interested in.


## Results

The immediate impact of the change after were clear

<img width="1147" height="393" alt="image" src="https://github.com/user-attachments/assets/79227242-48d1-4708-9469-cf57bf9bfaa6" />
The 24 hour section hasn't dropped a lot yet, but that's to be expected as this has only been a few hours after the solution was implemented.
But even then we sometimes see spikes to 40% results per search being 0 sometimes. Even if we have data regarding the topic!
This has to do with how the current FTS5 system is implemented, it is a lot stricter causing cases where even if we have data that might be relevant, it doesn't get displayed.

Tho as mentioned earlier, we are now suddenly seeing more cases with 10+ results, this may be due to keywords that a lot of pages share in common, so it is worth to further investigate that too later.

### Example with Nim

<img width="489" height="16" alt="image" src="https://github.com/user-attachments/assets/5e682d9b-8340-477e-8fb3-6b770a6169c1" />

we actually have data about nim, but because of how the query is structured, although it isn't very accurate, we don't give any results to the user!

We would fix this, but as we are shortly migrating the database to postgresql, we don't consider it a worthy battle to tackle before we can see the new monitor statistic for postgresql.

