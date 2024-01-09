h1. Create/Update Demographic Data

Notes: If a datum that matches the provided key already exists, it will be updated with the new value rather than a new datum being created. To prevent setting the updated_at on the case, the no-touch attribute must be set on *every* datum provided in the array.

<pre><code>POST => X:{schedule_token}@/open_api/v1/cases/case_id/demographic_and_insurance_data.[json|xml]</code></pre>

h2. Created

h3. Sample JSON response

<pre>
{"ops_data":[{"id":11863},{"id":11864}]}
</pre>

h3. Sample XML response

<pre>
<ops-data type="array">
  <ops-datum>
    <id type="integer">11863</id>
  </ops-datum>
  <ops-datum>
    <id type="integer">11864</id>
  </ops-datum>
</ops-data>
</pre>

h2. Unprocessable Entity

h3. Sample JSON response

<pre>
{                                                                                                                                                                                                                                                                                                                                           
  "ops_data": [                                                                                                                                                                                                                                                                                                                             
    {                                                                                                                                                                                                                                                                                                                                       
      "key": "foo",                                                                                                                                                                                                                                                                                                                         
      "value": null,                                                                                                                                                                                                                                                                                                                        
      "hidden": true,                                                                                                                                                                                                                                                                                                                       
      "errors": {                                                                                                                                                                                                                                                                                                                           
        "value": [                                                                                                                                                                                                                                                                                                                          
          "can't be blank"                                                                                                                                                                                                                                                                                                                  
        ],                                                                                                                                                                                                                                                                                                                                  
        "key": [                                                                                                                                                                                                                                                                                                                            
          "must be unique"                                                                                                                                                                                                                                                                                                                  
        ]                                                                                                                                                                                                                                                                                                                                   
      }                                                                                                                                                                                                                                                                                                                                     
    },                                                                                                                                                                                                                                                                                                                                      
    {                                                                                                                                                                                                                                                                                                                                       
      "key": "foo",                                                                                                                                                                                                                                                                                                                         
      "value": "baz",                                                                                                                                                                                                                                                                                                                       
      "hidden": true,                                                                                                                                                                                                                                                                                                                       
      "errors": {                                                                                                                                                                                                                                                                                                                           
        "key": [                                                                                                                                                                                                                                                                                                                            
          "must be unique"                                                                                                                                                                                                                                                                                                                  
        ]                                                                                                                                                                                                                                                                                                                                   
      }                                                                                                                                                                                                                                                                                                                                     
    }                                                                                                                                                                                                                                                                                                                                       
  ]                                                                                                                                                                                                                                                                                                                                         
}                   
</pre>

h3. Sample XML response

<pre>
<ops-data type="array">
  <ops-datum>
    <key>foo</key>
    <value nil="true" />
    <hidden type="boolean">true</hidden>
    <errors>
      <value type="array">
        <value>can't be blank</value>
      </value>
      <key type="array">
        <key>must be unique</key>
      </key>
    </errors>
  </ops-datum>
  <ops-datum>
    <key>foo</key>
    <value>bar</value>
    <hidden type="boolean">true</hidden>
    <errors>
      <key type="array">
        <key>must be unique</key>
      </key>
    </errors>
  </ops-datum>
</ops-data>
</pre>

h5. Status Codes / Messages

|Response Code|Response Message|
|201|_(message as above)_|
|401|_(Unauthorized)_|
|404|Case Not Found|
|422|_(Unprocessable Entity)_|

h3. Sample JSON Payload

<pre>
{
  "demographic_and_insurance_data": [
    {
      "key": "foo",
      "value": "bar",
      "hidden": true,
      "no_touch": false
    },
    {
      "key": "biz",
      "value": "baz",
      "hidden": true,
      "no_touch": false
    }
  ]
}
</pre>

h3. Sample XML Payload

<pre>
<demographic-and-insurance-data type="array">
  <demographic-and-insurance-datum>
    <key>foo</key>
    <value>bar</value>
    <hidden type="boolean">true</hidden>
    <no-touch type="boolean">false</no-touch>
  </demographic-and-insurance-datum>
  <demographic-and-insurance-datum>
    <key>biz</key>
    <value>baz</value>
    <hidden type="boolean">true</hidden>
    <no-touch type="boolean">false</no-touch>
  </demographic-and-insurance-datum>
</demographic-and-insurance-data>
</pre>