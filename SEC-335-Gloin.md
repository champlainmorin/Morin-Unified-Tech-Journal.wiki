# Gloin Access Reflection
The most difficult part was just throwing stuff at the wall to see what stuck. I tried a lot of different SQL injection techniques before realizing that I was working with a different SQL backend than what I was familiar with. Once SQLMap told me that I was working with SQLite and not MySQL, it made a lot more sense as to why it wasn't working the way I thought. 

## Misc Notes
https://akimbocore.com/article/exploiting-sql-injection-with-sqlmap/ This gave me an Administrator password hash after running sqlmap with the -a flag:

```bash
dirb [url here] -r // To get subdirectories of a website using common names.
```
You can also specify in the URL the subdir that you want to start from. Like I started from https://10.0.5.31/entrance_exam/

Don't forget about 
```bash
1' or 1=1
```

