<!-- Generated from the live server. Changes made here are overwritten: open an issue instead. -->

# Tools

The full input schemas are in [tools.json](../tools.json).

## Overview

### Start here

| Tool | Effect |
| --- | --- |
| [`get_guide`](#get_guide) | Read-only |
| [`get_block_schema`](#get_block_schema) | Read-only |

### Courses

| Tool | Effect |
| --- | --- |
| [`list_courses`](#list_courses) | Read-only |
| [`get_course_form`](#get_course_form) | Read-only |
| [`create_course`](#create_course) | Adds |
| [`get_course`](#get_course) | Read-only |
| [`update_course`](#update_course) | Changes or deletes |
| [`get_landing_page`](#get_landing_page) | Read-only |
| [`update_landing_page`](#update_landing_page) | Changes or deletes |
| [`list_image_models`](#list_image_models) | Read-only |
| [`generate_course_image`](#generate_course_image) | Changes or deletes |
| [`submit_course_for_review`](#submit_course_for_review) | Adds |

### Modules and lessons

| Tool | Effect |
| --- | --- |
| [`list_modules`](#list_modules) | Read-only |
| [`create_module`](#create_module) | Adds |
| [`get_module`](#get_module) | Read-only |
| [`rename_module`](#rename_module) | Changes or deletes |
| [`set_module_published`](#set_module_published) | Changes or deletes |
| [`delete_module`](#delete_module) | Changes or deletes |
| [`add_section`](#add_section) | Adds |
| [`update_section`](#update_section) | Changes or deletes |
| [`delete_section`](#delete_section) | Changes or deletes |
| [`add_blocks`](#add_blocks) | Adds |
| [`update_block`](#update_block) | Changes or deletes |
| [`move_block`](#move_block) | Changes or deletes |
| [`delete_blocks`](#delete_blocks) | Changes or deletes |

### Media

| Tool | Effect |
| --- | --- |
| [`list_media`](#list_media) | Read-only |
| [`upload_media`](#upload_media) | Adds |
| [`upload_media_from_url`](#upload_media_from_url) | Adds |
| [`start_upload`](#start_upload) | Adds |
| [`finish_upload`](#finish_upload) | Adds |

### AI assistants

| Tool | Effect |
| --- | --- |
| [`list_ai_credentials`](#list_ai_credentials) | Read-only |
| [`get_assistant_options`](#get_assistant_options) | Read-only |
| [`list_assistants`](#list_assistants) | Read-only |
| [`get_assistant`](#get_assistant) | Read-only |
| [`create_assistant`](#create_assistant) | Adds |
| [`update_assistant`](#update_assistant) | Changes or deletes |
| [`set_assistant_active`](#set_assistant_active) | Changes or deletes |
| [`delete_assistant`](#delete_assistant) | Changes or deletes |
| [`list_my_classes`](#list_my_classes) | Read-only |
| [`list_class_lessons`](#list_class_lessons) | Read-only |
| [`link_assistant_to_class`](#link_assistant_to_class) | Adds |
| [`update_assistant_link`](#update_assistant_link) | Changes or deletes |
| [`unlink_assistant_from_class`](#unlink_assistant_from_class) | Changes or deletes |

### Programs

| Tool | Effect |
| --- | --- |
| [`list_programs`](#list_programs) | Read-only |
| [`get_program`](#get_program) | Read-only |
| [`create_program`](#create_program) | Adds |
| [`update_program`](#update_program) | Changes or deletes |
| [`set_program_courses`](#set_program_courses) | Changes or deletes |
| [`delete_program`](#delete_program) | Changes or deletes |

### Author profile

| Tool | Effect |
| --- | --- |
| [`get_author_profile`](#get_author_profile) | Read-only |
| [`update_author_profile`](#update_author_profile) | Changes or deletes |

## Details

### get_guide

How iClasser lessons are built, the writing rules, and the list of block types. Call once at the start.

**Effect:** Read-only

No inputs.

### get_block_schema

The exact JSON shape (JSON Schema + example + settings) of one or more block types. Call before writing a block type.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `types` | list of string | Yes |  |

### list_courses

Courses you can edit (as author, admin or workspace editor).

**Effect:** Read-only

No inputs.

### get_course_form

Fields of the new-course form and their allowed values: categories, levels, languages, workspaces you can create courses in, header colors. Call before create_course.

**Effect:** Read-only

No inputs.

### create_course

Create a new draft course (like the "New course" form) and return its details. It starts as a private draft with no modules; add them with create_module. Ask the teacher for the subject, language and level if unclear.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `title` | string | Yes |  |
| `description` | string |  | What students will learn and who it is for. Plain text. |
| `defaultLang` | string | Yes | Course language, e.g. "en-US" or "fa-AF". |
| `languages` | list of string |  | Extra translation languages (needs the multi-language role). |
| `category` | string |  | A category key from get_course_form, or a short custom name. |
| `level` | `"beginner"`, `"intermediate"`, `"advanced"` |  |  |
| `courseType` | `"standard"`, `"video"` |  | "standard" (default) or "video" (video lessons only). |
| `author` | string |  |  |
| `iconUrl` | string |  |  |
| `thumbnailUrl` | string |  | Banner image URL. |
| `heroColor` | `"night"`, `"midnight"`, `"indigo"`, `"plum"`, `"forest"`, `"teal"`, `"burgundy"` |  |  |
| `workspaceId` | string |  | Create it in this workspace (from get_course_form) instead of your own account. |

### get_course

A course's details (title, description, category, level, images, web address), its modules, its stage (draft, in_review, approved_hidden, live) and what is missing before review.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |

### update_course

Change a course's details. Send only the fields to change. Title and description are written in "locale" (default: the course language). Languages and course type are changed in the editor.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |
| `title` | string |  |  |
| `description` | string |  |  |
| `category` | string |  |  |
| `level` | `"beginner"`, `"intermediate"`, `"advanced"` |  |  |
| `author` | string |  |  |
| `iconUrl` | string |  |  |
| `thumbnailUrl` | string |  | Banner image URL. |
| `heroColor` | `"night"`, `"midnight"`, `"indigo"`, `"plum"`, `"forest"`, `"teal"`, `"burgundy"` |  |  |
| `slug` | string |  | Web address: /courses/&lt;slug>. |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `expectedVersion` | string |  | The "version" from get_course. |

### get_landing_page

The course page texts in one language: the author's message and the "How it works" steps, plus the header color.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |

### update_landing_page

Change the course page in one language: "authorMessage" (a personal note from the author(s), plain text, blank lines between paragraphs) and/or "howItWorks" (the full list of steps, replacing the current one) and/or "introVideo" (a short trailer shown at the top of the page, same in every language; null removes it). Header color: update_course heroColor. Free preview sections: update_section isPublic.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `authorMessage` | string |  |  |
| `howItWorks` | list of object |  |  |
| `introVideo` | object or null |  |  |

### list_image_models

Image models the teacher's own AI keys can use for generate_course_image.

**Effect:** Read-only

No inputs.

### generate_course_image

Make a course icon (1024×1024) or banner (1200×630) with AI on the teacher's own image key (same as "Generate with AI" in the editor), save it to the course's files and set it on the course (apply: false to only get the URL). Uses the teacher's AI credit: ask first. Alternatively make an image yourself and upload it with upload_media (courseId + purpose).

**Effect:** Changes or deletes. Reaches other services or the public

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |
| `kind` | `"icon"`, `"banner"` | Yes |  |
| `style` | `"minimalist"`, `"geometric"`, `"flat"`, `"rounded"`, `"line"`, `"bold"`, `"abstract"`, `"badge"`, `"monogram"`, `"gradient"`, `"isometric"`, `"sketch"`, `"pastel"`, `"corporate"`, `"playful"`, `"tech"` |  | Default "minimalist". |
| `symbol` | `"auto"`, `"book"`, `"book-bulb"`, `"cap"`, `"pencil"`, `"brain"`, `"owl"`, `"tree"`, `"bulb"`, `"certificate"`, `"steps"`, `"rocket"`, `"shield"`, `"atom"`, `"code"`, `"globe"`, `"compass"`, `"target"`, `"puzzle"`, `"hands"`, `"sunrise"` |  | Main symbol; default "auto". |
| `theme` | `"auto"`, `"abstract-shape"`, `"circle"`, `"pattern"`, `"letter"`, `"nature"`, `"animal"`, `"creative"`, `"health"`, `"business"`, `"finance"`, `"language"`, `"art"`, `"music"`, `"sports"`, `"cooking"`, `"technology"` |  | Color theme; default "auto". |
| `notes` | string |  | Extra wishes, e.g. "a green leaf, calm colors". |
| `model` | string |  | From list_image_models; default: the first that fits. |
| `apply` | boolean |  | Set it as the course icon/banner. Default true. |

### submit_course_for_review

Send a draft course to the iClasser team for review, like "Send for review" in the editor. Needs a title and at least one module. Only do this when the teacher asks; the team is notified by email.

**Effect:** Adds. Reaches other services or the public

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |

### list_modules

The modules (lessons) of a course, in order, with their section and block counts.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |

### create_module

Add a new module (lesson) to a course's curriculum, at "position" (0-based; default: the end). It starts empty and as a draft (hidden from students) unless published is true. Then fill it with add_section and add_blocks.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `courseId` | string | Yes |  |
| `title` | string | Yes | Lesson title in the course language. |
| `type` | `"module"`, `"video"` |  | "module" (default) or "video" (a video lesson). |
| `position` | integer |  |  |
| `published` | boolean |  | Show it to students right away. Default false (draft). |

### get_module

A module with its sections and every block (texts included), in one language. Pass "section" to read only one section of a long module.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `section` | integer |  |  |

### rename_module

Change the module (lesson) title in one language.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `title` | string | Yes |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### set_module_published

Show a module to students (published: true) or hide it as a draft (false).

**Effect:** Changes or deletes. Reaches other services or the public

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `published` | boolean | Yes |  |

### delete_module

Delete a whole module (lesson), or a table-of-contents heading, from its course for good: its sections, blocks, whiteboards and student progress. This cannot be undone. Only when the teacher asked to delete this module; prefer set_module_published (published: false) to hide it. Its uploaded files stay in the file manager.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `confirmTitle` | string | Yes | The module's exact title, as list_modules shows it. |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### add_section

Add a section (a collapsible part of the lesson) with a title and, optionally, its first blocks. Default position: the end.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `title` | string | Yes |  |
| `position` | integer |  |  |
| `isPublic` | boolean |  |  |
| `blocks` | list of object |  |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### update_section

Rename a section, or make it public (isPublic: true): a free preview anyone can open from the course page without enrolling. false hides it again.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `section` | integer | Yes |  |
| `title` | string |  |  |
| `isPublic` | boolean |  |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### delete_section

Delete a whole section and all its blocks. Only when the teacher asked for it.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `section` | integer | Yes |  |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### add_blocks

Insert one or more blocks into a section, at "position" (block index; default: the end). Returns the new blocks as stored and the section outline.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `section` | integer | Yes |  |
| `position` | integer |  |  |
| `blocks` | list of object | Yes |  |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### update_block

Replace one block with a new version of it (same or different type). Send the complete block: fields you leave out are removed.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `section` | integer | Yes |  |
| `index` | integer | Yes |  |
| `block` | object | Yes | A block in the shape get_block_schema(type) gives. |
| `locale` | string |  | Language to read/write, e.g. "en-US". Defaults to the module's default language. |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### move_block

Move a block to another position, in the same section or another one. "toIndex" is its index after the move.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `section` | integer | Yes |  |
| `index` | integer | Yes |  |
| `toSection` | integer |  |  |
| `toIndex` | integer | Yes |  |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### delete_blocks

Delete blocks from a section by index. Ask the teacher before deleting content they wrote.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string | Yes |  |
| `section` | integer | Yes |  |
| `indexes` | list of integer | Yes |  |
| `expectedVersion` | string |  | The "version" from your last read or write of this module. The change is refused if the module changed since. |

### list_media

Images, audio, video and Lottie files already in the teacher's file manager, newest first, with their URLs. Filter by moduleId or courseId (default: files you uploaded), kind and a search query.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string |  |  |
| `courseId` | string |  |  |
| `kind` | `"image"`, `"audio"`, `"video"`, `"lottie"` |  |  |
| `query` | string |  | Words in the file name, description or a tag. |
| `limit` | integer |  |  |

### upload_media

Upload a file of up to 3 MB sent as base64 (an image you made, a short audio clip, a Lottie .json) into the module's folder of the teacher's file manager. Returns its https URL for a block. The type is read from the bytes: PNG, JPEG, GIF, WebP, MP3, WAV, OGG, M4A, MP4, WebM, MOV or Lottie JSON.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string |  | Lesson media: the module the file is for. |
| `courseId` | string |  | Course icon or banner: the course (with purpose). |
| `purpose` | `"course_icon"`, `"course_banner"` |  | With courseId: "course_icon" (square) or "course_banner" (wide, about 16:9). Then set it with update_course. |
| `data` | string | Yes | The file as base64 (a data: URL prefix is allowed). |
| `name` | string |  | Short file name for the file manager, e.g. "Leaf cell diagram". |
| `description` | string |  |  |
| `tags` | list of string |  |  |

### upload_media_from_url

Copy a public https file (up to 200 MB) into the module's folder of the teacher's file manager, so the lesson does not depend on the original site. Returns the new https URL.

**Effect:** Adds. Reaches other services or the public

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string |  | Lesson media: the module the file is for. |
| `courseId` | string |  | Course icon or banner: the course (with purpose). |
| `purpose` | `"course_icon"`, `"course_banner"` |  | With courseId: "course_icon" (square) or "course_banner" (wide, about 16:9). Then set it with update_course. |
| `url` | string | Yes |  |
| `name` | string |  | Short file name for the file manager, e.g. "Leaf cell diagram". |
| `description` | string |  |  |
| `tags` | list of string |  |  |

### start_upload

Start uploading a big file (video up to 4 GB, audio, images) from your computer. Returns a signed form and a ready curl command: post the file with it (within 30 minutes), then call finish_upload with the uploadId.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `moduleId` | string |  | Lesson media: the module the file is for. |
| `courseId` | string |  | Course icon or banner: the course (with purpose). |
| `purpose` | `"course_icon"`, `"course_banner"` |  | With courseId: "course_icon" (square) or "course_banner" (wide, about 16:9). Then set it with update_course. |
| `contentType` | `"image/png"`, `"image/jpeg"`, `"image/gif"`, `"image/webp"`, `"audio/mpeg"`, `"audio/wav"`, `"audio/ogg"`, `"audio/mp4"`, `"video/mp4"`, `"video/webm"`, `"video/quicktime"`, `"application/json"` | Yes |  |
| `sizeBytes` | integer | Yes | Exact file size in bytes. |
| `name` | string |  | Short file name for the file manager, e.g. "Leaf cell diagram". |
| `description` | string |  |  |
| `tags` | list of string |  |  |

### finish_upload

Finish an upload started with start_upload, after the file was posted. Checks the file and returns its https URL.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `uploadId` | string | Yes |  |

### list_ai_credentials

The teacher's saved AI keys as id, name and provider only (the keys themselves are never shown). Assistants can only run on these. Never ask the teacher to paste a key into the chat: they add keys in the web app (Dashboard → Assistants).

**Effect:** Read-only

No inputs.

### get_assistant_options

Providers and models for an assistant's model, voice input and voice output, each with the teacher's keys for it. Only providers with "available": true can be used.

**Effect:** Read-only

No inputs.

### list_assistants

The teacher's own AI assistants with their model, on/off state and how many classes use them.

**Effect:** Read-only

No inputs.

### get_assistant

One of the teacher's assistants: its instructions (system prompt), what it runs on, and the classes it is added to (with linkIds).

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `assistantId` | string | Yes |  |

### create_assistant

Make a new AI assistant on one of the teacher's own saved keys (credentialId from list_ai_credentials; it must be for providerId). For voice, set inputMode/outputMode "voice" and give input/output steps, each on the teacher's own key. It is not shown to students until added to a class.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `name` | string | Yes |  |
| `icon` | string |  | An emoji. |
| `systemPrompt` | string | Yes |  |
| `kind` | `"chat"`, `"teacher"` |  | "chat" (default): answers questions. "teacher": teaches a lesson from a script the teacher approves in the web app. |
| `providerId` | string | Yes |  |
| `modelId` | string | Yes |  |
| `credentialId` | string | Yes |  |
| `inputMode` | `"chat"`, `"voice"` |  |  |
| `outputMode` | `"chat"`, `"voice"` |  |  |
| `input` | object or null |  | Voice input (speech to text), when inputMode is "voice". |
| `output` | object or null |  | Voice output (text to speech), when outputMode is "voice". |

### update_assistant

Change one of the teacher's assistants. Send only the fields to change. Every step it runs on must still use the teacher's own active key. Changes reach students in every class it is in.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `assistantId` | string | Yes |  |
| `name` | string |  |  |
| `icon` | string |  | An emoji. |
| `systemPrompt` | string |  | Its instructions: who it is, what it helps with, how it answers, what it must not do. |
| `kind` | `"chat"`, `"teacher"` |  | "chat" (default): answers questions. "teacher": teaches a lesson from a script the teacher approves in the web app. |
| `providerId` | string |  | From get_assistant_options "brain". |
| `modelId` | string |  |  |
| `credentialId` | string |  | One of the teacher's own keys for providerId, from list_ai_credentials. |
| `inputMode` | `"chat"`, `"voice"` |  |  |
| `outputMode` | `"chat"`, `"voice"` |  |  |
| `input` | object or null |  | Voice input (speech to text), when inputMode is "voice". |
| `output` | object or null |  | Voice output (text to speech), when outputMode is "voice". |

### set_assistant_active

Turn an assistant off (active: false: hidden from students in every class, nothing deleted) or on again.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `assistantId` | string | Yes |  |
| `active` | boolean | Yes |  |

### delete_assistant

Delete an assistant for good, with its skills and lesson scripts. Refused while it is in any class. Only when the teacher asked; prefer set_assistant_active to turn it off.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `assistantId` | string | Yes |  |
| `confirmName` | string | Yes | The assistant's exact name, as get_assistant shows it. |

### list_my_classes

Classes the teacher owns, teaches or runs, for adding assistants.

**Effect:** Read-only

No inputs.

### list_class_lessons

A class's courses and their lessons (moduleIds), to choose where an assistant shows.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `classCode` | string | Yes |  |

### link_assistant_to_class

Add one of the teacher's assistants to a class they run. scope: everywhere in the class (default), some of its courses, or only some lessons (moduleIds from list_class_lessons). Students see it right away if the assistant is on.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `assistantId` | string | Yes |  |
| `classCode` | string | Yes |  |
| `scope` | object or null |  | Where students see it: "all" the class, some "courses" (courseIds) or some lessons, "modules" (moduleIds), from list_class_lessons. |
| `chatLimit` | integer |  | Messages per student per day; 0 = no limit. |
| `voiceMinuteLimit` | integer |  | Voice minutes per student per day; 0 = no limit. |
| `startDate` | string or null |  | ISO date it starts showing; null = now. |
| `endDate` | string or null |  | ISO date it stops showing; null = no end. |

### update_assistant_link

Change an assistant's place in a class (linkId from get_assistant): turn it on/off there, its courses or lessons, daily limits or dates. Send only what changes.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `linkId` | string | Yes |  |
| `active` | boolean |  | false hides it in this class only. |
| `scope` | object or null |  | Where students see it: "all" the class, some "courses" (courseIds) or some lessons, "modules" (moduleIds), from list_class_lessons. |
| `chatLimit` | integer |  | Messages per student per day; 0 = no limit. |
| `voiceMinuteLimit` | integer |  | Voice minutes per student per day; 0 = no limit. |
| `startDate` | string or null |  | ISO date it starts showing; null = now. |
| `endDate` | string or null |  | ISO date it stops showing; null = no end. |

### unlink_assistant_from_class

Remove an assistant from a class (linkId from get_assistant). The assistant itself stays.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `linkId` | string | Yes |  |

### list_programs

Programs (ordered groups of courses) the teacher can edit, and the workspaces they can make programs in.

**Effect:** Read-only

No inputs.

### get_program

A program's details, its courses in order, and the courses that can be added to it.

**Effect:** Read-only

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `programId` | string | Yes |  |

### create_program

Make a new program. It starts hidden and empty: add courses with set_program_courses, details with update_program.

**Effect:** Adds

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `title` | string | Yes |  |
| `defaultLang` | string |  | Program language, default "en-US". |
| `workspaceId` | string |  | Make it in this workspace (from list_programs) instead of the personal account. |

### update_program

Change a program's details. Send only the fields to change. published: true shows it publicly (once it has a public course): only when the teacher asks.

**Effect:** Changes or deletes. Reaches other services or the public

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `programId` | string | Yes |  |
| `title` | string |  |  |
| `description` | string |  | Plain text. |
| `defaultLang` | string |  |  |
| `slug` | string |  | Web address: /programs/&lt;slug>. Empty: made from the title. |
| `iconUrl` | `""` or string |  |  |
| `thumbnailUrl` | `""` or string |  | Banner image URL. |
| `introVideo` | object or null |  | Uploaded video shown at the top of the page; null removes it. |
| `published` | boolean |  |  |
| `presentedBy` | object |  |  |
| `expectedVersion` | string |  | The "version" from get_program. |

### set_program_courses

Set the program's courses, in order (the full list: courses left out are removed from the program, not deleted). Only courses the teacher can edit can be added. listedIndividually: false hides a course from course listings while this program shows it.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `programId` | string | Yes |  |
| `courses` | list of object | Yes |  |
| `expectedVersion` | string |  | The "version" from get_program. |

### delete_program

Delete a program (its courses stay). Refused while a class teaches it. Only when the teacher asked.

**Effect:** Changes or deletes

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `programId` | string | Yes |  |
| `confirmTitle` | string | Yes | The program's exact title. |

### get_author_profile

The teacher's own public author profile (headline, bio, location, social links) shown on their courses.

**Effect:** Read-only

No inputs.

### update_author_profile

Change the teacher's own public author profile. Send only the fields to change; socialLinks replaces the whole list. Name and picture are changed in the web app. Public: write only what the teacher wants shown.

**Effect:** Changes or deletes. Reaches other services or the public

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `headline` | string |  | One line, e.g. "Biology teacher in Kabul". |
| `bio` | string |  | Plain text; blank lines between paragraphs. |
| `location` | string |  |  |
| `socialLinks` | list of object |  |  |
