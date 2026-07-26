---
description: coding standard
---

# Java Coding Standard

Version 1.0

---

# Java Version

Java 17

If project compatibility requires

Java 11

Use Java 11.

---

# Package Structure

com.company.chineselearning

feature

data

domain

common

navigation

---

# Class Naming

Noun

VocabularyRepository

Verb

LoadVocabularyUseCase

Fragment

VocabularyFragment

Adapter

VocabularyAdapter

---

# Interface Naming

No prefix.

Example

Repository

AudioPlayer

Mapper

---

# Constant

public static final

UPPER_CASE

Example

MAX_QUESTION

DEFAULT_PAGE

---

# Variable

camelCase

Example

currentQuestion

selectedAnswer

audioUrl

---

# Method

camelCase

Example

loadVocabulary()

playAudio()

saveProgress()

---

# Boolean

Prefix

is

has

can

should

Example

isCompleted

hasAudio

canRetry

---

# XML Naming

fragment_vocabulary.xml

fragment_sentence.xml

item_vocabulary.xml

item_sentence.xml

dialog_result.xml

activity_main.xml

---

# Drawable Naming

ic_audio

ic_back

bg_card

bg_button

---

# Color Naming

colorPrimary

colorSecondary

colorError

Never use

red

green

blue

---

# Dimension Naming

spacing_small

spacing_medium

spacing_large

---

# String Naming

home_title

btn_next

btn_retry

practice_score

---

# RecyclerView

Always

LinearLayoutManager

Grid only if needed.

---

# Adapter

Use ListAdapter.

Use DiffUtil.

Avoid notifyDataSetChanged().

---

# Fragment

One responsibility.

Do not exceed

300 lines.

---

# ViewModel

Expose

LiveData

Keep MutableLiveData private.

Example

private MutableLiveData<List<Vocabulary>> data;

public LiveData<List<Vocabulary>> getData();

---

# Repository

Return

Result<T>

Never return null.

---

# Result Wrapper

Success

Failure

Loading

---

# Firebase Mapper

Firestore DTO

↓

Mapper

↓

Domain Model

Never expose DTO to UI.

---

# Null Safety

Always check

null

before use.

Avoid nested null checks.

---

# Thread

Firebase callbacks

↓

Repository

↓

Main Thread

UI updates only on Main Thread.

---

# Resources

Every text

↓

strings.xml

Every color

↓

colors.xml

Every size

↓

dimens.xml

---

# Material Components

MaterialToolbar

MaterialCardView

MaterialButton

TextInputLayout

TextInputEditText

RecyclerView

---

# Navigation

Fragment only.

Single Activity.

---

# Progress Dialog

Use ProgressBar.

Never use deprecated ProgressDialog.

---

# Search

Use SearchView.

Real-time filtering.

---

# Testing

Repository

ViewModel

Utility

Must be testable.

---

# Performance

Never query Firestore repeatedly.

Cache data inside Repository.

Reuse Adapters.

Reuse Audio Player.

---

# Accessibility

Minimum touch size

48dp

Support TalkBack.

Provide contentDescription.

---

# Code Review Checklist

✓ Build Success

✓ No Warning

✓ No Hardcoded String

✓ ViewBinding

✓ LiveData

✓ Repository

✓ MVVM

✓ JavaDoc

✓ Material Components

✓ Firebase only in Repository
