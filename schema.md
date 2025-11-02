# Vogliamo creare uno spazio virtuale in stile social network dove gli utenti possano condividere le proprie esperienze. Ogni utente può creare dei post, al quale può aggiungere media come foto e video. Gli altri utenti possono interagire con il post esprimendo il loro gradimento attraverso un semplice "mi piace".


## Tables:
- users
- posts
- medias
- actions


### Table: users
- id: BIGINT AUTO_INCREMENT NOT NULL UNIQUE PK INDEX
- name: VARCHAR(30) NOT NULL UNIQUE
- mail: VARCHAR(30) NOT NULL UNIQUE
- password: VARCHAR(25) NOT NULL
- phone: CHAR(10) NULL
- profile-picture: VARCHAR(100) NULL
- homelink: VARCHAR(50) NOT NULL UNIQUE


### Table: posts
- id: BIGINT AUTO_INCREMENT NOT NULL UNIQUE PK INDEX
- user_id: FK
- title: VARCHAR(50) NOT NULL
- description: TEXT NOT NULL
- date: DATETIME NOT NULL
- link: VARCHAR(50) NOT NULL
- tags: TEXT NULL


### Table: medias
- id: BIGINT AUTO_INCREMENT NOT NULL UNIQUE PK INDEX
- url: VARCHAR(100) NOT NULL UNIQUE
- type (photo/video): TINYINT NOT NULL


### Table: actions
- id: BIGINT AUTO_INCREMENT NOT NULL UNIQUE PK INDEX
- user_id: FK
- post_id: FK
- type(like, save, repost): CHAR (1) (L, S, R) NOT NULL
- date: DATETIME NOT NULL


### Pivot Table: media_post
- media_id: FK
- post_id: FK
