# Property key accessors

Contrary to sigma rules, this project has to deal with nested javascript objects, hence allowing property accessors is vital.   
You can access nested properties by `.` notation: `key.prop.subprop`. For example `author.username|startswith: foo` could evaluate a message against its author's username.