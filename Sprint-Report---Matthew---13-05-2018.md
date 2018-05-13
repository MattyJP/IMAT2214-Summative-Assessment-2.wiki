# Sprint Report: Matthew Perry - P12213188
### Date: 13/05/2018

## Reflection:

In order to facilitate the creation of the dashboard (and its population with suitable displays), I created the functions to add the time, product and customer dimensions to the database, and to populate the fact table with relevant entries.
The structure of the code used for these methods will allow new columns or dimensions to be added in future if necessary.
In populating the data layer, I decided to retrieve teach entry from Data Set 1 as a single string, punctuated with a pound(#) symbol to denote each section. This allowed it to be split at these points, and each section to be allocated to a string or array in order to allow the variables to be inserted into the fact table.

I am satisfied with the functionality in populating the fact table, although I am aware of potential changes to be made (such as functions made from repeated code) further down the line in order to make it more efficient.
I intend to join my team members in developing the dashboard, alongside improving the fact table population code over time.

## Self/Peer Assessment

### My own self-evaluation:
5/5
### Evaluation of team members:
As the team members had stated they had not begun the labs, I am unable to provide marks this week as I am the sole contributor.