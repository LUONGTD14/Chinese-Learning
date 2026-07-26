---
description: readme
---

# Chinese Learning

Version: 1.0.0

---

# Overview

Chinese Learning is an Android application designed to help users learn Chinese through structured lessons and interactive practice.

The application focuses on four fundamental language skills:

- Reading
- Listening
- Writing
- Translation

The application supports bilingual learning:

- Chinese ⇄ English
- Chinese ⇄ Vietnamese

This project is designed for AI-assisted development. Every implementation must follow the specifications in the `/docs` directory.

---

# Objectives

Build a simple, maintainable, and scalable Android learning application.

The first release focuses on learning content only.

No authentication.

No payment.

No social features.

No AI features.

---

# Technology Stack

Language

- Java

Android

- Android SDK
- AndroidX
- XML Layout
- ViewBinding
- Navigation Component
- RecyclerView
- Material Components

Architecture

- MVVM
- Repository Pattern
- Single Activity
- Multiple Fragments

Cloud

- Firebase Firestore
- Firebase Storage

Utilities

- Glide
- LiveData

---

# Main Learning Modules

## 1. Pinyin

Learn Chinese pronunciation.

Contents

- Initials
- Finals
- Compound Finals
- Tone Marks

Practice

- Read
- Listen
- Write
- Translate

---

## 2. Vocabulary

Learn vocabulary by topic.

Example Topics

- Greeting
- Family
- Food
- School
- Travel
- Shopping
- Restaurant
- Business

Each vocabulary contains

- Chinese
- Pinyin
- English
- Vietnamese
- Audio
- Example Sentence

Practice

- Read
- Listen
- Write
- Translate

---

## 3. Sentence

Learn common conversations.

Example Topics

- Greeting
- Restaurant
- Hotel
- Shopping
- Asking Directions
- Daily Conversation

Each sentence contains

- Chinese
- Pinyin
- English
- Vietnamese
- Audio

Practice

- Read
- Listen
- Write
- Translate

---

# Learning Directions

Chinese → English

English → Chinese

Chinese → Vietnamese

Vietnamese → Chinese

---

# Learning Workflow

Home

↓

Select Module

↓

Select Topic

↓

Select Lesson

↓

Study

↓

Practice

↓

Summary

↓

Save Progress

↓

Home

---

# Firebase

Firestore

Stores

- Topics
- Pinyin
- Vocabulary
- Sentence
- Progress

Firebase Storage

Stores

- Audio
- Images

---

# Project Structure

/docs

Contains all project specifications.

AI Agent must read every document before implementing any feature.

---

# Development Principles

- Keep the project simple.
- Follow MVVM.
- Repository is the only data source.
- No business logic inside Fragment.
- No duplicated code.
- Reuse components whenever possible.

---

# Build Requirements

Language

Java

Minimum SDK

26

Target SDK

Latest Stable

Build Tool

Gradle

---

# Documentation Order

AI Agent must read the documents in the following order:

1. README.md
2. PROJECT.md
3. ARCHITECTURE.md
4. DATABASE.md
5. FIREBASE.md
6. WORKFLOW.md
7. PRACTICE_ENGINE.md
8. NAVIGATION.md
9. UI_GUIDE.md
10. TASKS.md
11. AGENT_RULES.md
12. CODING_STANDARD.md

---

# Current Scope

Included

- Pinyin
- Vocabulary
- Sentence
- Practice
- Progress
- Firebase

Excluded

- Login
- OCR
- Speech Recognition
- AI Chat
- Leaderboard
- Payment
- Notification

---

Version

1.0 MVP