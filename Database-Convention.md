_Data is stored in Cloud Firestore by Firebase. To learn more about the way in which data is stored and accessed please refer the official documentation._

## Approach and Guidelines

The data in a document will be structured in such a way to match the model for a view.

Attributes in a document will have a **type** and an **optional** flag. The type is either a primitive type (int, string, etc.) or a project scoped _enum_ type (such as Role, Status etc.). This enum type is actually a form to store common String constants, so it should be noted that these types are in fact **Strings** but can only take some specific values (or so is expected)

# Collection: Volunteers

Contains documents referring the profile data of a volunteer (which will be displayed in the page “My Profile”). Documents in this collection will follow the convention for document: volunteer.

Document **ids** will match the user **uid** of which additional information is stored. This convention is used in order to enable writing security rules with less database reads.

# Document: Volunteer

Volunteer documents are the model for the view “My Profile”. The document convention is:

```
{
  profilePictureUrl,
  name,
  defaultRole?,
  status,
  activeVolunteering?,
  history
}
```

### `profilePictureUrl`

URL to the profile picture to display

**Type:** String

**Optional:** false

### `name`

Volunteer display name

**Type:** String

**Optional:** false

### `status`

Volunteer enrollment status

**Type:** Status

**Optional:** false

### `defaultRole`

The default role of the volunteer, if chosen

**Type:** Role

**Optional:** true


### `activeVolunteering`

Position where volunteer should serve

**Type:** Position

**Optional:** `status != active`


### `history`

The history of roles that the volunteer has had in the previous period

**Type:** Array<Role>

**Optional:** false
