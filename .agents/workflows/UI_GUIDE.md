---
description: ui guide
---

# UI Guide

Version: 1.0

---

# Design Principles

Simple

Modern

Readable

Fast

Reusable

Material Design

---

# Technology

Java

XML Layout

ViewBinding

Material Components

RecyclerView

Navigation Component

---

# Theme

Material Design 3

Support

Light Theme

Dark Theme

Dynamic Color (future)

---

# Main Screens

Splash

Home

Topic List

Lesson List

Lesson Detail

Practice

Summary

Progress

Settings

---

# Home Screen

Display

Application Logo

Application Name

Search

Learning Modules

Recent Progress

Settings

Modules

- Pinyin
- Vocabulary
- Sentence

---

# Topic Screen

Display

Topic Image

Topic Name

Lesson Count

Completion Progress

Search

Sort

RecyclerView

---

# Lesson List

Display

Chinese

Pinyin

English

Vietnamese

Favorite

Audio Button

Progress

RecyclerView

---

# Lesson Detail

Display

Chinese

Pinyin

English

Vietnamese

Example Sentence

Audio Button

Previous

Next

Start Practice

---

# Practice Screen

Toolbar

↓

Progress Bar

↓

Question Counter

↓

Question Area

↓

Answer Area

↓

Action Button

↓

Bottom Navigation

---

# Summary Screen

Display

Correct

Wrong

Accuracy

Duration

Score

Buttons

Retry

Review

Home

---

# Progress Screen

Display

Completed Lessons

Completed Practice

Average Score

Study Time

Recent History

Charts (future)

---

# Settings Screen

Display

Dark Mode

Language

About

Privacy Policy

Version

---

# RecyclerView

Every list must use RecyclerView.

Never use ListView.

Use ListAdapter.

Use DiffUtil.

---

# Search

Real-time filtering.

Search supports

Chinese

Pinyin

English

Vietnamese

---

# Empty State

Display

Illustration

Title

Description

Retry Button

---

# Loading State

Display

ProgressBar

Loading Message

Disable interaction.

---

# Error State

Display

Error Icon

Message

Retry Button

---

# Dialog

MaterialAlertDialog

Confirmation

Exit Practice

Delete Favorite

Retry

---

# Card Components

ModuleCard

TopicCard

LessonCard

ProgressCard

HistoryCard

StatisticCard

All cards must be reusable.

---

# Buttons

Primary Button

Secondary Button

Text Button

Audio Button

Favorite Button

Back Button

Do not duplicate button styles.

---

# Toolbar

MaterialToolbar

Back Button

Screen Title

Optional Search

---

# Icons

Use Material Icons.

Avoid custom icons unless necessary.

---

# Images

Load using Glide.

Always provide

Placeholder

Error Image

---

# Audio

Audio Button

Play

Pause

Replay

Only one audio can play at a time.

---

# Layout

Use

ConstraintLayout

NestedScrollView

RecyclerView

LinearLayout (only when appropriate)

Avoid deeply nested layouts.

---

# Resources

Never hardcode

Strings

Colors

Dimensions

Drawables

Everything belongs in resources.

---

# Accessibility

Minimum touch target

48dp

Support TalkBack

Provide contentDescription

Readable text size

---

# Performance

Reuse RecyclerView Adapter.

Reuse ViewHolder.

Avoid overdraw.

Lazy load images.

Lazy load audio.

---

# UI States

Every screen must implement

Loading

Success

Empty

Error

No screen should display a blank page.

---

# Screen Lifecycle

Fragment Created

↓

Load Data

↓

Observe LiveData

↓

Update UI

↓

Release Resources

---

# Preview Assets

Design all layouts using sample data.

Do not hardcode production content into XML.

---

# Future UI

Support

Tablet

Landscape

Foldable

Multi-language

without redesigning the architecture.
