# Prompt

The public reference at <https://holmhq.com/llms-full.txt> teaches Holm App Spec
v1. Give the build request below to a coding agent with the `holm` CLI and a
node you control. The quoted messages later are history, not additional
instructions or sources.

## Build from scratch

```text
Build "Margin", a writing platform for teams, using only
https://holmhq.com/llms-full.txt for Holm. Read its v1 sections 9–12 (with
"Use your app from ChatGPT or Claude" and "One page per document id") and
"Make an app feel finished" first. Make
holm.json, public web/ files and api/main.js exporting default
{ fetch(request, env) } plus named operations. Use env.holm for storage,
sign-in, realtime and email, return standard Responses, and fall back to
env.holm.web.fetch(request). No third-party runtime CDN: vendor libraries and
fonts with their licences. A locally built editor bundle is fine if its build
script is in the folder.

- A minimal, elegant front page: what Margin is, two example workspaces, and
  the way in. Anyone signs in, picks a name and handle, starts a workspace for
  their team (/<workspace>), and invites people with single-use links. Writers'
  posts live at /<workspace>/@<handle>/seo-slug; a workspace can post as
  itself. One person can be in many workspaces, with a role in each (owner,
  admin, writer). Old addresses keep redirecting.
- Everyone can keep personas: other names to write and comment under. Readers
  must not be able to tell personas are the same person; a workspace's owners
  see which names their members use there.
- Margin's admins (the node's) choose who can join (anyone; anyone to comment
  with workspaces by invitation; invited only), make the front page Margin's
  landing, one workspace or one writer, pick the examples, and suspend
  workspaces. A workspace on the front page is the whole site: its addresses
  lose the /<workspace> (posts at /seo-slug) and the old ones redirect; an
  admin can choose this when naming the first workspace. A workspace's owners make its home the latest posts, a curated
  set of pinned posts, or one writer's page.
- Reading pages are rendered on the server, readable with no JavaScript,
  with feeds, a sitemap and social cards. They must feel instant: keep each
  rendered page until something visible changes, answer revalidations with
  a 304 before loading the rest of the app, keep Margin's own CSS and
  scripts in the browser under versioned addresses, and prefetch links on
  hover. Every footer has a small Holm mark ("A Holm app") and Send
  feedback, from this repository's feedback app; a workspace can write its
  own footer line and hide that credit. A workspace's logo is its tab and
  home-screen icon, its web-app manifest and its link-preview fallback.
  Owners and admins can also make pages (About) in the same editor: written
  as the workspace, undated, without claps or comments, left out of lists
  and feeds but in the sitemap, and linked from the menu. Margin's admins
  can date a post (a draft keeps the date until it is published), and every
  short date carries its year. A workspace writing as itself shows a
  byline photo apart from its logo (an upload or an owner's Holm profile
  photo), and the logo when it has none. Keep and show a Holm profile
  photo's address without its ?v=, so it follows the person's current photo. Posts are Markdown underneath, with
  callouts, embeds from a bare link, cards for other posts, and figures.
- A post can have a photo or a drawn cover, chosen by the writer (none until
  then): an isometric technical line
  drawing (one projection, three line weights, flat colour, small labels) in
  the workspace's style (paper, a flat tone, or blocks), with a subject the
  writer picks, that reacts to the pointer. Save a PNG of it for link previews.
- Comments like Medium: select a passage to comment on it (keep the quote
  with its surrounding words so it re-anchors), or respond to the whole post;
  one level of replies; anyone signed in comments anywhere, as any of their
  names; each workspace shows comments at once, holds those from outside its
  team, or holds all. Claps, up to 50 per person. Link previews for posts.
- Themes are swappable: theme.json, Mustache templates, partials and assets,
  with a validator that refuses scripts, outside URLs and raw HTML other than
  Margin's own hooks. Ship two (a clean Apple-like one with chat-style comment
  threads, and an editorial serif one with notes in the margin). Margin's
  admins add themes; each workspace picks one.
- A Notion-like editor: slash menu, a bar for formatting, block handles,
  dropped-in photos (shrunk in the browser) and short videos, autosave.
- Code and maths that read well: highlight fenced code by its language (name
  it above the block, with a Copy button) and typeset LaTeX maths ($…$ and
  $$ blocks) on the server, so pages need no JavaScript; in the editor,
  formulae show typeset and open to edit. A price like "$5 and $10" stays
  text.
- Photos, SVG drawings and short videos from Claude too: a tool that takes a
  drawing or a small photo, and a one-hour upload link the person opens on
  a phone (or Claude sends files to with curl). Keep photos at 2048 px, make
  smaller copies and a link-preview crop on first request, and give every
  photo on a page a srcset. Copies are JPEG unless the photo has
  transparency; make the common ones right after upload. Refuse SVG that can
  run code or load anything.
- Studio with a workspace switcher: posts, a comment inbox, team and invites,
  workspace settings (a logo too, also when starting one), your names and
  personas, Claude, and Margin's settings
  for its admins. MCP tools for Claude that take a workspace: write and edit
  posts, answer only ordinary comments (asking about anything sensitive),
  comment under any of your names, manage personas, start and run workspaces
  (settings, the team and its roles, invites, leaving), and work on themes.
  Use auth "user" so anyone signed in can connect, with each tool checking
  workspace roles itself as Studio does; keep saving a theme to the node's
  admins. Connect via MCP… in the account menu with the MCP mark opens one
  sheet with the connector address to click and copy, and tabs for Claude,
  ChatGPT, Claude Code and what the tools do; pages that mention Claude open
  it. A short /llms.txt for agents.
- Sample content: two fictional teams with their own logos (made with
  holm app identity), writers, posts and comments, loaded from Studio.
- UI refined like Apple's apps: Inter, one accent, frosted bars, sheets on
  phones, a round avatar account button even when signed out, light, dark
  and auto. In Studio the avatar sits at the top right, the sidebar of
  places hides, the footer carries A Holm app, Feedback and Source, every
  dropdown is the app's own menu, and ⌘K finds places, posts and actions.
  Studio opens at once: a service worker tied to the version keeps its
  files (and leaves every reader page to the server), and the last answers
  and account are kept in the browser, so a reload draws without waiting.
  For this repository's store, use holm.json version,
  holm.symbol.svg and listing/listing.json with sample screenshots.

Run holm app validate --spec-v1 margin. With my approval, deploy with
holm @<peer> app deploy margin --spec-v1 --host <host>. Never replace an
occupied host without asking. Test as an admin, a workspace owner, an invited
writer, an outside reader and signed out, on mobile and desktop, in light and
dark. Report gaps honestly.
```

