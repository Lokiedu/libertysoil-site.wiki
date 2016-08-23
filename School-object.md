```
School = {
  address1: String,
  address2: String,
  city: String,
  country_id: String (uuid4),
  created_at: String (date representation; required),
  description: String,
  facebook: String,
  foundation_day: Number,
  foundation_month: Number,
  foundation_year: Number,
  house: String,
  id: String (uuid4; required),
  images: Array[Attachment],
  is_open: Boolean,
  lat: Number,
  lon: Number,
  more: TagMore,
  name: String (required),
  number_of_students: Number,
  org_membership: {},
  phone: String,
  post_count: Number (required),
  postal_code: String,
  principal_name: String,
  principal_surname: String,
  required_languages: Array[String],
  teaching_languages: Array[String],
  twitter: String,
  updated_at: String (date representation; required),
  url_name: String (url; required),
  website: String,
  wikipedia: String
}
```

`LightSchool` comes with each post as related tag instead of full version of School
```
LightSchool = {
  id: String (uuid4; required),
  url_name: String (url; required),
  name: String (required)
});
```