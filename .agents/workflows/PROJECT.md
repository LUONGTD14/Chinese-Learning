---
description: project
---

# PROJECT SPECIFICATION

Project Name

Chinese Learning

Version

1.0 MVP

---

# Goal

Develop an Android application for learning Chinese.

The application should be simple, modular, reusable, and maintainable.

The project is intended for AI-assisted development.

Every feature must follow the documentation inside the `/docs` directory.

---

# Target Users

- Beginners learning Chinese
- Students preparing for HSK
- Users learning daily conversations
- Users who prefer learning through English or Vietnamese

---

# Supported Languages

Chinese

English

Vietnamese

---

# Supported Learning Directions

Chinese → English

English → Chinese

Chinese → Vietnamese

Vietnamese → Chinese

---

# Learning Modules

## Module 1

Pinyin

Purpose

Learn pronunciation.

---

## Module 2

Vocabulary

Purpose

Learn words by topic.

---

## Module 3

Sentence

Purpose

Learn common conversations.

---

# Practice Modes

Every module supports the same practice modes.

Read

Listen

Write

Translate

All practice logic must be implemented inside one shared Practice Engine.

No duplicated implementation is allowed.

---

# Functional Requirements

## Home

Display

- Pinyin
- Vocabulary
- Sentence
- Progress
- Settings

---

## Topic

Display available learning topics.

Example

- Family
- Food
- Travel
- Greeting

---

## Lesson

Display

- Chinese
- Pinyin
- English
- Vietnamese
- Audio

---

## Practice

Support

Read

Listen

Write

Translate

Support all language directions.

---

## Progress

Display

- Completed Lessons
- Completed Vocabulary
- Completed Sentences
- Total Practice Sessions
- Accuracy
- Study Time

---

# Non Functional Requirements

Fast

Reusable

Scalable

Offline Friendly (Firestore cache)

Maintainable

Responsive

Material Design

---

# Architecture

Language

Java

UI

XML Layout

ViewBinding

Architecture

MVVM

Repository Pattern

Navigation

Single Activity

Multiple Fragments

Cloud

Firebase Firestore

Firebase Storage

---

# Data Source

Learning Content

Firestore

Audio

Firebase Storage

Images

Firebase Storage

Progress

Firestore

---

# MVP Features

Included

✓ Home

✓ Topic

✓ Lesson

✓ Practice

✓ Progress

✓ Search

✓ Firebase

Excluded

✗ Login

✗ AI Chat

✗ OCR

✗ Voice Recognition

✗ Notification

✗ Payment

✗ Multiplayer

✗ Gamification

---

# Performance Requirements

Application startup < 3 seconds

Firestore requests should be minimized.

Audio loads on demand.

Reuse adapters.

Reuse audio player.

Avoid duplicated queries.

---

# Code Quality Requirements

- MVVM
- Repository Pattern
- LiveData
- ViewBinding
- RecyclerView
- Material Components
- JavaDoc for public classes
- No duplicated code
- No hardcoded strings
- No hardcoded colors
- No business logic inside Fragment

---

# Definition Of Done

A feature is considered complete only if:

- Build succeeds.
- No compile errors.
- No crashes.
- UI matches specification.
- Firebase integration works.
- Documentation updated if needed.
- One feature equals one commit.
- Code follows AGENT_RULES.md.
- Code follows CODING_STANDARD.md.

---

# Future Features

Speech Recognition

OCR

AI Conversation

Flashcard

Matching Game

Daily Challenge

Achievements

Offline Database

Push Notification

These features are intentionally excluded from MVP and should not affect the current architecture.