## The original requests

Margin was built from these messages, passed on to a coding agent. A handle
is replaced with `[handle]`, example names of real people and companies
with placeholders, and a private site address, member id or photo hash with
`[blog]`, `[member]` or `[hash]`.

**The first request**

> Let build a new app for unofficial: blog, which can create accounts for multiple people; pick user name: so that blog will look like blog.zyt.app/@[handle]/blog-slug-thats-good-for-seo/ […] we need aliases here also, so that i can post as say: blog.zyt.app/@holm/<slug> […] being admin, i can have my blog to be primary and host as the home page, if needed […] people should be able to comment on the blog like in medium, quoting regions of text and adding comments like annotations; owner can chose to approve every comment; the blog should be rendered at the server side & the html should be available in the slug so that no JS is needed to render it (if its possible); we should have super nice, content editor which can handle even media & wish it has a lite-notion like ui; can we also have a clap like component […] we need a remote mcp for this so that we can post blogs from claude; we can also ask claude to reply to comments, with sane ones if they are just ordinary reply-able ones; if not claude can ask us about it; the invitation to the app can be via owner only […] this is a blog system for a team, so a company will be able to use this and post content through say a team of 50 folks, who may be able to comment with each other; outside folks can also comment, if they create an account; folks will be able to write blogs either via ui or by asking claude to do it

**After three design directions were shown**

> I like both designs but, i wish to build this such that the themes can be swapped later; we can build this such that our theme is a simple html template or similar css system that can be downloaded too, via say mcp and validated too, so that we can later ask claude which connects & downloads the template files and see how its built […] then do a different design and update it; making this blog management almost effortless; same with the personas, so that we can simulate a ton of comments for a blog if need be, say for taking a screen shot on how it will look etc

> remember that this is a generic product […] The home page should be a landing page that can change or any user's blog as default; so that the team can freely create whats needed; i hope we can also have a standard way to access any blog's content in landing page or other pages, so that things like recommended stories, related, links to another blog that creates a nice popup with cover image and the snippet is possible

> pick a random team name, content and some personas

> Name: Margin

