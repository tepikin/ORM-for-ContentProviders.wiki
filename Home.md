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
MyObject object = cursorToObject(cursor, MyObject.class);// now Object contains values from bundle.
                                                         // object.messageCount == 10.
                                                         // object.messageText == "test".
```

###1.2)Entity annitations
```java
public class Entity {
    @MappedField  //set field used for mapping
    private String text = "text";

    @MappedField(name = "date_1")  //set mapped field name
    private Date date = new Date();

    @MappedField(isMappedOut = false) //is field mast mapped from this object to othes
    private int id = 1;

    @MappedField(isMappedIn = false) //is field mast get values to this object from othes
    private int id = 1;

   @MappedField(isMappedIn = false;isMappedOut = false) //equal not mapped field
    private int id = 1;

}
```