Welcome to the warlordscodechallenge wiki!

GOT — Westeros at war!
[Problem Statement]
Develop a pseudo Mobile application(Android/iOS) which would calculate the rating
and list kings based on their rankings.
Di􀃗erent houses of Westeros are  ghting for the crown. Database contains details of
all the battles which were fought between them. These details can be fetched making
an api call. Calculate the King’s rating using 'Elo rating system'(Explained below) based
on win or loss and list all the attacker-defender kings and allies based on their rating.
When clicked on the king’s name, show info about all the battles won by him in a
di􀃗erent page.
[Minimum Requirement]
— Use of Web API to fetch battle details.
● API Parameters:

Sample data from API(JSON) -

[{
"name":"Battle of the Golden Tooth",
"year":298,
"battle_number":1,
"attacker_king":"Joffrey/Tommen Baratheon",
"defender_king":"Robb Stark",
"attacker_1":"Lannister",
"attacker_2":"",
"attacker_3":"",
"attacker_4":"",
"defender_1":"Tully",
"defender_2":"",
"defender_3":"",
"defender_4":"",
"attacker_outcome":"win",
"battle_type":"pitched battle",
"major_death":1,
"major_capture":0,
"attacker_size":"15000",
"defender_size":"4000",
"attacker_commander":"Jaime Lannister",
"defender_commander":"Clement Piper, Vance",
"summer":"1",
"location":"Golden Tooth",
"region":"The Westerlands",
"note":""
}]

