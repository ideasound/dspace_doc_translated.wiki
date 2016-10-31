This is a configurable framework that lets you define plug-in classes to control the choice of values for a given DSpace metadata fields. It also lets you configure fields to include "authority" values along with the textual metadata value. The choice-control system includes a user interface in both the Configurable Submission UI and the Admin UI (edit Item pages) that assists the user in choosing metadata values.

### Introduction and Motivation 

### Definitions 

### Choice Management

This is a mechanism that generates a list of choices for a value to be entered in a given metadata field.
Depending on your implementation, the exact choice list might be determined by a proposed value or query, or
it could be a fixed list that is the same for every query. It may also be closed (limited to choices produced
internally) or open, allowing the user-supplied query to be included as a choice.

### Authority Control
This works in addition to choice management to supply an authority key along with the chosen value, which is
also assigned to the Item's metadata field entry. Any authority-controlled field is also inherently choice-controlled.

### About Authority Control

The advantages we seek from an authority controlled metadata field are:

**1. There is a simple and positive way to test whether two values are identical**, by comparing authority
keys.
Comparing plain text values can give false positive results e.g. when two different people have a
name that is written the same.
It can also give false negative results when the same name is written different ways, e.g. "J.
Smith" vs. "John Smith".
**2. Help in entering correct metadata values.** The submission and admin UIs may call on the authority to
check a proposed value and list possible matches to help the user select one.
**3. Improved interoperability**. By sharing a name authority with another application, your DSpace can
interoperate more cleanly with other applications.
* For example, a DSpace institutional repository sharing a naming authority with the campus social network would let the social network construct a list of all DSpace Items matching the shared author identifier, rather than by error-prone name matching.

* When the name authority is shared with a campus directory, DSpace can look up the email address of an author to send automatic email about works of theirs submitted by a third party.
That author does not have to be an EPerson.


Authority keys are normally invisible in the public web UIs. They are only seen by administrators editing metadata. The value of an authority key is not expected to be meaningful to an end-user or site visitor.
Authority control is different from the controlled vocabulary of keywords already implemented in the
submission UI:

1. **Authorities are external to DSpace.** The source of authority control is typically an external database or
network resource.

* Plug-in architecture makes it easy to integrate new authorities without modifying any core code.

2. This authority proposal impacts all phases of metadata management.

* The keyword vocabularies are only for the submission UI.
* Authority control is asserted everywhere metadata values are changed, including unattended /batch submission, LNI and SWORD package submission, and the administrative UI.

