# TEAM Meeting Agenda - Week 2

| Key          | Value                                                                            |
| ------------ |----------------------------------------------------------------------------------|
| Date:        | 02.05.2025                                                                       |
| Time:        | 10:30                                                                            |
| Location:    | Somewhere around Echo (even outside)                                             |
| Chair        | Alessandro Neri                                                                  |
| Minute Taker | Alexandru Lolea                                                          |
| Attendees:   | Alessandro Neri, Alexandru Lolea, Iulian Onea, Matei Pânzariu, Mihai Frânculescu |

## Opening (_5 min_)

- Opening by chair (_1 min_)
- Check-in: How is everyone doing? (_2 min_)
- Approval of the agenda - Does anyone have any additions? (_2 min_)

## Points of action (_45 min_)

- Does anyone have any announcement? (_2 min_)
- Administrative tasks: (who does what?) (_5 min_)
    - **a** - Email Coach about midterm ASAP - Matei
    - **b** - Email course admin about midterm? (Or ask TA if he's already handling that) - we'll talk to the TA on Tuesday
    - **c** - Prepare Agenda for meeting with Client (Tuesday at 14:00) - !ask about midterm - chair: Alexandru, notetaker: Alessandro
    - **d** - Prepare Agenda for meeting with TA (Tuesday at 15:30) - !ask about midterm - chair: Matei, notetaker: Mihai

- Coach meeting: 9th May, online - no chair/notetaker

- Talking Points: (Inform/ brainstorm/ decision making/ discuss)
    - **Alexandru** - Inform team of Docker research (_5 min_) 
        - What is Dockerization? 
            - Standardize the environment the code runs in
            - Virtualize only the os
            - Implement microservices probably
        - Components we need to include/implement
    - **Alessandro** - Inform team of Fabric research (_5 min_)
        - What distinguishes Fabric from other Blockchains?
            - channels --> you can have private conversations with different organizations
            - Execute-Order-Commit model --> much faster than the standard model
        - BFT orderer in version 3.0 --> not stable yet, but we could try to incorporate it
        - OpsSC (Operational Smart Contracts)
    - **Matei** - Inform team of DID research (_5 min_)
        - DID components 
        - Implementation examples
        - VDR --> resolve DID and returns if the DID is valid
        - DID methods --> specify how the DID must be stored
        - WaltDID --> does everything mentioned above --> should use it since it makes our work easier
    - **Iulian** - Inform team of Framework research (_5 min_)
        - Why Not Spring Boot? --> good for everything, but we don't use it cause wow factor
        - Why Quarkus? --> second best, made specifically for containerization
    - **Mihai** - Shut up (_1 min_)

    - Make informed design choices (_5 min_)
    - Discuss what needs to be done today and next week (_10 min_)
        - Gitlab repository initialization (_5 min_) --> frontend, backend, blockchain and chaincode
        - First lines of code (_5 min_)

- Summarize action points: Who, what, when? (_5 min_)

## Closure (_5 min_)

- Feedback round: How is the process going? What would you change? (_2 min_)
- Question round: Does anyone have anything to add before the meeting closes? (_2 min_)
- Closure (_1 min_)