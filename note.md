```
http://stackoverflow.com/questions/24028171/redis-as-unique-atomic-id-generator-thread-safe-way-for-web-app-to-avoid-race?rq=1
```
```
[5:39:44 PM] S N G: first we need to discuss everything about the counter stored in file and the alternatives
[5:39:58 PM] client:Marcin Waligórski [bitmarket server]: righ
[5:39:59 PM] client:Marcin Waligórski [bitmarket server]: ok
[5:40:51 PM] client:Marcin Waligórski [bitmarket server]: if you ask me, I think that flat files are somewhat dangerous
[5:41:00 PM] S N G: right
[5:41:06 PM] client:Marcin Waligórski [bitmarket server]: but the problem is I can't tell you from which point
[5:41:21 PM] S N G: doesn't matter
[5:41:33 PM] S N G: we should heed gut feelings
[5:41:39 PM] client:Marcin Waligórski [bitmarket server]: :)
[5:42:16 PM] S N G: file might fail us if we have that vm crash ?
[5:42:47 PM] client:Marcin Waligórski [bitmarket server]: data loss probability from file and SQL table is nearly the same
[5:42:57 PM] client:Marcin Waligórski [bitmarket server]: nothing changes here
[5:43:11 PM] S N G: ok, and so we discuss alternatives
[5:43:45 PM] client:Marcin Waligórski [bitmarket server]: so we have
[5:43:48 PM] client:Marcin Waligórski [bitmarket server]: Redis
[5:43:56 PM] client:Marcin Waligórski [bitmarket server]: SQL table event
[5:44:06 PM] client:Marcin Waligórski [bitmarket server]: Mongo
[5:44:31 PM] client:Marcin Waligórski [bitmarket server]: let's say Mongo is reserver for other usage
[5:44:37 PM] S N G: true
[5:44:41 PM] client:Marcin Waligórski [bitmarket server]: that leaves us SQL and Redis
[5:44:47 PM] S N G: right
[5:45:18 PM] client:Marcin Waligórski [bitmarket server]: mayby we can try Redis on this one ?
[5:45:29 PM] S N G: why not
[5:45:46 PM] S N G: let me see if I already did something like this
[5:46:01 PM] client:Marcin Waligórski [bitmarket server]: and treat it as a entry for longterm relationship
[5:46:08 PM] client:Marcin Waligórski [bitmarket server]: with Redis
[5:47:38 PM] S N G: yes, I am checking my notes
[5:47:45 PM] S N G: I knew about this since 2013
[5:47:56 PM] client:Marcin Waligórski [bitmarket server]: sure
[5:48:17 PM] client:Marcin Waligórski [bitmarket server]: I've just checked on of Redis instances managed by us.
[5:48:27 PM] client:Marcin Waligórski [bitmarket server]: It's working on 100% on 24/7.
[5:48:37 PM] client:Marcin Waligórski [bitmarket server]: I calculated the stats to be: 50K commands per second :)
[5:49:32 PM] S N G: and we already have Redis instance in dev-pl, with a test code
[5:49:47 PM] S N G: I will use that
```