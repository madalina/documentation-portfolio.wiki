# json documentation

JSON Example:
```
{
"song":
   {
      "title": "Hey Jude",
      "artist": "The Beatles",
      "musicians": 
         ["John Lennon", "Paul McCartney", 
             "George Harrison", "Ringo Starr"]
   }
}
```

Documentation example:

Element | Description | Type | Notes
:------ | :---------- | :--- | :----
song | Top level | song data type 
- title | Song title | string
- artist | Artist name | string
- musicians | A list of musicians playing the song | array of string