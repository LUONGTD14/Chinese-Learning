---
description: tasks
---

# Development Tasks

Version 1.0

Rule

One Task = One Commit

Every task must compile successfully.

---

# Sprint 1

## Task 001

Initialize Android project.

Acceptance

- Java
- ViewBinding
- Material Components
- Navigation Component
- Build Success

Commit

feat(init): create android project

---

## Task 002

Configure Firebase.

Acceptance

- Firestore
- Storage
- google-services.json
- Firebase initialized

Commit

feat(firebase): initialize firebase

---

## Task 003

Create project package structure.

Acceptance

common

feature

domain

data

navigation

Commit

feat(project): create package structure

---

## Sprint 2

## Task 004

Create domain models.

Acceptance

Topic

Pinyin

Vocabulary

Sentence

Progress

Favorite

Commit

feat(domain): create domain models

---

## Task 005

Create Firestore DTO.

Acceptance

TopicDto

VocabularyDto

SentenceDto

PinyinDto

ProgressDto

Commit

feat(data): create firestore dto

---

## Task 006

Create Mapper classes.

Acceptance

Dto → Domain

Commit

feat(mapper): create mappers

---

## Task 007

Create Repository interfaces.

Acceptance

TopicRepository

VocabularyRepository

SentenceRepository

ProgressRepository

FavoriteRepository

Commit

feat(repository): create repository interfaces

---

## Task 008

Implement Firebase repositories.

Acceptance

Firestore

Storage

DTO Mapping

Commit

feat(firebase): implement repositories

---

# Sprint 3

## Task 009

Create MainActivity.

Acceptance

Navigation Host

Toolbar

Theme

Commit

feat(main): create main activity

---

## Task 010

Create Navigation Graph.

Acceptance

All destinations

Arguments

Back Stack

Commit

feat(nav): create navigation graph

---

## Task 011

Create Home screen.

Acceptance

Module Cards

Search

Progress

Settings

Commit

feat(home): implement home screen

---

# Sprint 4

## Task 012

Create reusable Topic screen.

Acceptance

RecyclerView

Search

Sort

Progress

Commit

feat(topic): create topic screen

---

## Task 013

Create reusable Lesson List screen.

Acceptance

RecyclerView

Audio Button

Favorite Button

Search

Commit

feat(lesson): create lesson list

---

## Task 014

Create Lesson Detail screen.

Acceptance

Chinese

Pinyin

English

Vietnamese

Audio

Example

Commit

feat(detail): create lesson detail

---

# Sprint 5

## Task 015

Implement AudioManager.

Acceptance

Singleton

Play

Pause

Stop

Release

Commit

feat(audio): create audio manager

---

## Task 016

Play lesson audio.

Acceptance

Reuse AudioManager

Commit

feat(audio): implement lesson audio

---

# Sprint 6

## Task 017

Create Practice Engine.

Acceptance

Generic

Reusable

Independent

Commit

feat(practice): create practice engine

---

## Task 018

Create Question Generator.

Acceptance

Random

Difficulty

No duplicates

Commit

feat(practice): create question generator

---

## Task 019

Create Practice Session.

Acceptance

State

Score

Progress

Commit

feat(practice): create session

---

# Sprint 7

## Task 020

Implement Read mode.

Commit

feat(read): implement read mode

---

## Task 021

Implement Listen mode.

Commit

feat(listen): implement listen mode

---

## Task 022

Implement Write mode.

Commit

feat(write): implement write mode

---

## Task 023

Implement Translate mode.

Commit

feat(translate): implement translate mode

---

# Sprint 8

## Task 024

Create Summary screen.

Acceptance

Correct

Wrong

Score

Duration

Retry

Commit

feat(summary): create summary screen

---

## Task 025

Save Progress.

Acceptance

Firestore

History

Commit

feat(progress): save learning progress

---

## Task 026

Create Progress screen.

Acceptance

Statistics

History

Completed Lessons

Commit

feat(progress): create progress screen

---

# Sprint 9

## Task 027

Implement Search.

Acceptance

Chinese

Pinyin

English

Vietnamese

Commit

feat(search): implement search

---

## Task 028

Implement Favorite.

Acceptance

Add

Remove

List

Commit

feat(favorite): implement favorites

---

## Sprint 10

## Task 029

Create Settings screen.

Acceptance

Theme

Language

About

Version

Commit

feat(settings): create settings

---

## Task 030

Optimize application.

Acceptance

No duplicate Firestore query

Reuse adapters

Reuse AudioManager

Reduce memory usage

Commit

refactor(core): optimize performance

---

## Task 031

Release MVP.

Acceptance

Build Success

No Crash

Documentation Updated

Commit

release(v1.0): chinese learning mvp

---

# Development Rules

Every task must:

- Build successfully.
- Follow MVVM.
- Use ViewBinding.
- Use Repository.
- Avoid duplicate code.
- Update documentation if architecture changes.
- Include JavaDoc for public classes.
- Pass manual testing before commit.

Never start a new task until the current task is complete.