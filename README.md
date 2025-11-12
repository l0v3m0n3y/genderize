# genderize
api for genderize.io 
# Example
```nim
import asyncdispatch, genderize, json, strutils
let data = waitFor gender_by_name("name")
echo data
```

# Launch (your script)
```
nim c -d:ssl -r  your_app.nim
```
