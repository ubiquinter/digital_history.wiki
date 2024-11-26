# Classes

## Person
A member of class person is a human being either alive or dead.

Properties
* name: First name, middle name, last name; exp: "Pier Luigi Luisi"
* gender: man (m), woman (w), non-binary (nb): exp: "m"
* birth date: year of birth; exp: "1938"
* death_date: year of death, NULL when still alive; exp: NULL

## Workhop
A member of class workshop is a temporally bounded conveyance of knowledge/practices that takes place at a certain event.

Properties
* name: Name or title of the workshop as given in the event information; eg: "Making Cortona"
* description: Is a classification of the type of workshop. The classification is taken as given in the event information. For example Cortona 2002 destinguihes between morning activities, lectures, theoretical workhops, ateliers, creativity workshops.; eg: "Creative workshop"
* classification: Is a classification as given by me. Choice of classifiers will only be fixed after more thorough reading of sources.
* abstract: Copy of abstract as given by the event description. Can be long
* date: Day.Month when workhop was held. Different days are separate by semi-colon; e.g. "20.9; 24.9"

## Presentation
A temporal class that describes the connection between class workshop and classs Person. Each instance stores the information of 1 Person giving 1 workshop. Needed because multiple people can give the same workshop and 1 Person can give multiple workshops.

Properties
* notes: A space for notes that describe the interaction between Person and Workshop for easier understanding; e.g. "Luisi gives "Making Cortona""

## Event
Class of events is a set of all premediated get-togethers of multiple people for a specific purpose (in our case mostly the disemination of knowledge). 

Properties
* description: Is a classification given by me. Main classes: Cortona and non-Cortona. Non-Cortona even will be classified from how they are treated in literatur (e.g. scientific conference, New Age); e.g. "Cortona"
* title: Official title as given in the sources; e.g. "Cortona 1"
* date: Year the conference was held; e.g. "1985"

## Participation
A temporal class that describes the connection between class Event and class Person. Each instance stores the information of 1 Person attending 1 event. Needed because multiple people can attend the same event and 1 Person can attend multiple event.

Properties
* description: A classifier describing in which function the person attended the event. So far: "Organiation", "Workshop-Leiter", "Teilnehmer", "Vortrag"

## Publication
A set of all published pieces of media. Most often books or scientific papers.

Properties
* name: Title of the publication; e.g. "The System View of Life: A Unifying Vision"
* date: Year of the first edition of the publication; e.g. "2014"
* publishing_house: Publishing house that edited and distributed the first edition of the publication; e.g. "Cambridge University Press"

##  Publishing
A temporal class that describes the connection between class Publication and class Person. Each instance stores the information of 1 Person being involved in the production of 1 publication. Needed because multiple people can be involved for the same publication and 1 person can be involved with multiple publications.

Properties
* description: Classification of the type of involvement of the person. So far: "author", "co-author", "first-author", "last-author", "nth-author"

## Connection
A temporal class that describes the connection between two instances of class person. The interaction is directed with one person designated "Source" and one person designated "Target". This allows for bi-directional relationships such as "friendship", as well as uni-directional such as "was student of".

Properties
* description: Free form description of the type of interaction. 
* source: As these connections are sometimes of a more ephemeral sort e.g. "friendship" and thus constitute historic knowledge (and not information), the source should be given in these cases.



 



