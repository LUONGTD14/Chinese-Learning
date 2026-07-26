---
description: component library
---

# Component Library

Version: 1.0

---

# Objective

All reusable UI and core components are defined here.

AI Agent must reuse existing components.

Never recreate an existing component.

---

# Base Components

BaseActivity

Responsibilities

Application entry.

Toolbar support.

Navigation support.

---

BaseFragment

Responsibilities

ViewBinding lifecycle.

Observe LiveData.

Handle loading.

Handle errors.

---

BaseViewModel

Responsibilities

Shared LiveData.

Loading state.

Error state.

Disposable resources.

---

BaseRepository

Responsibilities

Firestore access.

Error handling.

Result wrapper.

Logging.

---

# Result Wrapper

Result

Success

Error

Loading

Repository always returns Result<T>.

---

# Dialog Components

LoadingDialog

Purpose

Display loading indicator.

---

ErrorDialog

Purpose

Display application errors.

---

ConfirmDialog

Purpose

Confirmation.

Examples

Delete

Exit

Retry

---

ExitPracticeDialog

Purpose

Prevent accidental exit.

---

# Audio Components

AudioManager

Singleton.

Play

Pause

Resume

Stop

Release

Only one MediaPlayer instance.

---

AudioButton

Reusable playback button.

States

Play

Pause

Loading

---

# RecyclerView Components

BaseAdapter

BaseListAdapter

BaseViewHolder

BaseDiffCallback

Every Adapter extends these classes.

---

# Toolbar Components

CommonToolbar

Supports

Title

Back Button

Search

Action Menu

---

# Card Components

ModuleCard

Displays

Icon

Title

Description

---

TopicCard

Displays

Image

Topic Name

Progress

Lesson Count

---

LessonCard

Displays

Chinese

Pinyin

Translation

Favorite

Audio

---

ProgressCard

Displays

Score

Completion

Study Time

---

StatisticCard

Displays

Average Score

Lessons Completed

Practice Count

---

# Form Components

SearchBar

Uses

SearchView

Real-time search.

---

LanguageSelector

Displays

Chinese

English

Vietnamese

---

ModeSelector

Displays

Read

Listen

Write

Translate

---

DifficultySelector

Displays

Easy

Medium

Hard

---

# Practice Components

QuestionView

Displays

Question

Image

Audio

---

OptionView

Displays

Multiple Choice

Correct State

Wrong State

---

AnswerInputView

Input

Chinese

English

Vietnamese

---

SummaryView

Displays

Score

Accuracy

Duration

Retry Button

---

# Progress Components

HistoryItemView

Displays

Date

Score

Mode

---

StatisticsView

Displays

Chart (Future)

Summary

Completion

---

# Empty State

EmptyStateView

Displays

Illustration

Title

Message

Retry

---

# Error State

ErrorStateView

Displays

Error Icon

Description

Retry Button

---

# Loading State

LoadingView

Displays

ProgressBar

Loading Text

---

# Custom Views

ModuleCardView

TopicCardView

LessonCardView

ProgressCardView

StatisticCardView

AudioControlView

SearchHeaderView

Every custom view extends Material Components.

---

# Utility Components

ImageLoader

Wrapper for Glide.

---

DateFormatter

Format date/time.

---

AudioHelper

Audio utilities.

---

ValidationHelper

Validation methods.

---

PreferenceManager

SharedPreferences wrapper.

---

# Lifecycle Rules

Initialize components in onViewCreated().

Release resources in onDestroyView().

Release MediaPlayer in onStop() or onDestroy().

Never keep Fragment references inside singleton classes.

---

# Reuse Rules

Before creating a new component:

1. Search Component Library.
2. Search common.widget.
3. Search common.base.
4. Search common.utils.

If a similar component exists, extend it.

Do not duplicate UI or business logic.

---

# Future Components

OCRView

SpeechInputView

FlashCardView

ConversationView

StrokeAnimationView

These components are reserved for future versions and must not be implemented in MVP.