#  Getting a text file with the chatlog

```
grep -E "(.*whisper.*|chat\]: [^\*])" zcatch_log.txt > chatlog.txt
```