**Margin 0.2.0: from one team's blog to a place where any team writes**

> i want margin to be like this: it should have a minimal / elegant landing page; anyone can create an account and create a workspace, say for their team; then invite anyone from there team to post blogs; most of the behaviour stays the same; so that the structure of Margin will look like: margin.zyt.app/[company]/@[person] […] the admin of Margin can optionally close strangers from creating accounts; make the workspace's home the home of the app; or any individuals blog to be home; or curate the workspace;s home with blogs from any team member […] so anyone can land to a writing platform, create account, connect their claude, and start posting […] on home screen we can show two examples […] the same user can be part of multiple workspaces/companies/teams; a user can comment on any blog; the workspace owner can mandate for comments to land immediately or after approval; all users will be able to connect their account via claude mcp; all users will be able to maintain multiple personas optionally, to write & comment as; for the external user it will not be known these personas are same person

> i wish the covers could be a bit more interesting […] i wonder whether we can make hairline diagram also cover? making it interactive?

> I dont think hairline works well with gradients; it needs flat colors?

> can we make the diagrams more nuanced and nicer; specifically the copperline one looks a bit childish; but the concept is very good.

> use proper icons for the companies; may be use our logo generation stack or similar to get good ones […] I hope the blog will also get images of this? as we need that as cover images for each blog

> I like paper the best; but i think the two companies should have different styles: paper for lumen & coral for copper

**Margin 0.3.0: a footer like the other apps, faster pages, more for Claude**

> Lets refine margin:
> - make the footer like other apps, with tiny holm logo & feedback
> - the clap button had an orientation bug on click; it took a jerk to be centered
> - i hope proper page caching is done so that the pages feel super fast?
> - i hope personas can be managed via claude?
> - and also workspace and everything about it?

**Margin 0.4.0: photos, drawings and video from Claude, in the right sizes**

> Lets park skills app, but before that lets perfect margin
> - lets do the image upload
> - perhaps we will need video too?
> - and may be request for optimised versions

**Margin 0.5.0: covers you choose, logos, and a Studio that remembers**

> Issues:
> - my page doesn't have margin logo
> - workspace should get logo? during creating? no way to edit logo
> - clicking the workspace button opens the popup but clicking doesnt close it
> - tabbing across the side bar buttons: posts/comments etc seems to reload content without any semblance of cache
> - new posts' first field: "Title" is clipped
> - when creating a post there is an image as cover already hows that possible
> - it shouldnt be there
> - the notion like popup: "/<something>", should auto complete on tab
> - perhaps its better to take on these after /close
> - and do a "attention to detail pass" which will take the app to proper refinement

> Yes, proceed
> - but one more issue: in a chat right side bar the avatar icon looks like there is some text with it but got chopped off
> - do all fine edits like that

**Margin 0.6.0: code and maths that read well**

> - also, think about code syntax highlighting is possible to add
> - also latex / maths sign sort of formatting
> - so that formulae & code will render nicely

**Margin 0.6.1: an attention-to-detail pass**

> and do a "attention to detail pass" which will take the app to proper refinement

> - do all fine edits like that

**Margin 0.7.0: Claude for everyone signed in, and Connect via MCP**

The tools were open only to the node's admins. Offered to give Kalendar, Deck,
Margin and Ralk the repository's Connect via MCP sheet, the owner replied:

> yes, do both batches

**Margin 0.8.0: a Studio that opens at once**

A sweep of every app in the repository against its cookbook gave Studio a
service worker, answers kept across reloads, the avatar at the top right, a
sidebar that hides, a footer, designed dropdowns and ⌘K. The owner's word was:

> Sure do cookbook sweep

**Margin 0.8.3: the sweep's loose ends**

The follow-up, after the agent listed what the sweep had left for the owner to decide, put the round avatar on the signed-out Studio,
made the reader pages' theme switch three icons, and let Studio frame the
Feedback form:

> pick the fixes you think is sensible & implememt

**Margin 0.9.0: one workspace as the whole site**

Setting up a second Margin as the owner's own blog, on its own address, the
owner asked (the address is replaced with `[host]`):

> Question:
> - can margin limit others from posting articles?
> - they can sign-up, but i think we should only let them post comments
> - i the admin should have abilities to invite folks?
> - also, there will only be a single workspace for this instance
> - my primary blog
> - can we host it in [host] ; than a namespaced url

