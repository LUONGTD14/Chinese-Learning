---
description: workflow
---

# Learning Workflow

Version: 1.0

---

# Overview

The application provides a structured learning workflow.

Every learning module follows the same lifecycle.

Home

↓

Module

↓

Topic

↓

Lesson

↓

Practice

↓

Summary

↓

Progress

---

# Home Screen

Displays

- Pinyin
- Vocabulary
- Sentence
- Progress
- Settings

User selects one learning module.

---

# Module Workflow

Module

↓

Topic List

↓

Lesson List

↓

Lesson Detail

↓

Practice

↓

Summary

↓

Back

Every module shares the same workflow.

---

# Topic Workflow

Display

Topic Name

Topic Image

Progress

Word Count

Sentence Count

User selects one topic.

---

# Lesson List Workflow

Display

Chinese

Pinyin

English

Vietnamese

Audio Button

Search

Progress

User opens one lesson.

---

# Lesson Detail Workflow

Display

Chinese

↓

Display Pinyin

↓

Display English

↓

Display Vietnamese

↓

Play Audio

↓

Previous Lesson

↓

Next Lesson

↓

Start Practice

---

# Practice Workflow

Select Practice Mode

↓

Generate Questions

↓

Answer Questions

↓

Validate

↓

Next Question

↓

Finish

↓

Summary

---

# Supported Practice Modes

Read

Listen

Write

Translate

All modules support all modes.

---

# Read Mode

Display

Chinese

↓

User reads

↓

Reveal

↓

Pinyin

↓

Meaning

↓

Next

---

# Listen Mode

Play Audio

↓

Display Options

↓

User Selects

↓

Check

↓

Next

Wrong answers should come from the same topic whenever possible.

---

# Write Mode

Display

English

or

Vietnamese

↓

User types Chinese

↓

Validate

↓

Show Correct Answer

↓

Next

---

# Translate Mode

Display

Chinese

↓

User translates

↓

Validate

↓

Show Correct Answer

↓

Next

Supported directions

ZH → EN

EN → ZH

ZH → VI

VI → ZH

---

# Summary Workflow

Display

Correct

Wrong

Accuracy

Duration

Score

Buttons

Retry

Return Lesson

Return Home

---

# Progress Workflow

After every completed practice

↓

Save Score

↓

Save Duration

↓

Update Statistics

↓

Sync Firestore

---

# Audio Workflow

Open Lesson

↓

Load Audio URL

↓

Play

↓

Pause

↓

Stop

↓

Release

Only one audio instance is allowed.

---

# Search Workflow

User enters keyword

↓

Search Lesson

↓

Filter Result

↓

Open Lesson

Search supports

Chinese

Pinyin

English

Vietnamese

---

# Firebase Workflow

Fragment

↓

ViewModel

↓

Repository

↓

Firestore

↓

Mapper

↓

Domain Model

↓

ViewModel

↓

Fragment

---

# Error Workflow

Loading

↓

Success

or

↓

Network Error

↓

Retry

or

↓

Empty Result

---

# Exit Workflow

User leaves Practice

↓

Confirmation Dialog

↓

Continue

or

↓

Discard Session

↓

Back

---

# Progress Tracking

Track

Completed Lessons

Completed Vocabulary

Completed Sentences

Practice Sessions

Average Accuracy

Study Time

Last Study Date

---

# Performance Workflow

Load only required data.

Do not preload all audio.

Reuse RecyclerView adapters.

Avoid duplicate Firestore queries.

Cache frequently accessed topics.

---

# Future Workflow

Reserved for

- OCR
- Speech Recognition
- AI Conversation
- Flashcards
- Daily Challenge

These features must integrate with the existing workflow without changing the core learning flow.