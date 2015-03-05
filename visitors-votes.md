**Description:** Return all votes from a visitor identifier

**Format:** JSON

**URL:** GET /visitors/guest/votes.xml?question_id=1

**Parameters:**

* **visitor_identifier:** required, string = "owner" | "guest" | param "visitor_identifier" used when user are voting
* **question_id:** required, int: Specific question votes

**Returns:** Array of votes objects

```json
{
    "votes": [
        {
            "winner": "left",
            "id": 166,
            "left_choice_id": 1,
            "left_choice_data": "bike",
            "right_choice_id": 3,
            "right_choice_data": "bus"
        },
        {}
    ]
}
```

*Notes:*
* headers sent to this request are xml, but content are json