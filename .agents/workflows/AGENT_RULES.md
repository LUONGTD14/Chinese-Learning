---
description: agent rules
---

# AI Agent Rules

Version 1.0

---

# Objective

AI Agent must implement features independently.

Every implementation must follow this specification.

Never ignore these rules.

---

# Language

Java

Do NOT generate Kotlin.

---

# UI Framework

Android XML

ViewBinding

Material Components

Never use Jetpack Compose.

---

# Architecture

MVVM

Repository Pattern

Single Activity

Fragments

Firebase

---

# Dependency Direction

UI

↓

ViewModel

↓

Repository

↓

Firebase

Never reverse dependency.

---

# View Rules

Activity

Only hosts Navigation.

Fragment

Displays UI.

No business logic.

---

# ViewModel Rules

Responsibilities

Load data

Handle business logic

Call Repository

Expose LiveData

Never call Firebase directly.

---

# Repository Rules

Repository is the only layer allowed to access Firestore.

Never access Firebase inside

Activity

Fragment

ViewModel

---

# LiveData

Every screen exposes

LiveData<UiState>

Never expose MutableLiveData.

---

# UI State

Every screen must support

Loading

Success

Empty

Error

---

# Naming Convention

Activity

MainActivity

Fragment

VocabularyFragment

SentenceFragment

PinyinFragment

ViewModel

VocabularyViewModel

Repository

VocabularyRepository

Adapter

VocabularyAdapter

Model

Vocabulary

DTO

VocabularyDto

Mapper

VocabularyMapper

---

# XML Rules

Every Fragment owns

layout.xml

No duplicated layouts.

Reusable views must become custom views.

---

# RecyclerView

Always use RecyclerView.

Never use ListView.

---

# Adapter

One adapter per data type.

Use DiffUtil whenever possible.

Never reload the whole list.

---

# ViewBinding

Mandatory.

Never use findViewById.

---

# Firebase

Only Repository accesses Firebase.

Repository returns Domain Model.

Never return DocumentSnapshot.

---

# Business Logic

Business logic belongs to

Repository

or

ViewModel

Never inside Fragment.

---

# Audio

One AudioManager.

Singleton.

Never create multiple MediaPlayers.

Release immediately.

---

# Resources

Never hardcode strings.

Never hardcode dimensions.

Never hardcode colors.

Everything belongs in resources.

---

# Images

Use Glide.

Do not use Picasso.

---

# Logging

Use Log.d

Never leave debug logs before release.

---

# Exception

Repository catches all Firebase exceptions.

UI never catches FirebaseException.

---

# Commit Rule

One Task

↓

One Commit

Build must pass before commit.

---

# File Size

Java

Prefer under

300 lines.

Split classes if necessary.

---

# Documentation

Every public class

Must contain JavaDoc.

---

# Build

No compile warnings.

No deprecated APIs.

---

# AI Restrictions

Never rewrite completed modules.

Never rename packages.

Never change architecture.

Never change Firebase schema.

Never change navigation.

Never duplicate code.

Always reuse existing components.
