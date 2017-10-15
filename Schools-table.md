## To-do:
- [ ] Combine `principal_name` and `principal_surname` into `principal`.




## Table
| Name          | Type      | schema.org   | Description |
| ------------- | --------- | ------------ | ----------- |
| `id` | `uuid` | | |
| `name` | `text` | `name` | Used as a caption in school tags and as a title on the school page. |
|`url_name` | `text` | | The school's identifier used in urls. Example: "L’École de la Croisée des Chemins" (`name`) -> "LEcole-de-la-Croisee-des-Chemins" (`url_name`) |
| `description` | `text` | `text` | |
| `created_at` | `timestamp` | | |
| `updated_at` | `timestamp` | | This field is updated each time the school is updated or added to a post as a tag.
| `more` | `jsonb` | | Currently may only contain the id of the last editor (`last_editor`). _Probably should create a dedicated column for the last_editor_ |
| `lat` | `numeric(10,8)` | `location.geo.latitude` | Latitude |
| `lon` | `numeric(11,8)` | `location.geo.longitude` | Longitude |
| `is_open` | `boolean` | | |
| `principal_name` | `text` | | |
| `principal_surname` | `text` | | |
| `foundation_date` | `integer` | `foundingDate` | |
| `number_of_students` | `jsonb` | | Currently no school has this field filled yet. _And why is this jsonb?_ |
| `org_membership` | `jsonb` | | Contains organizations in the following format: `{ "Org name": { "is_member": true } }` |
| `teaching_languages` | `jsonb` | | An array or a single string. |
| `required_languages` | `jsonb` | | An array or a single string. |
| `country_id` | `uuid` | | The foreign key of an associated country geotag (references the `geotags` table). |
| `post_count` | `integer` | | Cached amount of posts which contain the school as a tag. |
| | | |
| `postal_code` | `text` | `address.postalCode` | |
| `city` | `text` | `address.addressCity` | |
| `address` | `text` | `address` | |
| `house` | `text` | | |
| `phone` | `text` | `telephone`, `address.telephone` | |
| **URLs:** | | | |
| `website` | `text` | `url` | |
| `facebook` | `text` | | |
| `twitter` | `text` | | |
| `wikipedia` | `text` | | |