---
description: pratice engine
---

# Practice Engine Specification

Version: 1.0

---

# Overview

Practice Engine is the core learning module.

Every learning feature must reuse this engine.

Never create a separate practice implementation for:

- Pinyin
- Vocabulary
- Sentence

The engine must be generic and reusable.

---

# Supported Modules

PINYIN

VOCABULARY

SENTENCE

---

# Supported Practice Modes

READ

LISTEN

WRITE

TRANSLATE

Future

FLASHCARD

MATCHING

SPEAKING

HANDWRITING

---

# Supported Learning Directions

ZH_EN

EN_ZH

ZH_VI

VI_ZH

The engine must support all directions without changing business logic.

---

# Practice Flow

Select Module

↓

Select Topic

↓

Select Lesson

↓

Select Practice Mode

↓

Select Language Direction

↓

Generate Questions

↓

Answer

↓

Validate

↓

Show Correct Answer

↓

Next

↓

Summary

↓

Save Progress

---

# Practice Session

A Practice Session contains

sessionId

module

topicId

practiceMode

learningDirection

questionCount

currentQuestion

correctAnswer

wrongAnswer

score

accuracy

startTime

finishTime

duration

---

# Question

Every question contains

questionId

lessonId

module

mode

direction

questionText

answer

options

audioUrl

imageUrl

difficulty

---

# Question Generator

Responsibilities

Generate random questions.

Avoid duplicated questions.

Support filtering by topic.

Support filtering by difficulty.

Question Generator must not depend on UI.

---

# Read Mode

Display

Chinese

↓

User reads

↓

Tap Reveal

↓

Show

Pinyin

English

Vietnamese

↓

Next

No voice recognition in MVP.

---

# Listen Mode

Play audio

↓

Display four options

↓

User selects answer

↓

Validate

↓

Show result

↓

Next

Wrong options should be selected from the same topic whenever possible.

---

# Write Mode

Display

English

or

Vietnamese

↓

User enters Chinese

↓

Normalize input

↓

Validate

↓

Show answer

↓

Next

Ignore leading and trailing spaces.

Chinese comparison is exact.

---

# Translate Mode

Display source language

↓

User enters translation

↓

Normalize

↓

Validate

↓

Show correct translation

↓

Next

Supported directions

Chinese → English

English → Chinese

Chinese → Vietnamese

Vietnamese → Chinese

---

# Summary

Display

Correct

Wrong

Accuracy

Duration

Score

Buttons

Retry

Home

Review Mistakes

---

# Progress

After session completion

Save

Module

Topic

Practice Mode

Language Direction

Correct

Wrong

Score

Duration

Study Date

---

# Scoring

Correct

10 points

Wrong

0 point

Accuracy

Correct / Total × 100%

Maximum Score

100

---

# Validation Rules

English

Case insensitive

Chinese

Exact match

Vietnamese

Trim spaces

Ignore duplicate spaces

---

# Audio

One AudioManager

One MediaPlayer

Release immediately after leaving screen.

---

# Performance

Generate questions once.

Reuse Practice Session.

Avoid duplicate queries.

Load audio on demand.

---

# Future Extension

Practice Engine must support

Flashcard

Speaking

OCR

Writing Stroke

AI Conversation

without changing existing architecture.