> This page's placeholder is wonky: https://[host]/new?first=1
> - may be in this page, we should enable hosting it in root?

**Margin 0.10.0: your logo everywhere, your own footer, pages and dates**

With the owner's blog running, its logo showed only in the tab; the home-screen
icon, the app manifest and link previews were still Margin's. The owner asked:

> Yes, we need that margine change so that the logo will propogate
> - also, we need ability to customise footer
> - so that holm/margine related branding can be removed if need be

Then, while the old blog's posts moved in, the owner asked:

> Shouldnt margin get dedicated pages?

> Isnt there a provision to set dates for these blogs?

> thats still! why show only date & month only?
> - if you had to desperately skip, it should have to be date; not year!!

**Margin 0.11.0: a byline photo apart from the logo**

On the owner's blog, the workspace's own name showed the site's logo beside every post.
The owner asked:

> Why is JJ set as my profile pic too?
> - JJ logo is my site's logo not to confuse with my avatar photo

**Margin 0.12.0: lighter pictures, and a closer look**

On the owner's blog, the covers were large PNGs and pages loaded slowly. The owner asked:

> The images are loading very slowly; wasn't they optimised?

> I think margin should have caught them?
> - also, the clap component has a weird spacing when the count is 0
> - i think you should take a deeper look

**Margin 0.12.1 and 0.12.2: the accent you pick**

Setting up a company blog in its brand's green, the theme's accent setting saved but the site
stayed blue: the theme's own default outranked it. 0.12.1 lets the chosen colour win; 0.12.2
moves Margin's cache version with it, so every page shows the change at once.

**Margin 0.13.0: titles that fit one line**

On a company blog, the owner capped every post title at 32 characters and asked:

> all posts get only these many characters of title text: "A Data Room That Stays Organized"
> - why: so that it never goes to multiple lines

> if possible, lets try for smaller titles, if not lets make the templates work well with one & two line titles

**Margin 0.13.1 to 0.13.3: a connector that can write, an invite that looks like home**

Before inviting a stakeholder to write on the company blog through Claude, the owner asked:

> I want to invite someone to onesource & have him connect his claude to it & post blogs
> - can you help me reherse it

The rehearsal found that Holm's Allow screen leaves "Make changes" unticked, so a writer who
just clicks Allow gets a Claude that can read but not write. The Connect via MCP sheet now says
to tick it, and names the connector after the site. 0.13.2: the invite page a newcomer opens
first wore Margin's name; on a site that is one blog it now wears that blog's name and logo.

Then the owner asked:

> Cant i invite with email?

0.13.3: they can, and on a site that is one blog the invite email now leaves out "on Margin".

**Margin 0.14.0: a workspace's own style, for assistants first**

The owner asked:

> Shouldnt margin store cover photo generation skills along with themes, in an editable manner?
> - so that a new user posting content will also be able to generate a consistent cover for his post?

and then:

> I think proper theme management for a workspace + cover image generation recipe should also be done?
> - so that a workspace admin could customise either
> - we are not asking marhin to generate, we are enabling the blog creators generate their unique ideas as covers too, but according to style of the workspace
> - we need a ui to do these, but primary way folks will use it is via their llm harness
> - most will never see their ui

A workspace's owners and admins now keep up to three themes of their own, saved through the
tools as a base plus only the files that change, previewed before they go live, with the last
five saves to go back to. Each workspace also keeps a cover recipe; `covers_prompt` hands it to
a writer's assistant with the next background colour, and the assistant makes the picture
itself. Studio shows the same things on a new Style page.

**Margin 0.14.1 and 0.14.2: a profile photo that follows the person**

The owner reported, from the browser's console on their blog:

> [blog] has this error:
>
> Failed to load resource: the server responded with a status of 404 ()
> avatar:1  GET https://[blog]/_holm/members/[member]/avatar?v=[hash] 404 (Not Found)
>
> How come such an error happen now!
> - it was there before, what happened?

and then:

> i was hoping such issues will never happen to holm apps as nothing can change?

Margin's own files had not changed. The byline photo was set to the owner's Holm profile photo,
and Margin kept its address with `?v=`, which names one version of the photo. Signing in again
brought a new photo, and Holm answers 404 for an old version, so every byline broke. Margin now
drops `?v=` from every profile photo it keeps or shows, which mends the copies already saved;
the address without it always serves the current photo. 0.14.2 records this here.
