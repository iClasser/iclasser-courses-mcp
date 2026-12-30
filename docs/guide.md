<!-- Generated from the live server. Changes made here are overwritten: open an issue instead. -->

# Guide for AI apps

What the server tells every app that connects.

## Instructions

> iClasser course editor. Start with get_guide once per session; it explains how lessons are built and lists every block type.
>
> New course: get_course_form → create_course → icon and banner (generate_course_image, or upload_media with courseId + purpose) → update_course → update_landing_page (author message, How it works) → create_module for each lesson → fill it (add_section, add_blocks) → get_course to check → submit_course_for_review when the teacher asks.
>
> Typical flow: list_courses → list_modules → get_module → get_block_schema for each block type you will write → add_blocks / update_block / delete_blocks / move_block / add_section.
>
> Images, audio, video and Lottie files: upload them with upload_media (base64), upload_media_from_url or start_upload + finish_upload (big files), or reuse one from list_media, then put the returned URL in the block.
>
> Write in the module's language. Pass the "version" from your last read or write as expectedVersion so you never overwrite the teacher's newer work.
>
> AI assistants: list_ai_credentials and get_assistant_options → create_assistant → link_assistant_to_class (whole class, some courses or single lessons via list_class_lessons). Every model and voice step runs on one of the teacher's own saved keys, named by credentialId. Never ask for, accept or repeat an API key: keys are added only in the web app.
>
> Programs (groups of courses): list_programs → create_program / update_program → set_program_courses. Author profile: get_author_profile → update_author_profile.

## How lessons work

- A course has modules (lessons). A module has sections, shown as collapsible parts of the lesson. A section has blocks, shown top to bottom.
- Sections and blocks are addressed by their 0-based index, as get_module shows them. Indexes change after inserts, deletes and moves; use the indexes a write returns.
- Each block has a "type" and its own fields. Get the exact shape with get_block_schema(type) before writing a type you have not written yet in this session.
- Text is stored per language. Tools read and write the module's default language unless you pass "locale" (one of the module's locales). Writing one language leaves the other languages' text as it is.
- update_block replaces the whole block: send every field you want to keep (start from the block get_module returned). Words in other languages are kept when the block keeps the same shape.

## Writing rules

- Write in the course's language and level. Persian/Dari/Pashto text stays right-to-left text; do not mix in English unless asked.
- Paragraph, Blockquote, list items, grid texts and table cells take simple inline HTML (&lt;strong>, &lt;em>, &lt;u>, &lt;sub>, &lt;sup>, &lt;code>, &lt;br>, &lt;a href="https://…">). Other text fields are plain text. Scripts, styles, iframes and other tags are removed.
- Formulas: $LaTeX$ inline in Paragraph text and in quiz questions/choices; MathItem for displayed formulas. In JSON, write every backslash twice.
- Prefer one idea per Paragraph and a ParaHeading before each new part. Mix in interactive blocks (MultiChoiceQuestions, FlashCards, MatchingPairs, QuestionAnswer, grid) after the text they practise.
- Images, audio, video and Lottie animations need an https URL. Upload the file first and use the URL it returns: upload_media for files up to 3 MB sent as base64 (e.g. an image you generated), upload_media_from_url for a public https file, or start_upload → post the file with the curl command it returns → finish_upload for big files such as videos. list_media finds files already in the teacher's file manager. Uploads are saved in the module's folder of the teacher's file manager. Only use media the teacher may use; do not invent URLs.
- Changes are saved immediately and are visible to learners of a published course. Ask before deleting a module, sections or many blocks. If the teacher has the module open in the editor, they should reload it after your changes, and saving an older copy there would be refused or overwrite yours.
