```
/api/people/
creation needs user, karma, skills, phone, organization
/api/organizations/
creations needs name, karma, email, phone, address, home_page
/api/organizations/pk/get_people/
/api/organizations/pk/get_events/
/api/events/
creation needs organization, oganizer_volunteers, tags, skills, address, minimum_karma, name, date, duration (in minutes)
/api/events/advanced_search/
parameters = tags (returns if the event has any of the tags), after, before
after and before are posix timestamps
/api/events/pk/get_organizers/
/api/events/pk/get_volunteers/
/api/skills/
creation needs short_name, long_name, description
/api/tags/
creation needs name
/api/users/
creations needs parameters for username, password, first_name, last_name, email

```