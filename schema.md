# Vogliamo creare uno spazio virtuale in stile social network dove gli utenti possano condividere le proprie esperienze. Ogni utente può creare dei post, al quale può aggiungere media come foto e video. Gli altri utenti possono interagire con il post esprimendo il loro gradimento attraverso un semplice "mi piace".


## Tables:
- users
- posts
- medias


### Table: users
- id
- name
- mail
- password
- phone
- profile-picture
- homelink


### Table: posts
- id
- user_id
- title
- description
- link
- tags


### Table: medias
- id
- url
- type (photo/video)


### Table: actions
- id
- user_id
- post_id
- type(like, save, repost)


### Pivot Table: media_post
- media_id
- post_id
