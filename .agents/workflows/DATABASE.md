---
description: database
---

# Firestore Database Specification

Version: 1.0

---

# Overview

The application stores all learning content inside Firebase Firestore.

Database Principles

- No duplicated data.
- One responsibility per collection.
- Soft delete only.
- Repository handles all database operations.
- Every document has a unique id.
- Every document contains createdAt and updatedAt.

---

# Collections

topics

pinyins

vocabularies

sentences

progress

settings

favorites

---

# Collection : topics

Purpose

Store learning categories.

Document Path

topics/{topicId}

Fields

id : String

type : String

nameZh : String

nameEn : String

nameVi : String

description : String

icon : String

imageUrl : String

order : Integer

enabled : Boolean

createdAt : Timestamp

updatedAt : Timestamp

Example

food

Greeting

Restaurant

Family

Shopping

Travel

Supported Types

PINYIN

VOCABULARY

SENTENCE

---

# Collection : pinyins

Document Path

pinyins/{id}

Fields

id

initial

final

tone

pinyin

hanzi

english

vietnamese

audioUrl

order

enabled

createdAt

updatedAt

Example

id

ba4

initial

b

final

a

tone

4

pinyin

bà

hanzi

爸

english

Father

vietnamese

Bố

---

# Collection : vocabularies

Document Path

vocabularies/{id}

Fields

id

topicId

hanzi

traditional

simplified

pinyin

english

vietnamese

imageUrl

audioUrl

exampleZh

exampleEn

exampleVi

difficulty

order

enabled

createdAt

updatedAt

Example

苹果

Apple

Táo

---

# Collection : sentences

Document Path

sentences/{id}

Fields

id

topicId

hanzi

pinyin

english

vietnamese

audioUrl

difficulty

order

enabled

createdAt

updatedAt

---

# Collection : favorites

Document Path

favorites/{deviceId}

Sub Collection

items/{itemId}

Fields

module

lessonId

createdAt

---

# Collection : progress

Document Path

progress/{deviceId}

Fields

completedPinyin

completedVocabulary

completedSentence

completedPractice

averageScore

studyTime

lastStudy

updatedAt

Sub Collection

history/{historyId}

History Fields

lessonId

module

mode

direction

correct

wrong

score

duration

createdAt

---

# Collection : settings

Document Path

settings/app

Fields

latestVersion

minimumVersion

maintenance

contactEmail

privacyUrl

termsUrl

---

# Naming Rules

Collection

lowercase

plural

Document ID

lowercase

kebab-case

Example

food

family

shopping

restaurant

---

# Query Rules

Topics

orderBy(order)

Pinyin

orderBy(order)

Vocabulary

where(topicId)

orderBy(order)

Sentence

where(topicId)

orderBy(order)

Favorites

where(deviceId)

Progress

document(deviceId)

---

# Indexes

Create Firestore Indexes

topicId

enabled

order

difficulty

---

# Delete Strategy

Never delete documents.

Use

enabled = false

Repository ignores disabled records.

---

# Pagination

Default

20

Maximum

100

---

# Versioning

Every document contains

createdAt

updatedAt
