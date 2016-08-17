### Working core
```xml
  <field name="content" type="text_general" indexed="true" stored="true" multiValued="false"/>
  <field name="domain" type="text_general" multiValued="false" indexed="true" stored="true"/>
  <field name="id" type="string" multiValued="false" indexed="true" required="true" stored="true"/>
  <field name="is_https" type="boolean" default="false" indexed="false" stored="true"/>
  <field name="last_update_time" type="long" default="0" indexed="false" required="false" stored="true" multiValued="false"/>
  <field name="meta_description" type="text_general" indexed="true" stored="true" multiValued="false"/>
  <field name="meta_keywords" type="text_general" indexed="true" stored="true"/>
  <field name="path" type="text_general" multiValued="false" indexed="true" stored="true"/>
  <field name="subdomain" type="text_general" multiValued="false" indexed="true" stored="true"/>
  <field name="title" type="text_general" indexed="true" stored="true" multiValued="false"/>
  <field name="tld" type="text_general" multiValued="false" indexed="true" stored="true"/>
```
### Main core
```xml
  <field name="content" type="text_general" indexed="true" stored="true" multiValued="false"/>
  <field name="domain" type="text_general" multiValued="false" indexed="true" stored="true"/>
  <field name="id" type="string" multiValued="false" indexed="true" required="true" stored="true"/>
  <field name="is_https" type="boolean" default="false" indexed="false" stored="true"/>
  <field name="meta_description" type="text_general" indexed="true" stored="true" multiValued="false"/>
  <field name="meta_keywords" type="text_general" indexed="true" stored="true"/>
  <field name="path" type="text_general" multiValued="false" indexed="true" stored="true"/>
  <field name="subdomain" type="text_general" multiValued="false" indexed="true" stored="true"/>
  <field name="title" type="text_general" indexed="true" stored="true" multiValued="false"/>
  <field name="tld" type="text_general" multiValued="false" indexed="true" stored="true"/>
```