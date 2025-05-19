# Client Meeting Notes - Week 4

| Key          | Value                                                                            |
| ------------ |----------------------------------------------------------------------------------|
| Date         | 12.05.2025                                                                       |
| Time         | 14:00                                                                            |
| Location     | Meeting Room In CS Offices                                                       |
| Chair        | Matei Pânzariu                                                                   |
| Minute Taker | Mihai Frânculescu                                                                |
| Attendees    | Alessandro Neri, Alexandru Lolea, Iulian Onea, Matei Pânzariu, Mihai Frânculescu, Dr. Zeki Erkin, Roland Kromes|


## Notes about the Indy Teams' Presentation

- They had issues with their dependencies
- They should contribute to the open source project they are using if they found a fix (We should also do that if applicable)
- They have a UI demo and some backend and blockchain as well
- Make sure not to reveal the identity of the user
- Logging/Tracking is difficult when not using a unique did
- They chose to have a different DID per communication (Roland asked questions abt it)
- Roland recommended having a gov issued DID and maybe having DIDs inside the organizations that are based on it (making it semi-decentralized)
- Only the gov can associate a person with their DID
- We don't have to account for people associating data they have about you to your did

## Notes about our meeting
### Demo
- Alessandro presents user story about did issuing
- Lixandru presents DEMOn
    - Named DIDs
    - Make our own method (Roland agrees)
    - did text has organization name + uuid
    - Share did to be issued a VC
    - We generate a uuid and check it's not already on the ledger

### Architecture
- We brainstormed fabric on Friday
    - First idea, have one big channel with all the organizations and all the individuals
    - Try to make it better