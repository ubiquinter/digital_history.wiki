# Classes

## Person
A member of class person is a human being either alive or dead.

Properties
* name: First name, middle name, last name; exp: "Pier Luigi Luisi"
* gender: man (m), woman (w): exp: "m"
* birth date: year of birth; exp: "1938"
* death_date: year of death, NULL when still alive; exp: NULL
* nationality: country that constitutes the nationality of the person: e.g. "Italien"
* note: Space for additional free from notes and description

## Workhop
A member of class workshop is a temporally bounded conveyance of knowledge/practices that takes place at a certain event.

Properties
* name: Name or title of the workshop as given in the event information; eg: "Making Cortona"
* description: Is a classification of the type of workshop. The classification is taken as given in the event information. For example Cortona 2002 destinguihes between morning activities, lectures, theoretical workhops, ateliers, creativity workshops.; eg: "Creative workshop"
* notes: Space for additional freeform notes.

## Categories
Class Categories contains categories that I have bestowed on an instance of class Workshop. These categories are derived from the description of the workshop as it is given in the corresponding Cortona-pamphlet. They are chosen to be as close to the text as possible. Additionally each instance of Categories has been associated with an instance of class Meta_category that contains one of 7 meta-categories that group the categories based on their thematic similarity. 

Properties
* categories: Name of a category e.g. "Bewusstseinserweiterung", "Kybernetik"


## Meta_category
Class contains the 7 meta-categories that group the categories used to classify the workshop contents.

Properties
* meta_category: One of 7 meta-categories that group categories: 1: Gesellschaft, 2: Wissenschaft, 3: Theorie und Philosophie, 4: Kunst und Kultur, 5: Spiritualität, 6: Alternative Praxis, 7: Praxis des Workshops

## Topics
Class that associates instances of class Workshop with instances of class Categories thereby providing a qualitative description of the content of a workshop. 

*notes: Provides the sentence or part of a sentence from the source (Cortona-pamphlet) upon which the decision to use a certain category was based.

## Presentation
A temporal class that describes the connection between class workshop and classs Person. Each instance stores the information of 1 Person giving 1 workshop. Needed because multiple people can give the same workshop and 1 Person can give multiple workshops.

Properties
* notes: A space for notes that describe at which Cortona event that workshop took place. Solely for ease of understanding.

