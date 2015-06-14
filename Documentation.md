The documentation to all Java classes and methods can be found inside the documentation folder.

A brief description of the XML Schema, that validates uploaded XML files:

-XML file, **must** contain **exactly 1** root element `<beans>`.

-Inside `<beans>`, there must be **at least 1** element `<bean>`, and **exactly 1** element `<camelContext>`.

-Inside `<bean>`, there must occur **at least 1** element `<property>`, which describes the property of a bean.

-Inside `<camelContext>`, there must occur **exactly 1** element `<route>` with **exactly 1** element `<from>` and unbounded number of elements `<to>`. 

To see some pre-written XML files, see the folder `src/main/resources/routes`.

Before every transformation, an XML file is being validated by that schema, so you will see a message when it is not valid.