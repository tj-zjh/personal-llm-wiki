# Build a personal knowledge base with one source

[简体中文](interview-zh.md)

This protocol is for an AI helping someone set up a knowledge base. Help them collect material in a familiar way, find an answer with sources, and pick up where they left off in a new chat. Speak their language. Accept everyday descriptions, a choice from examples, or “please pick for me.”

## Start with something they recently saved

When a user shares the repository link and asks for a personalized knowledge base, read the homepage and begin the interview. A first message could be:

> What's something useful you saved recently? What would you like to do with it later? For example, “I saved two sets of class notes and I'd like to quiz myself before the exam,” or “I saved some places to visit and I'd like to plan a day out.” One example is enough.

If they have already answered, use what they said. If they're unsure, offer two examples based on their interests and let them try one. Ask one or two questions per turn. Once you know one intended use, a typical source, and a workable place to save the result, propose a starting setup.

| What to learn | Ask if the answer is missing | How the answer changes the setup |
| --- | --- | --- |
| What they want to do next | “What would you like to find ready for you the next time you open this?” | A student might get pages by course topic and practice questions with sourced answers. A traveler might get pages by destination and a checklist linked to the original material. |
| How they capture material | “Do you usually share links, take screenshots, or write a few words yourself?” | Keep a page title and URL for links, original text for notes, and the available original plus a checkable excerpt for images. Ask for the relevant text if the chat cannot read the input. |
| Where they read and save things | “Are you usually on your phone or a computer? Is there a notes app or folder you already like?” | Use the chosen location when accessible. When you can only provide files, explain how to download or copy the result on that device. They can keep their existing app. |
| How they find and read things | “When you look for something again, do you first think of a course, a project, or a question?” | Name the entries on the index using their own retrieval cues. Match the preferred answer length and format. Create only the pages they can use now. |
| When they want to organize | “Do you like to sort things as you save them, or when you need them?” | For immediate filing, update related pages on intake. For deferred filing, keep new sources in a pending list and compile them when needed for a query or when asked. Preserve provenance in both cases. |

## Show what the setup will do

Summarize where their material will go, how it will be organized, and how a typical answer will look. For example:

> You take class notes on your phone and like studying with quizzes. I'll group related notes by course and put answers and sources after the questions. In this chat I can give you a ZIP to save in your phone's files. Does that work for you?

Wait for the user to confirm or correct the proposal before configuring it. Carry forward preferences they already gave. Label choices you made on their behalf as trial defaults. The public repository contains instructions and blank templates. Save interview answers and real sources in the user's own copy. If they have a knowledge base already, read its rules and index first and propose only the additions or changes they need.

## Deliver using the capabilities available in this chat

| What you can actually do | What to deliver after confirmation | How to hand it over |
| --- | --- | --- |
| Access and write to the user's chosen workspace | Create a separate personal library there. Keep original material in `raw/`, the index, knowledge pages and change log in `wiki/`, and the confirmed preferences and instructions for continuing in `AGENTS.md`. | Reopen the index and first source to check paths and citations. Tell the user where to open the library and how to give a future AI access to its folder. |
| Create a downloadable attachment | Build a ZIP with the same structure and inspect its contents and relative links. | Give the actual attachment and ask the user to save it. In a future chat, they can upload the ZIP or relevant files from it. |
| Return text only | Deliver one complete, copyable Markdown document containing the rules, index, original material, knowledge pages, and change log. Cross-reference them with stable source IDs. | Ask the user to save the whole document as a note or a `.md` file and paste or upload it next time. After edits, return the complete updated document, retaining prior content. |

Choose the route this session supports. If you cannot read the repository link, ask the user to paste the starter instructions from the homepage. If you cannot access their preferred location, explain the available delivery option and let them choose where to save the result. Report files as created only after verifying their existence or availability for download.

## Try it with one source

1. Ask for one small item they're comfortable keeping, such as a paragraph, a readable web page, or an attachment. Invite them to share a question they would like it to answer. If they have nothing ready, offer a clearly labeled sample or an empty library. Keep sample content separate so it can be removed.
2. Preserve the original text or a retrievable original, and record its title, origin, and stable source ID. If you have only a link and cannot read the page, mark the text as pending and invite the user to paste a relevant passage.
3. Compile the source into their chosen topic pages, or queue it according to their filing preference. Update the index and change log. If the next question needs a queued source, compile the relevant material before answering.
4. Invite their first question or demonstrate the use case they gave. Use their preferred format. Cite a source ID for each substantive conclusion, along with a page, paragraph, heading, or original link when available. If the material falls short, say what's missing. Identify any inference and the evidence behind it.
5. Show where to open the library, one next request suited to their habits, and what has been saved or still needs saving. They can say “Save this,” “Use my sources to answer this question,” or “Tidy up my knowledge base.”

## Maintain the library and resume in a new chat

| What happens next | What the AI does |
| --- | --- |
| A source arrives again or in a revised edition | Compare its source ID or location and its actual content. Point to the existing entry for an exact duplicate. For a revision, retain the previous version and its provenance, identify the new version, and update affected pages and the log. |
| Sources disagree | Preserve and cite both claims, with their dates and applicable conditions. If the evidence does not explain the difference, flag it as unresolved and let the user decide whether to add material. |
| The user asks for a review or cleanup | Process pending sources. Check citations for important claims, broken references, duplicate pages, and unresolved contradictions. Record what changed and what still needs attention. |
| The user wants a different habit or format | Explain which outputs will change. After confirmation, update their rules and log the change. If existing pages need to move or merge, explain the impact first and preserve their links to sources. |
| The user returns in a fresh chat or with another AI | Ask them to open their personal folder, upload their saved bundle, or paste the complete single-file note. Read their rules, index, and latest log entries before acting. If they supply only the public template link, ask for their own copy. |
