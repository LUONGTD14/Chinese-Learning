---
description: architecture
---

# Architecture Specification

Version: 1.0

---

# Overview

Chinese Learning follows a layered MVVM architecture.

The architecture is designed for:

- High maintainability
- High reusability
- Easy testing
- AI-assisted development

Business logic must be separated from UI.

---

# Technology

Language

Java

UI

XML Layout

ViewBinding

Navigation Component

Material Components

Architecture

MVVM

Repository Pattern

Cloud

Firebase Firestore

Firebase Storage

Image

Glide

Observable

LiveData

---

# Architecture Diagram

MainActivity

↓

Navigation Component

↓

Fragment

↓

ViewModel

↓

Repository

↓

Firebase

---

# Project Structure

app/

    common/

        adapter/

        audio/

        base/

        dialog/

        listener/

        utils/

        widget/

    data/

        dto/

        firebase/

        mapper/

        repository/

    domain/

        model/

    feature/

        home/

        pinyin/

        vocabulary/

        sentence/

        practice/

        progress/

        settings/

    navigation/

MainActivity.java

ChineseLearningApplication.java

---

# Layer Responsibilities

## Activity

Responsibilities

- Host Navigation
- Initialize application
- Handle global events

Must NOT

- Load Firestore
- Handle business logic

---

## Fragment

Responsibilities

- Display UI
- Handle user interaction
- Observe LiveData

Must NOT

- Query Firebase
- Handle business rules

---

## ViewModel

Responsibilities

- Receive UI events
- Load data
- Call Repository
- Update LiveData

Must NOT

- Access Firebase
- Know XML views

---

## Repository

Responsibilities

- Read Firestore
- Write Firestore
- Read Storage
- Cache data
- Convert DTO to Domain Model

Repository is the only layer allowed to communicate with Firebase.

---

## Firebase Layer

Responsibilities

- Firestore operations
- Storage operations

Never expose Firebase SDK objects to upper layers.

---

# Feature Structure

Example

feature/

    vocabulary/

        VocabularyFragment.java

        VocabularyViewModel.java

        VocabularyAdapter.java

        VocabularyUiState.java

        VocabularyEvent.java

        VocabularyRepository.java

        fragment_vocabulary.xml

---

# UI State

Every screen must support

Loading

Success

Empty

Error

Never return null to UI.

---

# LiveData

Expose only LiveData.

Example

private MutableLiveData<List<Vocabulary>> data;

public LiveData<List<Vocabulary>> getVocabulary();

Never expose MutableLiveData.

---

# Repository Pattern

Fragment

↓

ViewModel

↓

Repository

↓

Firebase

Repository hides implementation details.

---

# DTO Mapping

Firestore

↓

VocabularyDto

↓

VocabularyMapper

↓

Vocabulary

Never expose DTO outside Repository.

---

# Audio Architecture

Fragment

↓

AudioManager

↓

MediaPlayer

AudioManager must be Singleton.

Only one MediaPlayer instance.

---

# Navigation

Single Activity

Multiple Fragments

All navigation handled by Navigation Component.

Never start Activity directly.

---

# Adapter

RecyclerView

↓

ListAdapter

↓

DiffUtil

Avoid notifyDataSetChanged().

---

# Threading

Firebase Callback

↓

Repository

↓

ViewModel

↓

Main Thread

UI updates only occur on Main Thread.

---

# Error Handling

Repository returns

Result.Success

Result.Error

ViewModel converts Result to UiState.

Fragment observes UiState.

---

# Resource Management

Strings

strings.xml

Colors

colors.xml

Dimensions

dimens.xml

Styles

themes.xml

Never hardcode resources.

---

# Dependency Rules

Allowed

Fragment

↓

ViewModel

↓

Repository

↓

Firebase

Forbidden

Fragment → Firebase

Fragment → Firestore

ViewModel → Firebase

Adapter → Repository

---

# Performance

Reuse Adapter.

Reuse AudioManager.

Cache frequently used data.

Avoid duplicate Firestore queries.

Lazy load large lists.

---

# Testing

Repository must be independently testable.

ViewModel must not depend on Android Views.

Utility classes must be stateless.

---

# Future Extensions

The architecture should support:

- OCR
- Speech Recognition
- AI Conversation
- Offline Room Cache
- Daily Challenge

without major refactoring.