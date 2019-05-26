# First step
- add .postman.config in the root of project

# How to set rules?

- \# indicates read from comment tag
- @ indicates read from annotation
   - @xxx means getting the value from the XXX annotation of a method or field
   - The @xxx#yyy representation gets the value from the yyy attribute of the XXX annotation of a method or field

# Support Rules
##  Module
### set rule of module to tell plugin how to group api
e.g.
```text
module=#module
```
the plugin will try to read @module from comment of class like this

```text
/**
 * @module awesome_module
 */
```

##  Ignore
### set rule of method to tell plugin not export it
e.g.
```text
ignore=#ignore
```
the plugin will ignore methods that comment by @ignore like this:
```text
/**
 * some comment of method(api)
 * @ignore
 */
```
