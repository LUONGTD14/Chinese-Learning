---
description: screen spec
---

# Screen Specification

Version: 1.0

---

# Overview

Every screen follows the same lifecycle.

Fragment Created

↓

Initialize ViewBinding

↓

Initialize ViewModel

↓

Initialize RecyclerView

↓

Register Click Events

↓

Observe LiveData

↓

Load Data

↓

Render UI

↓

Release Resources

---

# Splash Screen

Fragment

SplashFragment

Purpose

Initialize application.

Check Firebase.

Navigate to Home.

Layout

Image Logo

Application Name

Loading ProgressBar

No user interaction.

---

# Home Screen

Fragment

HomeFragment

Purpose

Entry screen.

Layout

MaterialToolbar

SearchView

RecyclerView (Learning Modules)

Recent Progress Card

Settings Button

Displayed Modules

Pinyin

Vocabulary

Sentence

Progress

Settings

Actions

Tap Module

↓

Open Topic Screen

Tap Search

↓

Open Search

Tap Progress

↓

Open Progress

---

# Topic Screen

Fragment

TopicFragment

Arguments

module

Layout

Toolbar

SearchView

RecyclerView

Topic Card

Topic Card

Image

Name

Description

Lesson Count

Progress

Actions

Tap Topic

↓

Lesson List

---

# Lesson List Screen

Fragment

LessonListFragment

Arguments

module

topicId

Layout

Toolbar

RecyclerView

Search

Lesson Card

Lesson Card

Chinese

Pinyin

English

Vietnamese

Favorite

Audio

Progress

Actions

Tap Lesson

↓

Lesson Detail

Tap Favorite

↓

Save Favorite

Tap Audio

↓

Play Audio

---

# Lesson Detail Screen

Fragment

LessonDetailFragment

Arguments

lessonId

module

Layout

Toolbar

Chinese Text

Pinyin

English

Vietnamese

Example Sentence

Audio Button

Previous Button

Next Button

Practice Button

Actions

Play Audio

Previous Lesson

Next Lesson

Start Practice

---

# Practice Screen

Fragment

PracticeFragment

Arguments

module

topicId

mode

direction

Layout

Toolbar

ProgressBar

Question Counter

Question Card

Answer Area

Next Button

Exit Button

Question Types

Read

Listen

Write

Translate

Actions

Submit Answer

↓

Validate

↓

Show Result

↓

Next Question

---

# Summary Screen

Fragment

SummaryFragment

Layout

Toolbar

Score Card

Accuracy

Duration

Wrong Answers

Buttons

Retry

Review

Home

Actions

Retry

↓

Restart Practice

Home

↓

Home Screen

---

# Progress Screen

Fragment

ProgressFragment

Layout

Toolbar

Statistic Cards

History RecyclerView

Information

Lessons Completed

Practice Count

Average Score

Study Time

Recent Sessions

Actions

Open History

Future

Charts

Achievements

---

# Settings Screen

Fragment

SettingsFragment

Layout

Toolbar

RecyclerView

Options

Dark Theme

Language

Privacy Policy

Terms

About

Version

Actions

Toggle Theme

Select Language

Open About

---

# Search Screen

Fragment

SearchFragment

Layout

Toolbar

SearchView

RecyclerView

Search Scope

Chinese

Pinyin

English

Vietnamese

Actions

Input Keyword

↓

Filter Results

↓

Open Lesson

---

# Favorite Screen

Fragment

FavoriteFragment

Layout

Toolbar

RecyclerView

Favorite Lesson Card

Actions

Open Lesson

Remove Favorite

---

# Loading State

Every Fragment supports

ProgressBar

Loading Message

Disable Click

---

# Empty State

Every Fragment supports

Illustration

Message

Retry Button

---

# Error State

Every Fragment supports

Error Icon

Description

Retry Button

---

# Common Toolbar

Every screen uses MaterialToolbar.

Contains

Back Button

Title

Optional Search

Optional Menu

---

# Screen Rules

One Fragment

↓

One XML Layout

One ViewModel

One Adapter (if RecyclerView exists)

Never mix multiple responsibilities in one Fragment.
