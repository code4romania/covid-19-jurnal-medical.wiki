# infrastructure questions

- VM - separate for postgres
- sendgrid available?
    - if not, make smtp server available - create credentials and ensure capacity (volume of emails sent)
- backup scenarios - vm + storage 

# questions
- excel will contain just the last 24h of data? or cumullative data including 24h?
- excel format (excel version or csv)
- should profiles without assesments be included? _(as a user I fill in my profile but I do not fill in my assesment)_

# new features:
- add pagination for form history
- enhance json with user details before file storage
- `[CountyEmailDistribution]` datastructure for mailing list per county
```json
{        
    "sender": "senderEmailAddress",
    "templateFile": "whatever.html",
    "countyDistributions" : [
        { 
            "county": "{{countycode}}",
            "emailList": [
                    "email 1",
                    "email 2"
                ]
        }]
}
```

- `[CountyEmailDistribution]` naming convention for storing excel file
    - used by the email service to get attachments properly
        - `{countyCode}` \ {index}-{timestamp}.xlsx
            - ex: `TM\0034-20200615.xlsx`
        - 

volume de useri - stirioficiale.ro