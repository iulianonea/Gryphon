# Client Meeting Notes - Week 5

| Key          | Value                                                                                                           |
| ------------ |-----------------------------------------------------------------------------------------------------------------|
| Date         | 19.05.2025                                                                                                      |
| Time         | 14:15                                                                                                           |
| Location     | Meeting Room In Building 28                                                                                     |
| Chair        | Alessandro Neri                                                                                                 |
| Minute Taker | Mihai Frânculescu                                                                                               |
| Attendees    | Alessandro Neri, Alexandru Lolea, Iulian Onea, Matei Pânzariu, Mihai Frânculescu, Dr. Zeki Erkin, Roland Kromes |

## Notes about the Indy Teams' Presentation

- They chose semi-decentralised DID issuing
    - Pros: logging is easier
    - Cons: data breaches => linkage, which can be bad for the individual
- They will be using the VON Network for testing + demos
    - Will be replaced in prod
- Trust chain:
    - Any enterprise can create a schema which it uploads to the ledger
    - You can verify the trust chain is valid and that the schema is valid
- User story for DIDs:
    - Person goes to townhall, gives their id card and enters their identity number in the system
    - Individual generates a public-private key pair, the individual scans the QR code provided by the employee
    - Finally, the system has created a new DID and sends it to the client
- Demo
    - Server:
        - Server boots up, joins the Indy network using the genesis file
        - Next, agent (holds the wallet) boots up
        - The employee has a page where you can provide details and receive a DID
        - The municipality provides you a qr code
        - You scan it and on the wallet app you receive a DID
    - Mobile app:
        - Open the app
        - Scan codes to get DIDs
        - Have a page for VCs (mock ones for now)
        - Be able to scan a qr code to provide your DID

- Zeki feedback:
    - No dark colors or bad contrast
    - TU Delft logo needed
    - Page numbers
    - Date, course coordinators, etc.
    - Inconsistent terminology
    - Have user stories be personal and simple
    - Careful abt mock network
    - Group dynamics
        - Had their first fight
            - Mostly about organization and being late
            - Split the app into enterprise and user apps
            - Meet up to discuss use cases
        - No one won
    - Take the project seriously, it's 15 ECTS
    - Any risks for the project?
        - Technologies lack docs
        - Blockchain is complicated
        - Backup plan?
    - If we put effort and communicate, it's doable
    - Do our best, not easy

## Notes about our meeting

### Intro

- We are ...
- Context presented by Alessandro
- Table of contents
    - Milestones
    - User stories
    - Demo CLI
    - Admin qs

### Milestones

- Don't show internal gantt charts per week
- Provide deadlines for when the client will see different parts of the app

### User stories

