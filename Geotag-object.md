```
Geotag = {
  admin: Geotag,
  admin1_code: String,
  admin1_id: String (uuid4),
  continent: Geotag,
  continent_code: String (one of continents codes: "EU", "AS", "NA", "SA", "OC", "AF", "AN"),
  continent_id: String (uuid4),
  country: Geotag,
  country_code: String,
  country_id: String (uuid4),
  created_at: String (date representation; required),
  geonames_admin1_id: Number,
  geonames_city_id: Number,
  geonames_country_id: Number,
  geonames_id: String,
  id: String (uuid4; required),
  land_mass: Number,
  lat: Number,
  lon: Number,
  more: TagMore,
  name: String (required),
  post_count: Number (required),
  type: String (potentially one of "Country", "Continent", "AdminDivision1", or similar; needs improvement),
  updated_at: String (date representation; required),
  url_name: String (url; required)
}
```