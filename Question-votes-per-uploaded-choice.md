**Version:** >= 3.0.1  
**Description:** Gets the median responses per session.  A response can be a vote or a skip.  The range of possible values is 0 - ∞  
**Format:** xml  
**URL:** `GET /questions/#{question_id}/votes_per_uploaded_choice.xml?only_active=true`  
**Returns:** value  
**Parameters:**  

> ``only_active`` optional, defaults to false. If true it'll only include active choices in the calculation

```xml
<?xml version="1.0" encoding="UTF-8"?>
<hash>
  <value type="float">13.7317073170732</value>
</hash>
```

If there are no sessions:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<hash>
  <value nil="true"></value>
</hash>
```