## Event
Class of events is a set of all premediated get-togethers of multiple people for a specific purpose (in our case mostly the disemination of knowledge). An event can either be a single get together at a specific location and time in which case it is connected to class Place and has a property date. An event can also encompass a series of such events that have been organized by the same organization (e.g. "Mind and Life" a yearly event held at various locations but always organized by the organization "Mind and Life Institute". In this case the instance of Event is connection to an instance of class Organization.

Properties
* description: Is a classification given by me. Main classes: Cortona and non-Cortona. Non-Cortona events will be classified from how they are treated in literatur (e.g. scientific conference, New Age); e.g. "Cortona"
* title: Official title as given in the sources; e.g. "Cortona 1"
* date: Year the conference was held; e.g. "1985"

## Participation
A temporal class that describes the connection between class Event and class Person. Each instance stores the information of 1 Person attending 1 event. Needed because multiple people can attend the same event and 1 Person can attend multiple event.

Properties
* description: A classifier describing in which function the person attended the event. e.g. "Organiation", "Workshop-Leiter", "Teilnehmer", "Vortrag"
* note: Space for free form notes and additional description.

## Publication
A set of all published pieces of media. Most often books or scientific papers.

Properties
* name: Title of the publication; e.g. "The System View of Life: A Unifying Vision"
* date: Year of the first edition of the publication; e.g. "2014"
* publishing_house: Publishing house that edited and distributed the first edition of the publication; e.g. "Cambridge University Press"
* note: Place for freeform notes and further description.

##  Publishing
A temporal class that describes the connection between class Publication and class Person. Each instance stores the information of 1 Person being involved in the production of 1 publication. Needed because multiple people can be involved for the same publication and 1 person can be involved with multiple publications.

Properties
* description: Classification of the type of involvement of the person. e.g. "author", "Editor"
* notes: Space for freeform notes and description

## Connection
A temporal class that describes the connection between two instances of class person. The interaction is directed with one person designated "Source" and one person designated "Target". This allows for bi-directional relationships such as "friendship", as well as uni-directional such as "was student of".

Properties
* description: Free form description of the type of interaction. 
* source: As these connections are sometimes of a more ephemeral sort e.g. "friendship" and thus constitute historic knowledge (and not information), the source should be given in these cases.

## Pursuit
A temporal class that describes how a person is either pursuing an occupation for a certain amount of time or is a member of an organization for a certain amount of time. 1 person can have pursuit multiple occupations and 1 occupation can be pursuied by multiple persons. The same holds for the interaction between persons an organizations. Each instance necessarily connects a person with an instance of class Occupation. Often also with Organization or Place.  

Properties
* start_date: Year the pursuit of an occupation or organization by a specific person started: e.g. "1984"
* end_date: Year a person stopped pursuing a certain occupation of organization. NULL when the person never stopped and is still alive OR if no end date is known: e.g. "2003"
* details: Further details about the pursuit that have been taken from the source
* source: Link or citation from where the information is taken. If no source is listed the information was taken from a cortona pamphlet.
* notes: Space for freeform notes or description.

## Occupation
A set of different occupations that are pursued by persons. Each instance of occupation is associated to a meta-category that combines multiple occupations based on similarity. This association is given within the class as a property.

Properties
* description: Description or name of the occupation that is pursued. Is a slightly abstracted concept taken from the sources. e.g. "Professor:in" for the source description of "Professor für makromolekulare Chemie". 
* meta_category: Higher meta-category that is associated with various occupations based on their similarity. e.g. the instances "Privatdozent:in", "Professor:in", "Forscher:in", "Associate Professor", "Dekan", "Lecturer", "Lehrbeauftragte:r", "Wissenschaftliche:r Mitarbeiter:in" are all given the meta_category "Universitätposten"

## Organization
An organization is a group of people and their institutions that pursue a common goal. Could be a University, a think tank, a non-profit foundation etc. An Organization can be situated at a certain geographical location and can thus connected to class Place. e.g. "ETH Zürich" is location in "Zürich". Within the class each instance has a property meta_category in which organizations are classified on a higher level.

Properties
* name: The official name that the organization has given itself. e.g. "ETH Zürich"
* meta_category: A higher classifier given by me that groups organizations of similar characteristics: 
* description: A freefrom description of additional details if necessary. 

 ## Study
A temporal class that describes the interaction between a person and a particular field of knowledge (class Subject). The interaction is the uptake of knowledge/practices for a certain amount of time. 1 person can have studied multiple subjects and 1 subject can be studied by multiple persons. Additionally often a connection between instance of Person and Instance of Organization, Place or Connection is given indicating where and through what means the person received knowledge.

Properties
* start_date: Year in which the person started studying the subject. Often the start date is not known and NULL
* end_date: Year in which the person stopped studying the subject. e.g. "1963"
* description: Decsription of the type of study activity the person has been undergoing. e.g. "Promotion" or "Diplom"
* details: Further details taken from the source. 

## Subject
Set of differnet fields of knowledge/practice that can be learned. The property meta_category groups thematically similar fields.

Properties
* name: Name of the subject as taken from the sources. e.g. "Biochemistry"
* meta_category: Description of higher level meta-categories given by me: e.g. "Geisteswissenschaften", "Naturwissenschaften", "Spiritualität", "Kunst", "Medizin", "Psychotherapie", "Wirtschaft" 
 
## Place
Set of geographical locations. 

Properties
* name: Name of the geographical location.  e.g. "Zürich, Schweiz"
* country: Country in which the geographical location is located. 
* metacategoryCountry: A metacategory, continent in which each country is located:"Europa", "Asien", "Afrika", "Amerika"

## Information
In class Information each instance corresponds to some information that has been gleaned from a Cortona-Pamphlet about a certain person. As such each instance is necessarily connected to an instance of Event and an instance of Person. Additionally it is connected to either an instance of classe Pursuit, Study, Publication, Connection or Participation

Properties
* note: Space for free form notes 


# Conceptual model
![cortona_week_database_conceptual_map](https://github.com/user-attachments/assets/a41bc0ba-3828-4e17-af5e-62ef3cdaf521)
