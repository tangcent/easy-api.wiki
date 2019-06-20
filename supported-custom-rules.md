# supported rules
rule key | context | desc
:-: | :-: | :-: 
module | class | how to group api |
ignore | class/method| ignore api in class |
json.rule.field.name | field| the property name for field |
json.rule.field.ignore | field | ignore field |
json.rule.convert | - | the property type for field |
doc.field | field | the additional doc for field |
doc.method | method | the additional doc for method |

# simple rule
- \# indicates read from comment tag
- @ indicates read from annotation
   - @xxx means getting the value from the XXX annotation of a method or field
   - The @xxx#yyy representation gets the value from the yyy attribute of the XXX annotation of a method or field

# js rule
- support context:it
- support method in it:
     * it.name():String
     * it.hasAnn("annotation_name"):Boolean
     * it.ann("annotation_name"):String?
     * it.ann("annotation_name","attr"):String?
     * it.doc():String
     * it.doc("tag"):String?
     * it.doc("tag","subTag"):String?
     * it.hasDoc("tag"):Boolean

- additional
   - if it is class
     * it.methods():method[]
     * it.methodCnt():int
     * it.field():field[]
     * it.fieldCnt():int
     * it.isExtend("cls"):Boolean
     * it.isMap():Boolean
     * it.isCollection():Boolean
     * it.isArray():Boolean

  - if it is method
     * it.returnType():class
     * it.isVarArgs():Boolean
     * it.args():arg[]
     * it.argTypes():class[]
     * it.argCnt():int
     * it.containingClass():class

  - if it is field
     * it.type():class
     * it.containingClass():class
     * it.jsonName():String

  - if it is arg
     * it.name():String
     * it.type():class
     * it.isVarArgs():Boolean