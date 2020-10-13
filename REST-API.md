1. RESOURCES = [ quests, artifacts, classrooms, users]

2. SCHEMAS

> QUEST

Id
* Name
* Description
* Image
* Reward
* Type [Basic/Extra]









BASIC API

api/{resource}

GET req{ } => res{  [] resources }

POST req{ resource - id } => res{ resource }

PUT req{ resource } => res{ resource }

api/{resource}/{id}

GET req{ } => res{ resource }

DELETE req{ } => res{ }
