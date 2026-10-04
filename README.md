# Streaming License Database

A database designed for streaming companies in order to keep track of which streaming licenses they have. 

Every time a streaming service has a TV show or movie on its platform it is required to own its Content Distribution Agreements. If a service fails to renew a contract that could mean catastrophic losses, making it vital to keep these system organized, user-friendly, and scalable. 

## How it Works 

The user has the ability to upload a preexisting .csv file or by creating a list from scratch within the program which is then converted into an ArrayList in order to account for dynamic ranges. They are then able to access the ArrayList in its entirety if desired. A LinkedList was created in order to manage licenses and licenses IDs were put into a hash system in order to secure them, which could then be searched in a different option. Licenses could be renewed by taking the top 10 licenses with due dates approaching and beginning with the one closest to expiring. Afterwards, the user can alter the data entry to include the new expiration date and the license will be removed from the Queue. Movies can be searched for using a Binary Search Tree (BST) based on three separate BSTs accounting for Title, Views, and Cost. This allows a user to search for a movie based on three different ways of analysis. Additionally, the user can search through the whole database based on Title, Views, and Cost as well if they did not have a specific search in mind. Lastly, all the history from that current session can be viewed using a Stack, the Stack is called after a function is used and the specifics of what happened and who used it is labeled. 

## Plans for the Future 

For the future, we would like to create GUI to make the product more user-friendly, likely using the tool JavaFX. Additionally, we would like to make BSTs based on all different variable types in order to have a more concise experience. Lastly, we would like to be able to be able to overwrite .csv files and export them. 

(Worked on by Sophia LaSala & Loic Robert) 
