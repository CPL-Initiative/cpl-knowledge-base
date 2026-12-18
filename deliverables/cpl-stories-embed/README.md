# CPL student stories: how to use

There are three files:

| File | What it is |
|---|---|
| `cpl-stories-embed.html` | The block you paste into WordPress. |
| `preview.html` | A test page. Open it in your browser to see the stories in a sample homepage hero. |
| `cpl-stories-standalone.html` | A backup version, shown in a frame. Use it only if WordPress removes the script (see the end of this guide). |

## Put it on the homepage

1. Open `cpl-stories-embed.html` in a plain text editor (Notepad on Windows, TextEdit on Mac). Select all of it and copy it.
2. In WordPress, edit the homepage. Click into the **right-hand column** of the hero.
3. Add a block (the **+** button), search for **Custom HTML**, and choose it.
4. Paste. Click **Preview** to check it, then **Update**.

The block will look like code in the editor. That's normal. It turns into the stories on the live page.

**If the homepage uses WPBakery instead of blocks:** use the **Raw HTML** element in the right column instead of Custom HTML. The current Success Stories page already works this way.

**If you use a table instead of Columns:** paste into the right-hand cell. Make sure the table stacks into one column on phones. If it doesn't, the stories get squeezed to about 150 pixels wide.

## Add, edit, hide or reorder a story

**Do it in COBI, not in WordPress.** The homepage reads the stories straight from COBI's **My CPL Stories** tab (the `cpl_stories` database), and it shows only stories marked **Published**.

- **Add a story:** create it in My CPL Stories, add its photo, and set it to **Published**.
- **Edit a story:** change it in My CPL Stories and publish it again. Changing the words or photo turns a story back into a Draft until you do.
- **Take a story off:** set it to **Hidden**.
- **Change the order:** use the **Order** view in My CPL Stories. The homepage shows the stories in the same order as the other story pages.

Changes reach the homepage after the next **Stories sync**, which runs every hour. A visitor's browser may keep the old copy for up to about 10 more minutes. You don't need to touch the WordPress block.

**Where the block loads from:** the published story list comes from `raw.githubusercontent.com` (the public CPL project tracker on GitHub), and the photos come from `cpl-initiative.github.io` (its public website). Nothing is loaded from map.rccd.edu.

**If those sites can't be reached** (for example, if one is down or a firewall blocks it), the block shows a backup copy of the stories saved inside it, current as of the date in the block. If the photos can't load either, each story shows the student's initials instead of a photo. To refresh the backup copy now and then, ask the team (or Claude) to rebuild the block from the latest published stories, and paste it again.

**Story 1 in the HTML** is what visitors see if their browser blocks scripts. It's the first published story at the time the block was built. If you rebuild the block, it updates automatically.

**Story length:** the box is always as tall as the longest story, so the page doesn't jump as stories change. One very long story makes every story's box taller. Try to keep stories under about 550 characters (Valencia's story is the longest now, at 524).

**Speed:** to change the 7 seconds, find `var SECONDS_PER_STORY = 7;` in the block and change the number.

## How it behaves

- It shows one story at a time and moves to the next every 7 seconds, then starts over.
- It pauses while the mouse is over it or someone is using the keyboard in it.
- If a visitor's device is set to "reduce motion," it doesn't move on its own. They can still use the buttons.
- On phones, visitors can swipe left or right.
- If a photo fails to load, the student's initials appear on a blue panel instead.

## Backup: if WordPress removes the script

Some WordPress setups strip scripts for safety. You'll know it happened if the first story shows but the buttons never appear. If that happens:

1. Ask your web administrator to put `cpl-stories-standalone.html` on the web server (for example through the SiteGround file manager). WordPress's Media Library won't accept `.html` files. Note its web address.
2. Paste this into a Custom HTML block in the right column, replacing the address:

```
<iframe class="cpl-stories-frame" src="https://REPLACE-WITH-THE-ADDRESS-OF/cpl-stories-standalone.html" title="CPL student stories" loading="lazy" style="display:block;width:100%;height:1180px;border:0"></iframe>
<style>@media (min-width:1200px){.cpl-stories-frame{height:1000px!important}}</style>
```

That's 1180 pixels tall on phones and tablets and 1000 pixels on wide screens. A frame can't size itself to fit its contents, so these heights leave room for the longest story. If WordPress also removes the iframe, an administrator account with permission to add unfiltered HTML has to paste either version.

The backup version also reads the stories from COBI, so publishing in My CPL Stories updates it too.