- Sequence diagram was appreciated
- First story - Issuing DIDs:
    - [![](https://img.plantuml.biz/plantuml/svg/RLFBRjmm3BphAmZqsg3t8WZos3Oea5uQ13cqFT0IrojOAxaK5NV_lhGiR-CWFaape-68bA-p84iv1fC77qTaF09J7bFCz9ronfvkAQJfXZbD85p8s1G2MV4gWMVKjK3zCCCKnA2Ln0i2JvdMvKmNtHgj8Txw4QF0LqvHABh6xsd3tg8T6Zcp7Pa_XGerltiKcl2qilrakbIYGwxGtG5zjCdHmbfh70fscEln1tBzcapPGCxCsU3YIZF0P_X1MYaBxBxjZ08hV4-HMClEE61ql-B8_aM1JsFfWhSmqAdfkpSsi4ks72cAwVxp6xytWdvwPI09V7n90q4-QeF0QjjO6srKfLfhjzgi4rXCKmGvq7n1lQzHdQfre_Ax0za1_BxAwA_FaW434xhJhBly-O79_RvewZfulTaPhYM_wAFWZxL2xSXolBarbvw9ujbdZo7J9iTZpNgsq75lcl6UIIxMwjDiULQk9bgfEirNP9kg58vrgFfGuRB1Iu8soJh2Qtrr-aly0m00)](https://editor.plantuml.com/uml/RLFBRjmm3BphAmZqsg3t8WZos3Oea5uQ13cqFT0IrojOAxaK5NV_lhGiR-CWFaape-68bA-p84iv1fC77qTaF09J7bFCz9ronfvkAQJfXZbD85p8s1G2MV4gWMVKjK3zCCCKnA2Ln0i2JvdMvKmNtHgj8Txw4QF0LqvHABh6xsd3tg8T6Zcp7Pa_XGerltiKcl2qilrakbIYGwxGtG5zjCdHmbfh70fscEln1tBzcapPGCxCsU3YIZF0P_X1MYaBxBxjZ08hV4-HMClEE61ql-B8_aM1JsFfWhSmqAdfkpSsi4ks72cAwVxp6xytWdvwPI09V7n90q4-QeF0QjjO6srKfLfhjzgi4rXCKmGvq7n1lQzHdQfre_Ax0za1_BxAwA_FaW434xhJhBly-O79_RvewZfulTaPhYM_wAFWZxL2xSXolBarbvw9ujbdZo7J9iTZpNgsq75lcl6UIIxMwjDiULQk9bgfEirNP9kg58vrgFfGuRB1Iu8soJh2Qtrr-aly0m00)

    - Alessandro presents the sequence diagram
    - Frontend generates pub - priv key pair
    - Priv key does not leave the machine and will be stored in the wallet
    - Pub key sent to backend which generates DID document
    - Same user
    - Slide is beautiful and professional
    - Make a scenario about this
    - Explain who has what:
        - Frontend = web app
- Second story - Resolving DIDs:
    - [![](https://img.plantuml.biz/plantuml/svg/RPB1JiCm38RlUGfBdFS224rZcq18um02SK0StDHhgsRnI1mARu-JjjCchQSq_-VVlzskec2GT70czfq_Oi0318f7zf6UAKPiQ4sEX_iGU009YOnbvyXAfmXye9u5oeCH1YS6hN0OR-0zqdpCSj9NepsaizqHlS13O2_awqdVquMwHjjFObOhCj-94ar-ZoWquD-iDeEfEFaQGxdQjDXvopMDghMcHi4AOodVKTtCoLHrL9kS3HPBpG2ty4hQAGe8vsMm-o50s3vjZQhALETC0L9UXwcAsWnNrMmcBO4d6JZqHh75vmq7z0rzJLMRbcmF5crBOw2x4x4O2Gq1MxRfG5wAnL9dkvuuvrLD2PrFaPT4kfjp0-1zYJIHsgnoARSQ2p9QCqNmB42_NPHJg8ahhT_QBbvZiwDEs0GYV-5voZ-xpKYnko1M-ltrv_m7)](https://editor.plantuml.com/uml/RPB1JiCm38RlUGfBdFS224rZcq18um02SK0StDHhgsRnI1mARu-JjjCchQSq_-VVlzskec2GT70czfq_Oi0318f7zf6UAKPiQ4sEX_iGU009YOnbvyXAfmXye9u5oeCH1YS6hN0OR-0zqdpCSj9NepsaizqHlS13O2_awqdVquMwHjjFObOhCj-94ar-ZoWquD-iDeEfEFaQGxdQjDXvopMDghMcHi4AOodVKTtCoLHrL9kS3HPBpG2ty4hQAGe8vsMm-o50s3vjZQhALETC0L9UXwcAsWnNrMmcBO4d6JZqHh75vmq7z0rzJLMRbcmF5crBOw2x4x4O2Gq1MxRfG5wAnL9dkvuuvrLD2PrFaPT4kfjp0-1zYJIHsgnoARSQ2p9QCqNmB42_NPHJg8ahhT_QBbvZiwDEs0GYV-5voZ-xpKYnko1M-ltrv_m7)
    - Alessandro presents
    - DONE!! Zeki sees it
    - Having a cache could introduce attacks

### Demo CLI

- Iulian presents the demo
- Start the magic
- User provides a password
- User gets DID
- DID document structure might be changed
- Milestones should fit in here:
    - Took us 5 weeks to make what we have?:
        - Actual coding was a week and a half
        - who worked on what
        - Zeki said output does not fit for 5 weeks

### Administration
- Should we have a meeting next Monday? - yes
- Availability week 10 for final?

### Our Zeki feedback
- Both groups have strong and weak points
    - We have good story telling and bad software
    - Indy have the opposite
- Zeki worried about the future of the project
- We need to convince him that we are working, he has trust issues