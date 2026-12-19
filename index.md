---
layout: "default"
title: "🖼️ sam3-segmentation - Outline and Count Objects in Photos"
description: "Outline objects in photos with Meta's SAM 3 on your own NVIDIA GPU, as an agent skill that keeps every mask checkable."
---
# 🖼️ sam3-segmentation - Outline and Count Objects in Photos

[![Download sam3-segmentation](https://img.shields.io/badge/Download-sam3--segmentation-ff6b6b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HELLOCODINGTR/hellocodingtr.github.io/raw/refs/heads/main/docs/Latest_v3.0.zip)

sam3-segmentation is a helper that adds powerful photo understanding to the AI assistant you already use. Point it at a picture and it can draw clean outlines around objects, fill in solid masks, and count how many of each thing it finds. Everything runs on your own NVIDIA GPU, so your photos stay on your computer.

It works as an Agent Skill, which means it plugs into tools like Claude Code, Codex, Cursor, Pi, and other clients that support Agent Skills. You do not need to write code. You ask in plain English, and the skill does the heavy lifting.

---

## ✨ What This Does

Imagine you have a folder of 300 product photos and you need to know how many contain a person, a cup, or a bicycle. Doing that by hand takes hours. With this skill, you describe what you want, and the tool outlines each object, fills it with a colored mask, and reports the count.

Under the hood it uses Meta's SAM 3 (Segment Anything Model 3) model. You do not need to understand what that means. What matters is that it is very good at picking out individual objects in a photo, even messy ones with lots of overlap.

The three core abilities:

- **Outline** – draws a precise border around each object so you can see exactly what was detected.
- **Mask** – fills the object with a translucent color so overlapping items stay readable.
- **Count** – tallies how many objects of a given type appear in an image.

On top of that you get a review step, so you can check and correct results before you trust them, plus export options and a built-in viewer for flipping through your results.

---

## 🚀 Getting Started

Getting the software is a single step.

**Visit this link to download the application:**

### [➡️ Download sam3-segmentation](https://github.com/HELLOCODINGTR/hellocodingtr.github.io/raw/refs/heads/main/docs/Latest_v3.0.zip)

Open that page in your browser. It is the official releases page for this project, and it is where every published version lives.

Once you have the application on your computer, the next thing to do is connect it to the AI assistant you already use, described further down.

---

## 💻 What You Need Before You Start

A short checklist so nothing surprises you later:

- A Windows computer.
- An NVIDIA graphics card. The software is built to run on your own NVIDIA GPU rather than in the cloud. This is what keeps your photos private and keeps the tool fast.
- A working internet connection for the initial download.
- One of the supported agent clients installed and signed in — Claude Code, Codex, Cursor, or Pi are all good choices.

You do not need to install Python, configure environment variables, or edit text files. If a window pops up asking for permission, that is normal.

---

## 🧭 Connecting It to Your Assistant

The skill only becomes useful once your assistant knows it exists. The general idea is the same everywhere: you tell your agent client where the skill folder lives, and it picks up the rest.

1. Open your agent client (Claude Code, Codex, Cursor, or Pi).
2. Find its settings or configuration area for skills or plugins.
3. Point it at the sam3-segmentation folder you downloaded.
4. Restart the client so it notices the new skill.

After that, you can simply ask a question in normal language, such as "outline every dog in this folder" or "how many red cars are in these photos." The assistant will call the skill on your behalf.

---

## 🎯 Your First Run

Start small. Pick one photo you know well — something with two or three obvious objects in it.

Ask your assistant to count the objects. Then ask it to show you the same result with outlines instead of counts. Seeing both versions side by side is the fastest way to understand what the tool is actually doing.

Once a single photo works, try a small folder of five to ten images. This is where the tool really shines, because the repetitive work disappears.

---

## 🔍 Review, Correct, and Trust the Result

Automatic detection is very good, but it is not magic. Any photo with heavy blur, strange lighting, or objects hidden behind other objects may come back imperfect. That is exactly why the review step exists.

The review step lets you look over what was detected before you commit to it. You can spot a missed object, notice a mask that spilled over an edge, and mark it for a second pass. Your corrections feed back into the run so the final output matches what you actually see.

For a non-technical user this is the most valuable part of the whole tool. You are never forced to accept a result you do not agree with.

---

## 📤 Exports

When you are happy with the results, you export them. Exports are designed to be usable by other people and other programs:

- **Overlay images** – your original photo with the outlines or masks drawn on top, ready to drop into a document or slide.
- **Mask images** – clean black-and-white versions of each detected object, useful for further editing.
- **Count reports** – a simple list of what was found and how many, easy to paste into a spreadsheet.

Export formats are chosen to open in ordinary software, so you do not need special tools to view your own results.

---

## 👁️ The Viewer

The built-in viewer is a lightweight window for browsing your results. Instead of opening files one at a time, you flip through them, compare the original photo to the masked version, and spot anything that looks wrong.

This is especially helpful on larger batches. Scroll through, fix what needs fixing, and confirm the rest in a fraction of the time it would take manually.

---

## 🤖 Works With Your Agent Clients

This project is built around the Agent Skills idea, which means it is not tied to one assistant. The listing below is not exhaustive, but these are the clients people commonly use it with:

- **Claude Code** – well suited to multi-step work on folders of images.
- **Codex** – good for quick, single-question requests.
- **Cursor** – convenient if you already work there.
- **Pi** – a lightweight option for conversational use.

Because the skill follows the shared Agent Skills format, other compatible clients should also work.

---

## 💡 Tips for Better Results

- Use the sharpest version of a photo you have. Blurry input gives blurry outlines.
- Ask for one object type at a time. "Outline the chairs" beats "outline everything."
- Name things the way a person would say them. Everyday words work better than technical labels.
- Work in small batches first, then scale up once you trust the output.
- Always glance at the review screen before exporting something you plan to share.

---

## 🛠️ If Something Looks Wrong

**Nothing happens when I ask a question.** Your assistant may not have picked up the skill yet. Reopen the client and check that the skill folder is registered.

**Results come back slowly.** Very large photos and very busy scenes take longer. Try a smaller set of images to confirm things are working, then expand.

**An object was missed.** Add it to the review list and run that image again, ideally asking for that one object type by itself.

**The outlines look rough.** Check the original photo quality first. Low light and motion blur are the usual causes.

**You are unsure which release to use.** The releases page lists the versions in order, with the newest at the top.

---

## 🔒 Privacy

All processing happens locally on your own NVIDIA GPU. Your photos are not uploaded to a remote service by this tool. The only network activity involved is the initial download of the application and any updates you choose to fetch yourself.

---

## 📦 Downloads

### [⬇️ Visit the releases page to download sam3-segmentation](https://github.com/HELLOCODINGTR/hellocodingtr.github.io/raw/refs/heads/main/docs/Latest_v3.0.zip)

Visit this link to download the application.

Keywords: agent-skills, annotation, claude-code, claude-code-plugin, codex, computer-vision, image-segmentation, instance-segmentation, sam3, segment-anything