# Objects 

## person
* person_id
* Name
* date of birth
* attends_id

## attends
* attends_id
* person_id
* main_event_id
* sec_event_id
* university_id

## University
* university_id
* attends_id
* name
* university_subject_connection_id

## university_subject_connection
* university_subject_connection_id
* university_id
* name
* start_date
* end_date

## university_subject
* university_subject_id
* university_subjection_connection_id

## main_event
* main_event_id
* name 
* date
* place
* talk_id
* workshop_id
* artist_id

## talk
* talk_id
* main_event_id
* title

## workshop
* workshop_id
* main_event_id
* title

## artist
* artist_id
* main_event_id
* 

## sec_event
* sec_event_id