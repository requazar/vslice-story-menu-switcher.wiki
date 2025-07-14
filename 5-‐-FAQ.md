# Q: I'm getting the error `Invalid Iterator`, what do I do?
A: Make sure your merge is correct. An example merge would be: `[
 { "op": "add", "path": "/-", "value": "capsules/my-cool-capsule.json" }
]`

# Q: I'm getting the "there is no TEXT asset error", what do I do? 
Make sure your capsule exists and it's in the location specified in your merged values. Remember, it is relative to the data folder, not the root directory!
