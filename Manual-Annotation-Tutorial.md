We are manually checking which concepts are already annotated at Europe PMC, and which concepts have Wikidata IDs that can be associated to them. 

The workflow currently is: 
- Go to [Europe PMC][2] and select an article
- Create a new tab for you (if needed) in [this spreadsheet][1]
- Add the Europe PMC link to the column named "Article"  
- Manually list all the concepts that we find interesting in [this spreadsheet][1] 
  - To do this, add a new row for each concept, and copy the article URL. 
  - Under the column "Concept (in Abstract)" add the concept of interest*
- Go to [Europe PMC][2] and click on the top right corner in "View key terms" 
- Note which terms have matches on the Europe PMC API
- Note which terms you can find on Wikidata 
- Copy the abstract to [scispacy's demo][3] and see if it highlights any terms that you have missed. If so, add to the spreadsheet and check on Wikidata. 
- Add any notes you have

Have fun! 



 [1]: https://docs.google.com/spreadsheets/d/1jmqW9GV04rxFwPiyidGOLN0NUzN-OWfzCkqB7RdwJbY/edit#gid=613318144
 [2]: https://europepmc.org/
 [3]: https://scispacy.apps.allenai.org/