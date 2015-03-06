### Accepted

Checks to make sure the current field's checked attribute is set to true.

_How To Use_: `"my-fields-name-attribute": "accepted"`

_Accepted Parameters_: **None**

### Alpha

Checks to make sure the field's value only contains English alphabetical characters.

_How To Use_: `"my-fields-name-attribute": "alpha"`

_Accepted Parameters_: **None**


### Alpha Dash

Checks to make sure the field's value only contains English alphabetical characters, underscores and hyphens.

_How To Use_: `"my-fields-name-attribute": "alphaDash"`

_Accepted Parameters_: **None**


### Alpha Numeric

Checks to make sure the field's value only contains English alphabetical characters, underscores, hyphens and numerical values.

_How To Use_: `"my-fields-name-attribute": "alphaNum"`

_Accepted Parameters_: **None**


### Between

Checks to make sure the field's value is of numerical type and it is between the two provided values; min and max.

_How To Use_: `"my-fields-name-attribute": "between:12,30"`

_Accepted Parameters_: **Min**, **Max**


### Between Length

Checks to make sure the field's value length is between the two provided values; minLength and maxLength.

_How To Use_: `"my-fields-name-attribute": "betweenLength:12,30"`

_Accepted Parameters_: **Min Length**, **Max Length**


### Contains

Checks to make sure the field's value is one of the provided values.

_How To Use_: `"my-fields-name-attribute": "contains:foo,bar,baz,..."`

_Accepted Parameters_: **Comma Separated List Of Values**


### Date Before

Checks to make sure the field's value, a date, came before the provided value.

_How To Use_: `"my-fields-name-attribute": "dateBefore:03/06/2015"`

_Accepted Parameters_: **Date As A String (YYYY-MM-DD, MM/DD/YYYY, etc.)**


### Date After

Checks to make sure the field's value, a date, comes after the provided value.

_How To Use_: `"my-fields-name-attribute": "dateAfter:03/06/2015"`

_Accepted Parameters_: **Date As A String (YYYY-MM-DD, MM/DD/YYYY, etc.)**


### Different

Checks to make sure the field's value is different from another field's value; you supply the other field's name attribute.

_How To Use_: `"my-fields-name-attribute": "different:another-fields-name-attribute"`

_Accepted Parameters_: **Another Field's Name Attribute**


### Digits Length

Checks to make sure the field's value is of numerical type and has the same length, character wise, as the supplied value.

_How To Use_: `"my-fields-name-attribute": "digitsLength:10"`

_Accepted Parameters_: **Length**


### Digits Length Between

Checks to make sure the field's value is of numerical type and has a length, character wise, between the two supplied values; minLength and maxLength.

_How To Use_: `"my-fields-name-attribute": "digitsLength:10,50"`

_Accepted Parameters_: **Min Length**, **Max Length**


### Email

Checks to make sure the field's value is a valid email address.

_How To Use_: `"my-fields-name-attribute": "email"`

_Accepted Parameters_: **None**


### IPv4

Checks to make sure the field's value is a valid IPv4 address.

_How To Use_: `"my-fields-name-attribute": "ipv4"`

_Accepted Parameters_: **None**


### Max

Checks to make sure the field's value is of numerical type and it is less than or equal to the value supplied.

_How To Use_: `"my-fields-name-attribute": "max:10"`

_Accepted Parameters_: **Max**


### Max Length

Checks to make sure the field's value length is less than or equal to the provided value.

_How To Use_: `"my-fields-name-attribute": "maxLength:10"`

_Accepted Parameters_: **Max Length**


### Min

Checks to make sure the field's value is of numerical type and it is greater than or equal to the value supplied.

_How To Use_: `"my-fields-name-attribute": "min:10"`

_Accepted Parameters_: **Min**


### Min Length

Checks to make sure the field's value length is greater than or equal to the provided value.

_How To Use_: `"my-fields-name-attribute": "minLength:10"`

_Accepted Parameters_: **Min Length**


### Not In

Checks to make sure the field's value is **NOT** one of the provided values.

_How To Use_: `"my-fields-name-attribute": "notIn:foo,bar,baz,..."`

_Accepted Parameters_: **Comma Separated List Of Values**


### Number

Checks to make sure the field's value is of numerical type.

_How To Use_: `"my-fields-name-attribute": "number"`

_Accepted Parameters_: **None**


### Required

Checks to make sure the field's value is not `null`, `undefined` or `false`.

_How To Use_: `"my-fields-name-attribute": "required"`

_Accepted Parameters_: **None**


### Required If

Checks to make sure the field's, the one under validation, value is not `null`, `undefined` or `false` IF the field passed in as the first parameter equals the value passed in as the second parameter.

_How To Use_: `"my-fields-name-attribute": "requiredIf:my-second-fields-name-attribute:valueToTest"

_Accepted Parameters_: **Another Field's Name Attribute** and **A Value To Test**


### Required If Not

Checks to make sure the field's, the one under validation, value is not `null`, `undefined` or `false` IF the field passed in as the first parameter DOES NOT equal the value passed in as the second parameter.

_How To Use_: `"my-fields-name-attribute": "requiredIfNot:my-second-fields-name-attribute:valueToTest"

_Accepted Parameters_: **Another Field's Name Attribute** and **A Value To Test**


### Same

Checks to make sure the field's value is the same as another field's value; you supply the other field's name attribute.

_How To Use_: `"my-fields-name-attribute": "same:another-fields-name-attribute"`

_Accepted Parameters_: **Another Field's Name Attribute**


### URL

Checks to make sure the field's value is a valid Uniform Resource Locator (URL).

_How To Use_: `"my-fields-name-attribute": "url"`

_Accepted Parameters_: **None**