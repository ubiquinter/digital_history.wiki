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


 



