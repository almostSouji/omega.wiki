# Property key accessors

To easily inspect nested objects, Omega rules allow accessing nested properties with the `.` notation: `key.prop.subprop`. For example `author.username|startswith: foo` could evaluate a message against its author's username.