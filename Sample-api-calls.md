# Sample api calls

### Get current user profile info
* GET /api/profile
* returns 204NoContent if the authenticated user has not filled in his profile information

### Get list of people in authenticated user's care
* GET /api/profile/family

### Get profile info of specific person in care
* GET /api/user/{id}
* `{id}` can be omitted and then you'll get the authenticated user profile
* if `{id}` is provided, then it's an id you get from a previous call to `GET /api/user/dependent`

### Add or update authenticated user info

* POST /api/user
* request payload:
```
{
  "fullName": "John Doe",
  "phoneNumber": "0722345678",
  "age": 30,
  "gender": 1,
  "preexistingMedicalCondition": "N/A",
  "quarantineStatus": 0,
  "address": "str. Test 123",
  "county": "B",
  "city": "Bucuresti",
  "country": "Romania"
}
```

### Add family member / person in care
* POST /api/family
* request payload:
```
{
  "fullName": "Bunica Ana",
  "age": 80,
  "gender": 0,
  "preexistingMedicalCondition": "high blood pressure",
  "quarantineStatus": 1,
  "disability": "wheelchair"
}
```

### Update profile info for specific family member/ person in care
* PUT /api/family/{id}
* request payload:
```
{
  "fullName": "Bunica Ana",
  "age": 80,
  "gender": 0,
  "preexistingMedicalCondition": "high blood pressure",
  "quarantineStatus": 1,
  "disability": "wheelchair"
}
```

### Save filled-in form for authenticated user
* POST /api/form
* POST body is a `json` object (any format)
### Save filled-in form for person in care
* POST /api/Form?id={`id`}
* `id` is the if you get from a previous call to `GET /api/user/dependent`
* POST body is a `json` object (any format)


