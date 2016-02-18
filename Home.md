Welcome to the ORM-for-ContentProviders wiki!

1. Mapping    
    1. Mapping types
    2. Entity annitations

### 1.i Mapping types
  
`MapperHelper` let you convert data between Object, Bundle, Cursor, ContentValues.

Supported types:
 * Double
 * Float
 * Boolean
 * Long
 * Integer
 * Short
 * Byte
 * Byte[]
 * String
 * Date (mapped as long everywhere except Object )

---
Example
```java
// example class of mapped object.
class MyObject {
    @MappedField(name = "custom_field_name")
    private int messageCount = 1;

    @MappedField
    private String messageText = "";
}


// use Bundle as DataSource 
Bundle bundle = new Bundle();
bundle.putString("messageText","test");
bundle.putString("custom_field_name",10);

                                                                       // XXX usage here - one row for convert. 
MyObject object = MapperHelper.cursorToObject(bundle , MyObject.class);// now Object contains values from bundle.
                                                                       // object.messageCount == 10.
                                                                       // object.messageText == "test".
```

### 1.ii Entity annotations

You mast anotated fields as `@MappedField` for applay mapping for it.
Not Annotated fields not used in mapping.

You may set custom name for field used in mapper as
```java
    @MappedField(name = "date_1")  //set mapped field name
    private Date var = new Date();
```

You may us singl arrow for mapping (jast get field from object `isMappedIn = false`, or just set in)
```java
    @MappedField(isMappedOut = false) //is field mast mapped from this object to othes
    private int var1;

    @MappedField(isMappedIn = false) //is field mast get values to this object from othes
    private int var2;
```

---
Example
```java
public class Entity {

    @MappedField  //set field used for mapping with name "text"
    private int var1;

    @MappedField(name = "date_1")  //set mapped field name
    private int var2;

    @MappedField(isMappedOut = false) //is field mast mapped from this object to othes
    private int var3;

    @MappedField(isMappedIn = false) //is field mast get values to this object from othes
    private int var4;

    @MappedField(isMappedIn = false;isMappedOut = false) //equal not mapped field
    private int var5;

    private int var6; //not mapped field

}
```