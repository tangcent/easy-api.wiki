# First step
- add .easy.api.config in the root of project

# How to set rules?
 [custom rules](https://github.com/tangcent/easy-api/wiki/supported-custom-rules)
# simple example 
##  Module
### set rule of module to tell plugin how to group api
e.g.
simple rule:
```text
module=#module
```
js rule:
```text
module=js:it.doc("module")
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
simple rule:
```text
ignore=#ignore
```
js rule:
```text
ignore=js:it.hasDoc("ignore")
```
the plugin will ignore methods that comment by @ignore like this:
```text
/**
 * some comment of method(api)
 * @ignore
 */
```
