Pepyatka uses Redis key-value storage as a database:

```
username:<username>:uid

type is a enum of set of { "user", "group" } # not implemented yet

user:<userId> { username, hashedPassword, salt, createdAt, updatedAt, type }
user:<userId>:timelines { RiverOfNews, Posts, Likes, Comments, DirectMessages, [name*] }
user:<userId>:administrators { <userId>:<timestamp> } # not implemented yet
* DirectMessages not implemented yet
* Custom lists not implemented yet
user:<userId>:subscriptions ( <timelineId>:<timestamp> )

reserved usernames:
- anonymous
- everyone

timeline:<timelineId> { name, userId }
timeline:<timelineId>:posts ( <postId>:<timestamp> )
timeline:<timelineId>:subscribers ( <userId>:<timestamp> )

as special case there is timeline: timeline:everyone

post:<postId> { body, createdAt, updatedAt, userId, timelineId }
post:<postId>:comments [ <commentId> ]
post:<postId>:attachments [ <attachmentId> ]
post:<postId>:timelines ( <timelineId> )
post:<postId>:likes ( <userId> )

comment:<commentId> { body, createdAt, updatedAt, createdBy, postId }

attachment:<attachmentId> { mimeType, filename, extension, path, createdAt, updatedAt, postId, thumbnailId? }

stats:<userId> { posts, likes, discussions, subscribers, subscriptions }
stats:posts { <userId>:<posts> }
stats:likes { <userId>:<likes> }
stats:discussions { <userId>:<discussions> }
stats:subscribers { <userId>:<subscribers> }
stats:subscripions { <userId>:<subscriptions> }

tags:<userId> { <tag>:<score> } # implemented only for everyone, see below

as special case there are tags: tags:everyone

rss:<id>:users ( <userId> )
rss:<id> { url, createdAt, updatedAt }
rss_ids ( <rssId> ) # to be refactored to sorted set
user:<userId>:rss ( <url> )
rss:<url> { id } # to be refactored to string value

```
