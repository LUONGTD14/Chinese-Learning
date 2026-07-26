---
description: firestore seed
---

# Firestore Seed Data

Version: 1.0

---

# Overview

Seed data is used for

Development

Testing

UI Preview

Initial Production Data

Repository must work with this structure.

---

# Topics

Collection

topics

Example

{
    "id":"greeting",
    "type":"VOCABULARY",
    "nameZh":"问候",
    "nameEn":"Greeting",
    "nameVi":"Chào hỏi",
    "order":1,
    "enabled":true
}

---

{
    "id":"family",
    "type":"VOCABULARY",
    "nameZh":"家庭",
    "nameEn":"Family",
    "nameVi":"Gia đình",
    "order":2,
    "enabled":true
}

---

{
    "id":"food",
    "type":"VOCABULARY",
    "nameZh":"食物",
    "nameEn":"Food",
    "nameVi":"Đồ ăn",
    "order":3,
    "enabled":true
}

---

{
    "id":"travel",
    "type":"VOCABULARY",
    "nameZh":"旅行",
    "nameEn":"Travel",
    "nameVi":"Du lịch",
    "order":4,
    "enabled":true
}

---

# Pinyin

Collection

pinyins

Example

{
    "id":"ba4",
    "initial":"b",
    "final":"a",
    "tone":4,
    "pinyin":"bà",
    "hanzi":"爸",
    "english":"Father",
    "vietnamese":"Bố"
}

---

{
    "id":"ma1",
    "initial":"m",
    "final":"a",
    "tone":1,
    "pinyin":"mā",
    "hanzi":"妈",
    "english":"Mother",
    "vietnamese":"Mẹ"
}

---

# Vocabulary

Collection

vocabularies

Example

{
    "id":"apple",
    "topicId":"food",
    "hanzi":"苹果",
    "pinyin":"píng guǒ",
    "english":"Apple",
    "vietnamese":"Táo",
    "audioUrl":"audio/vocabulary/apple.mp3"
}

---

{
    "id":"water",
    "topicId":"food",
    "hanzi":"水",
    "pinyin":"shuǐ",
    "english":"Water",
    "vietnamese":"Nước",
    "audioUrl":"audio/vocabulary/water.mp3"
}

---

{
    "id":"father",
    "topicId":"family",
    "hanzi":"爸爸",
    "pinyin":"bà ba",
    "english":"Father",
    "vietnamese":"Bố"
}

---

# Sentence

Collection

sentences

Example

{
    "id":"hello",
    "topicId":"greeting",
    "hanzi":"你好",
    "pinyin":"nǐ hǎo",
    "english":"Hello",
    "vietnamese":"Xin chào"
}

---

{
    "id":"thank_you",
    "topicId":"greeting",
    "hanzi":"谢谢",
    "pinyin":"xiè xie",
    "english":"Thank you",
    "vietnamese":"Cảm ơn"
}

---

{
    "id":"where_is_hotel",
    "topicId":"travel",
    "hanzi":"酒店在哪里？",
    "pinyin":"jiǔ diàn zài nǎ lǐ",
    "english":"Where is the hotel?",
    "vietnamese":"Khách sạn ở đâu?"
}

---

# Progress

Collection

progress

Example

{
    "completedLesson":15,
    "completedPractice":28,
    "averageScore":92,
    "studyTime":3600
}

---

# Favorites

Collection

favorites

Example

{
    "module":"VOCABULARY",
    "lessonId":"apple"
}

---

# Audio Structure

audio/

    pinyin/

    vocabulary/

    sentence/

Examples

audio/pinyin/ba4.mp3

audio/vocabulary/apple.mp3

audio/sentence/hello.mp3

---

# Image Structure

images/

    topics/

    vocabulary/

Examples

images/topics/food.png

images/topics/family.png

images/vocabulary/apple.png

---

# Seed Quantity

Initial Version

Topics

10

Pinyin

23 Initials

24 Finals

16 Compound Finals

4 Tone Lessons

Vocabulary

500 Words

Sentence

300 Sentences

Audio

100%

Images

Optional

---

# Import Rules

Development

Import all seed data.

Production

Update only modified documents.

Never overwrite user progress.

---

# Future Seed

HSK1

HSK2

HSK3

HSK4

HSK5

HSK6

Business Chinese

Travel Chinese

Daily Conversation

Medical Chinese
