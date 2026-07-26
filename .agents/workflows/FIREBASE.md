---
description: firebase
---

# Firebase Specification

Version 1.0

---

# Firebase Services

The application uses

Firebase Firestore

Firebase Storage

Optional

Firebase Analytics

Firebase Crashlytics

Authentication is not required in MVP.

---

# Firestore Responsibilities

Store

Topics

Pinyin

Vocabulary

Sentence

Progress

Favorites

Settings

Firestore is the primary data source.

---

# Storage Responsibilities

Store

Audio

Images

Folder Structure

audio/

    pinyin/

    vocabulary/

    sentence/

images/

    topics/

    vocabulary/

---

# Audio File Naming

{id}.mp3

Examples

apple.mp3

hello.mp3

ma1.mp3

---

# Image Naming

{id}.png

Examples

apple.png

family.png

travel.png

---

# Application Flow

Fragment

↓

ViewModel

↓

Repository

↓

Firebase

↓

Repository

↓

ViewModel

↓

Fragment

Never skip Repository.

---

# Firebase Package

data/

    firebase/

        FirestoreService.java

        StorageService.java

        FirebaseConstants.java

---

# Repository Responsibilities

Load Topics

Load Pinyin

Load Vocabulary

Load Sentences

Save Progress

Load Favorites

Save Favorites

Every Repository returns Domain Models.

Never expose Firebase SDK objects.

---

# DTO Mapping

Firestore

↓

DTO

↓

Mapper

↓

Domain Model

Example

VocabularyDto

↓

VocabularyMapper

↓

Vocabulary

---

# Firestore Service

Responsibilities

Read Collection

Read Document

Query Collection

Update Document

Delete (Soft Delete)

Service does not contain business logic.

---

# Storage Service

Responsibilities

Load Audio URL

Load Image URL

Upload Resources

Delete Resources

---

# Firebase Constants

Do not hardcode collection names.

Example

COLLECTION_TOPIC

COLLECTION_PINYIN

COLLECTION_VOCABULARY

COLLECTION_SENTENCE

COLLECTION_PROGRESS

COLLECTION_SETTINGS

---

# Offline

Enable Firestore Offline Persistence.

Repository should continue working without modification.

---

# Error Handling

Repository catches every FirebaseException.

Repository returns

Result.Success

Result.Error

Never expose FirebaseException outside Repository.

---

# Image Loading

Firebase Storage

↓

Download URL

↓

Glide

↓

Memory Cache

---

# Audio Loading

Firebase Storage

↓

Download URL

↓

AudioManager

↓

MediaPlayer

Only one MediaPlayer instance.

---

# Security Rules

Learning Content

Read

Allow

Write

Deny

Progress

Read

Allow

Write

Allow

Favorites

Read

Allow

Write

Allow

---

# Build Configuration

google-services.json

Must exist.

Never commit secrets.

---

# Firebase Initialization

Application

↓

FirebaseApp.initializeApp()

↓

Repository Ready

---

# Analytics Events (Optional)

OpenModule

OpenTopic

OpenLesson

PlayAudio

StartPractice

FinishPractice

Search

Favorite

---

# Crashlytics

Enabled

Release

Disabled

Debug

---

# Development Rules

Never access Firebase inside

Activity

Fragment

ViewModel

Adapter

Only Repository communicates with Firebase.

Never duplicate Firestore queries.

Always use FirebaseConstants.

Always map DTO to Domain Model.
