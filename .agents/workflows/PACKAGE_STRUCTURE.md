---
description: package structure
---

# Package Structure

Version: 1.0

---

# Objective

This document defines the package organization for the project.

Every new class must follow this structure.

Never create random packages.

Never duplicate package names.

---

# Root Package

com.company.chineselearning

---

# Package Tree

com.company.chineselearning

    application/

    common/

    data/

    domain/

    feature/

    navigation/

---

# application

Purpose

Application level initialization.

Contains

ChineseLearningApplication.java

AppConfig.java

---

# common

Shared components.

Structure

common/

    adapter/

    audio/

    base/

    callback/

    constants/

    dialog/

    enums/

    helper/

    listener/

    model/

    network/

    utils/

    validator/

    widget/

---

# common.adapter

Reusable RecyclerView adapters.

Examples

BaseAdapter

BaseListAdapter

BaseViewHolder

---

# common.audio

Reusable audio player.

Classes

AudioManager

AudioState

AudioCallback

---

# common.base

Base classes.

Classes

BaseActivity

BaseFragment

BaseViewModel

BaseRepository

BaseDialog

---

# common.callback

Interface callbacks.

Examples

OnItemClickListener

OnAudioClickListener

OnFavoriteClickListener

---

# common.constants

All application constants.

Classes

FirebaseConstants

NavigationConstants

PreferenceConstants

BundleConstants

PracticeConstants

---

# common.dialog

Reusable dialogs.

Examples

LoadingDialog

ConfirmDialog

ErrorDialog

ExitPracticeDialog

---

# common.enums

Application enums.

Examples

ModuleType

PracticeMode

LearningDirection

Difficulty

ResultStatus

---

# common.helper

Helper classes.

Examples

AudioHelper

DateHelper

PermissionHelper

FileHelper

---

# common.listener

Listeners.

Examples

AudioListener

PlayerListener

---

# common.model

Shared models.

Examples

UiState

Result

Resource

---

# common.utils

Utility classes.

Examples

StringUtils

TimeUtils

CollectionUtils

ValidationUtils

---

# common.validator

Validation.

Examples

ChineseValidator

PinyinValidator

TranslationValidator

---

# common.widget

Reusable custom views.

Examples

ModuleCardView

ProgressCardView

AudioButton

StatisticCardView

---

# data

Firebase implementation.

Structure

data/

    dto/

    firebase/

    mapper/

    repository/

---

# data.dto

Firestore DTO classes.

Examples

TopicDto

VocabularyDto

SentenceDto

PinyinDto

ProgressDto

FavoriteDto

---

# data.firebase

Firebase implementation.

Classes

FirestoreService

StorageService

FirebaseManager

---

# data.mapper

DTO → Domain Model.

Examples

VocabularyMapper

SentenceMapper

TopicMapper

---

# data.repository

Repository implementation.

Examples

TopicRepositoryImpl

VocabularyRepositoryImpl

SentenceRepositoryImpl

ProgressRepositoryImpl

---

# domain

Business models.

Structure

domain/

    model/

    repository/

---

# domain.model

Business objects.

Examples

Topic

Vocabulary

Sentence

Pinyin

Favorite

Progress

PracticeSession

Question

---

# domain.repository

Repository interfaces.

Examples

TopicRepository

VocabularyRepository

SentenceRepository

ProgressRepository

FavoriteRepository

---

# feature

Application features.

Every feature follows identical structure.

---

feature/

    home/

    pinyin/

    vocabulary/

    sentence/

    practice/

    progress/

    settings/

---

# Example Feature

feature/

    vocabulary/

        adapter/

        fragment/

        model/

        viewmodel/

---

adapter/

VocabularyAdapter

VocabularyDiffCallback

---

fragment/

VocabularyFragment

VocabularyDetailFragment

---

viewmodel/

VocabularyViewModel

---

model/

VocabularyUiState

VocabularyEvent

---

# navigation

Navigation Component.

Contains

NavigationManager

NavigationConstants

nav_graph.xml

---

# Resource Rules

Java class

↓

One responsibility

One package

No duplicated functionality

---

# Package Rules

Maximum nesting

4 levels

Avoid deeply nested packages.

---

# Naming Rules

Package names

lowercase

Class names

PascalCase

Method names

camelCase

Constants

UPPER_CASE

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

Fragment → DTO

ViewModel → Firebase

Adapter → Repository

---

# AI Agent Rules

Always search for an existing class before creating a new one.

If a reusable class exists, use it.

Never duplicate utilities.

Never duplicate adapters.

Never duplicate constants.

Always place new files inside the correct package.