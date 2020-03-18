- [research] identity server - default store implementation 
    - user model
        - full name
        - email*
        - password*
        - age
        - gender (did you just assume?)
        - preexisting health conditions (freetext?)
        - current state (autoizolare/carantina la domiciliu/carantina specializata/none)
        - country (default Romania for `stai acasa`)
        - city 

    - family member - user; with email & password optional

- forms to be filled
    - standard json locations
        - Form
            - Type (channel) [ToProcess | Communicate]
            - Version
            - Question[]
                - type? (multiple answer? / free text?)
                - options
                    - flag?
                    - selected (false by default - will be collected with truw for the marked answers)

        - Recomendations(attached to form?)