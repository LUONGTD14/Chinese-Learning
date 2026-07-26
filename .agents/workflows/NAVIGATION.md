---
description: navigation
---

# Navigation Specification

Version: 1.0

---

# Navigation Framework

The application uses:

- Navigation Component
- Single Activity
- Multiple Fragments

MainActivity only hosts NavHostFragment.

No Activity should contain business logic.

No Activity-to-Activity navigation.

---

# Navigation Architecture

MainActivity

↓

NavHostFragment

↓

Navigation Graph

↓

Fragments

↓

ViewModel

---

# Navigation Graph

Splash

↓

Home

├── Pinyin
│      ├── Topic List
│      ├── Lesson List
│      ├── Lesson Detail
│      └── Practice
│
├── Vocabulary
│      ├── Topic List
│      ├── Lesson List
│      ├── Lesson Detail
│      └── Practice
│
├── Sentence
│      ├── Topic List
│      ├── Lesson List
│      ├── Lesson Detail
│      └── Practice
│
├── Progress
│
└── Settings

---

# Navigation XML

navigation/

    nav_graph.xml

Every destination must be declared inside nav_graph.xml.

Never navigate using FragmentTransaction.

---

# Routes

SplashFragment

↓

HomeFragment

↓

TopicFragment

↓

LessonListFragment

↓

LessonDetailFragment

↓

PracticeFragment

↓

SummaryFragment

↓

ProgressFragment

↓

SettingsFragment

---

# Fragment Arguments

TopicFragment

module

LessonListFragment

module

topicId

LessonDetailFragment

module

lessonId

PracticeFragment

module

topicId

practiceMode

learningDirection

SummaryFragment

sessionId

---

# Module Types

PINYIN

VOCABULARY

SENTENCE

---

# Practice Modes

READ

LISTEN

WRITE

TRANSLATE

---

# Learning Directions

ZH_EN

EN_ZH

ZH_VI

VI_ZH

---

# Navigation Rules

Always use Safe Args (or a centralized Navigator if Safe Args is not enabled).

Never pass complex objects.

Pass only primitive values.

Example

lessonId

topicId

module

Reload data from Repository.

---

# Back Navigation

Summary

↓

Practice

↓

Lesson Detail

↓

Lesson List

↓

Topic

↓

Home

---

# Exit Practice

When user presses Back

↓

Display Confirmation Dialog

Continue

or

Discard Practice

Never lose progress without confirmation.

---

# Deep Link

Reserved for future versions.

Current MVP does not support Deep Links.

---

# Navigation Error

Invalid lessonId

↓

Show Error Screen

↓

Return Home

---

# Navigation Constants

Create NavigationConstants.java

Example

MODULE_PINYIN

MODULE_VOCABULARY

MODULE_SENTENCE

MODE_READ

MODE_LISTEN

MODE_WRITE

MODE_TRANSLATE

---

# State Restoration

Navigation restores Fragment.

ViewModel restores screen data.

Repository restores cached data.

---

# Future Navigation

Search

Favorite

Flashcard

OCR

Speech

Conversation

These modules must integrate without modifying existing navigation.