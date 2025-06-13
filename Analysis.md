## Statistical analysis


## Network analysis
Network analysis is done using the software Gephi. 

Three networks can be generated from the database: 
* a multimode network in which nodes are either persons, events, organizations, or publications. Each person is then connected to either other persons (taken from class Connection which represents direct interactions e.g. friendship or mentorships), events (whenever a person attended a specific event as taken from Class Participation), organizations (whenever a person either worked or studied or was a member of a particular organization. Taken from class Pursuit and Study), or publications (whenever a person was involved in the publication process as designated in class Publishing). This network will be called the social-network.
* a multimode network in which nodes are either instances of class Workshop or class Categories. Each workshop is connected to at least one category based on the information in class Topics. This network will be called the workshop-network.
* combination of the two that contains both the social as well as the workshop-network and in which nodes of class Person are additionally connected to nodes of class Workshop if the person in question has given the workshop at a Cortona-Week event as designated by Class Presentation.


# Prepare social-network for import into Gephi
For import into Gephi a .csv file for all the nodes of the networks and a second .csv file for the edges between those nodes have to be created.
[Python file containing code for social-network](https://github.com/ubiquinter/digital_history/blob/main/notebooks/create_node_and_edge_files.ipynb)

[Python file with code concerning workshop-network](https://github.com/ubiquinter/digital_history/blob/main/notebooks/network_categories_talks.ipynb)

# Analysis in Gephi

## Multiple Correspondence Analysis
