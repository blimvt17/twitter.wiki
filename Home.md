# Welcome to Twitter Clone
## Objectives: 
- sign up page https://snipboard.io/vMkiKs.jpg
- log in page https://snipboard.io/Ytes8q.jpg
- scrollable home page https://snipboard.io/PhZrsq.jpg
- posting a tweet
- like button on a tweet
- comments on a tweet

## Front End 

Tech stack: React, TypeScript

## Back End

Tech stack: Spring Boot, Maven

## ERD

**Entities:**
- User
- Tweet
- Hashtag
- Mention
- Retweet
- Like
- Follow

**Relationships:** 
```
User can create many tweets (one-to-many)
Tweet can have many hashtags (many-to-many)
Tweet can mention many users (many-to-many)
Tweet can be retweeted by many users (many-to-many)
Tweet can be liked by many users (many-to-many)
User can follow many other users (many-to-many)
```

**User:**
```
user_id (PK)
username
email
password
bio
location
website
created_at
updated_at
```

**Tweet:**
```
tweet_id (PK)
user_id (FK)
content
created_at
updated_at
Hashtag:
hashtag_id (PK)
hashtag_name
created_at
```

**Mention:**
```
mention_id (PK)
user_id (FK)
tweet_id (FK)
created_at
Retweet:
retweet_id (PK)
user_id (FK)
tweet_id (FK)
created_at
```

**Like:**
```
like_id (PK)
user_id (FK)
tweet_id (FK)
created_at
Follow:
follow_id (PK)
user_id (FK)
follower_user_id (FK)
created_at
```

## API
## Dev history 
