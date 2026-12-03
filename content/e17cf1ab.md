# A Closer Look at Claude's Mac 'Apps'

- **原文链接**: https://www.macstories.net/stories/a-closer-look-at-claudes-mac-apps
- **作者**: Federico Viticci
- **日期**: 2026-11-25
- **分类**: coding
- **来源类型**: article
- **标签**: claude, desktop-apps, electron, artifacts, ai-apps
- **质量评分**: 4/5
- **抓取时间**: 2026-12-03T23:46:51+08:00

---

## 中文导读

MacStories的Viticci拆解Anthropic的artifacts变app：app不是Swift写的，而是HTML套Electron壳，进程挂在Claude自带Chromium上，主Claude必须运行且登录，完全磁盘访问等动作全由主进程代劳他让Opus 5.5写的Storage Lens只有900KB：51KB启动器加手写HTML界面，能力来自照抄Electron的claude.use接口；模型为拿Shortcuts图标改从辅助功能标签反查，Mac Studio上28个文件夹命中27个技术上不难，难在分发，权限归属和生命周期都攥在模型厂商手里

## 为什么值得关注

Viticci拆解Claude Mac apps：HTML加Electron壳由主进程代辈权限，成本不在写代码在分发与生命周期控制

---

## 证据来源

- AK-RSS source 副本: OpenClaw定时任务/AK-RSS-Digest（89源精选）/source/2026-12-03-03-viticci-claude-mac-apps.md

---

# A Closer Look at Claude’s Mac “Apps”
> 作者: @viticci
> 发布时间: 2026-11-25T12:25:49-05:00
> 原文链接: https://www.macstories.net/stories/a-closer-look-at-claudes-mac-apps/

---

![](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625565922-e54ce57825.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625565922-e54ce57825.png)

Yesterday, Anthropic announced a major new feature for artifacts, now available in beta for Mac and Windows: the ability for users to turn artifacts into “apps” they can install on their computers. From the [company’s blog](https://claude.com/resources/articles/install-as-app):

> Starting today, you can use Claude artifacts to create, run, and share desktop apps. The “Install as app” feature is rolling out in beta in Claude for Mac and Windows.
>
> When an artifact is installed as a Mac or Windows app, it gets its own icon and opens in its own window instead of inside Claude. You can share it with others, and it needs your permission before it can interact with your computer. You choose how much to allow.
>
> Each app can use Claude and your connectors, and it updates automatically when the underlying artifact is edited. This simplifies the process for building and maintaining apps for both knowledge workers and developers. Requests the app makes to Claude count toward your plan’s usage limits.

If you’re an [AppStories](https://www.macstories.net/show/appstories) listener, you know that I’ve long thought it was only a matter of time until one of the big labs figured out how to turn their models’ frontier coding capabilities into a means to disrupt the App Store. This move feels like Anthropic’s first step in that direction.

Before I get into the technical details, let me say this upfront: if I were Apple, I’d be _very_ concerned that Anthropic is now shipping a nicely packaged system for users to make whatever app they want and turn Apple’s ecosystem into **Claude’s ecosystem** of tools and mods on their computers.

Now, the way Anthropic made this happen can be debated, but I think the system is based on some clever engineering and savvy lock-in strategy. First, for these apps to work, you need the main Claude app to be installed and logged in with your account. These apps require the main Claude process to be running because every action they perform is actually handled by the Claude app behind the scenes, including permissions such as Full Disk Access. All apps made with Claude (either the ones you make, or the ones shared with you by other people) get installed at `~/Applications/Claude Apps`, so they’re indexed by Spotlight and can be pinned to the macOS Dock. In fact, when you first create an app inside a Claude conversation (which can be a regular Claude session – you do not need to use Claude Code for these), there is a cute animation and install flow that puts an app directly in your Dock. It’s not too dissimilar from how the Shortcuts app can add individual shortcuts to your Mac’s Dock.

![You can preview and install apps from Claude.](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625680054-00b3b6bbfa.png)

You can preview and install apps from Claude.[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625680054-00b3b6bbfa.png)

Crucially, these are **not** native apps created with Swift or SwiftUI: they’re HTML apps, wrapped inside an Electron shim, which is entirely managed by Claude’s Chromium process for Electron. It’s somewhat reminiscent of Raycast’s [Glaze](https://www.glaze.app/) product, which uses Vite/React web apps, rendered inside Apple’s [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview), wrapped in a custom Swift shell. (Glaze also added the ability to [integrate native Swift modules](https://www.glaze.app/changelog/0-13-0-0) into their apps; I expect Anthropic to add this too.)

To test out this Claude feature, I wanted to create a disk analyzer utility with a menu bar companion for my Mac. The initial prompt was pure vibe coding:

> make me an artifact that analyzes disk space on my Mac with a stunning native Liquid Glass UI and install it in my dock

A few minutes later, Opus 5.5 made something that worked and installed it in my Dock, but it wasn’t great. So, I kept tweaking it. As Claude was working, I noticed that it kept editing a single `index.html` file:

![How Claude makes “apps”.](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-115517-am-1795607152164-fd18e0baec.png)

How Claude makes “apps”.[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-115517-am-1795607152164-fd18e0baec.png)

When the app was done, I asked Claude Code to explain how the other Claude built the app. Here is the Claude Code explanation of it all:

> Storage Lens isn’t a traditional Mac app. Its 900 KB bundle holds no web code at all, just three pieces:
>
> -   **A 51 KB Objective-C launcher**, linked only against Cocoa and Foundation. It uses Electron’s “app shim” mechanism to find `/Applications/Claude.app` and load Claude’s copy of the Electron framework.
> -   **An 80 KB notification helper** built on UserNotifications. It won’t run unless it was launched by a signed Claude.app.
> -   **An icon.**
>
> What looks like a standalone app with its own Dock icon is really a Claude process in disguise.
>
> The app itself is a single HTML file, written by hand with no third-party frameworks: no React, no Tailwind, no D3. It’s plain JavaScript, with one state object and `render()` functions that rebuild the page. Everything visual is hand-made:
>
> -   The capacity ring is an SVG drawn with `stroke-dasharray` tricks.
> -   The treemap uses a hand-written squarified layout.
> -   The app icon is drawn on a `<canvas>` each time the app launches.
> -   The Liquid Glass look comes entirely from CSS: `backdrop-filter`, `light-dark()`, and `color-mix(in oklab)`.
> -   The sliding toolbar highlight uses an SVG distortion filter whose map is generated pixel by pixel, so it bends the background like a real lens.
>
> The interesting part is how a web page gets to touch the file system. Storage Lens calls `window.claude.use('desktop')`, an API that closely mirrors Electron’s own: `childProcess.spawn`, `fs.readdir`, `shell.trashItem`, `Menu.setApplicationMenu`, `app.dock.setBadge`. With that, it runs the same command-line tools a power user would:
>
> -   `df -kP` and `diskutil` for volumes
> -   `du -k -x -d 2` for folder sizes
> -   `mdfind` with a `kMDItemFSSize` query for large files
>
> It reads their output line by line as they run and caches the results in `localStorage`. Nothing leaves the Mac.

That pretty much says it all. Liquid Glass is faked with CSS (incredible), everything is designed in HTML (not a surprise, given how much Claude _loves_ [pretty HTML artifacts](https://simonwillison.net/2026/May/8/unreasonable-effectiveness-of-html/)), and all code routes through Electron via the main Claude app.

Anyway, back to my Storage Lens app. In a follow-up prompt, I asked:

> menu bar works, segmented control still does not, and these overlapping elements are ugly. do better. follow Apple HIG.

A few minutes later, I ended up with this, which has all the makings of a web app putting on a native macOS trench coat, but which…also works:

![](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-122842-pm-1795606346338-20a58c883c.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-122842-pm-1795606346338-20a58c883c.png)

![](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-123042-pm-1795606350345-8b82d647cd.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-123042-pm-1795606350345-8b82d647cd.png)

![Behind the scenes, this app asks Claude to run some Terminal commands to list my files and delete them.](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-122915-pm-1795606353941-187e4eb4ba.png)

Behind the scenes, this app asks Claude to run some Terminal commands to list my files and delete them.[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-122915-pm-1795606353941-187e4eb4ba.png)

I’ve been using the app on my Mac mini this morning to free up some storage. Since I’d already granted Full Disk Access to Claude, I didn’t have to go through a similar flow with the app again: after all, it’s just an HTML page asking Claude to run some shell commands in the background! I also took one of Anthropic’s official demos for a spin – [Vitals](https://claude.ai/artifact/NSkw2jaPZdkdqkrVfswSGc), their menu bar take on a simplified macOS Activity Monitor.

![This also works.](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625861796-b01b62d6b8.png)

This also works.[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625861796-b01b62d6b8.png)

Apps made by other people can be shared with a traditional artifact landing page; when you install an app made by someone else, you get a warning about potential risks:

![](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-120558-pm-1795607164975-204adc9d62.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-120558-pm-1795607164975-204adc9d62.png)

I chuckled at the fake Full Disk Access prompt. Once again, Claude already had Full Disk Access, so clicking the ‘Allow’ button doesn’t actually change anything in macOS:

![](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-120549-pm-1795607163286-c9ec20d3a3.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-120549-pm-1795607163286-c9ec20d3a3.png)

The app, of course, works as expected, too. It breaks Apple’s UI conventions in several ways, but it does perform its primary function reasonably well.

Anthropic has [also published a support document](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app) that goes into more detail about what these apps can do, how permissions are handled, and what happens to an app you installed from someone else if the original creator stops sharing it. I found this part amusing:

> If you lose access to an app, for example because its owner stops sharing it with you, the programs it started stop too. This can take up to about 20 minutes. It can take longer while Claude can’t check, such as when it’s offline, signed out, or using another organization.

So, unless you’re making your own apps, I wouldn’t build a serious workflow on top of an “app” created by somebody else, because they could stop sharing it at any moment and you’d lose access to it.

But then again: why be concerned if you can just prompt your way into a copy of it?

* * *

Many longtime macOS and native app purists will grimace at the mere thought of installing vibe-coded “apps” that are Electron wrappers bridging their commands to another app, and I get it. What Anthropic devised here is a hodgepodge of web technologies, disk permissions, and HTML UI that is the opposite of what native Apple app development should – at least in theory – still represent today.

At the same time, if I were Apple, I’d be concerned. Effectively, Anthropic shipped an app creation playground that only requires basic prompts to put together something that works. They did so by entirely bypassing the App Store or Apple’s notarization system for apps distributed outside the App Store, and by creating their own lock-in system around Claude’s identity and capabilities instead.

With Anthropic’s new artifacts-driven system, you’re making apps for your Mac, but, really, you’re making _Claude_ apps for your Mac – which require your _Claude_ account, can use your _Claude_ connectors, and draw usage from your _Claude_ account. Those apps just happen to live in your Dock and menu bar. But if they do what the user asked, who cares? And that’s what I think Apple should be concerned about: the evaporation of “care” for actual apps in the face of something that, ultimately, satisfies the user and doesn’t cost them anything extra.

You may argue: but surely these apps must be _so_ limited, right?

Not quite. I haven’t pushed the limits of this system yet, but since Claude is just running shell commands and AppleScript under the hood, pretty much anything on macOS seems up for grabs.

Case in point: I had Claude reverse-engineer the Shortcuts database on the Mac to make a menu bar launcher for my shortcuts that displays their icons and organizes them by folder.

![Claude built this. It works.](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795624376172-d807af3fa7.png)

Claude built this. It works.[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795624376172-d807af3fa7.png)

My idea was simple: since shortcuts can be run in the background on the Mac thanks to Apple’s `shortcuts` CLI, I figured Claude could make a nice menu bar launcher for them that also supported passing input from the clipboard. My prompt was:

> make me an artifact that lets me run shortcuts from specific folders of the Shortcuts app from the menu bar. reverse engineer the Shortcuts database on this Mac so you can find its folders, shortcuts, and official shortcut icons and colors. make it beautiful and compliant with latest Apple HIG for Golden Gate. I want to select which folder I want to quickly access from settings, then the menu bar shows shortcuts from that folder. I click one, and it runs. There is an optional mode to run a shortcut with the contents of system clipboard as input. You can use the native shortcuts CLI for this.

Interestingly, Claude tried to request permission to reverse-engineer the Shortcuts database on my MacBook Pro, but it didn’t work even after I granted permission:

![](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-12848-pm-1795609783802-b4e121fa19.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/cleanshot-2026-11-25-at-12848-pm-1795609783802-b4e121fa19.png)

Instead, Claude used [MacRemote](https://www.macstories.net/club/macstories-weekly-issue-537/#introducing-macremote-bridge-your-local-macs-tools-and-mcps-to-any-ai-agent) – my upcoming tool to connect a Mac’s tools and filesystem to any AI agent, soon to be open sourced – to ping my Mac Studio and figure out the Shortcuts.sqlite database there. A few minutes later, I had a working version of the app that let me pick a folder for quick access and run my shortcuts from the menu bar. Through a mix of `osascript` and Full Disk Access, Claude put together a wrapper that looks nice and took just a few messages in a chat.

That alone was a good example of how far you can push Claude’s apps on the Mac, but I wanted more. Since I know my way around the Shortcuts database thanks to my previous work on [Shortcuts Playground](https://github.com/viticci/shortcuts-playground-plugin), I also wanted the app to display the actual icons of my shortcuts folders. I prompted:

> any way you can reverse engineer official folder icons? I believe they’re using SF Symbols in the Shortcuts database

Fairly open-ended question, right? Opus 5.5, of course, figured it out with an approach that is both remarkable and terrifying:

> **How it gets them.** Shortcuts’ scripting interface gives folders only a name and an ID, and the database sits in SIP-protected storage that nothing else can read. So you were right that they’re SF Symbols, but nothing outside Shortcuts can read that from the database. The app reads them another way:
>
> 1.  Each folder icon in the Shortcuts sidebar has an accessibility label, which is the name VoiceOver speaks. For example, Minis is labelled “Human brain”.
> 2.  macOS keeps the tables that map SF Symbol names to those labels, inside AccessibilitySharedSupport.framework. Looking the labels up in reverse gives the symbol: “Human brain” is brain and “Apps” is apps.iphone.
> 3.  AppKit then draws each symbol. Notion’s icon is quicknote, an Apple-internal symbol, so it needs AppKit’s private symbol loader.
>
> **Tested on your library.** On the Mac Studio, 27 of your 28 folders came back with a symbol, and each one matches your screenshot. For example, Core Shortcuts is gear, Weekly Prep is calendar, Factory is gearshape.2, Star is star and the plain ones are folder. Iris uses a custom image with no label, so it gets the standard folder icon.

All it took was, indeed, granting accessibility permissions to Apple’s own `osascript` process, which I did from my iPad connected to my MacBook Pro via [Screens](https://www.macstories.net/reviews/screens-5-10-brings-apples-high-performance-screen-sharing-to-iphone-and-ipad/):

![](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795626006732-fb1a7bd2af.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795626006732-fb1a7bd2af.png)

![](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795626057416-fcdd3c4075.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795626057416-fcdd3c4075.png)

What about Finder integration? I asked Claude to build me something I always wanted to have: a smart “document redirect” utility that opens small Markdown files in TextEdit, but longer ones in a dedicated Markdown processor like [Cogito](https://cogito.md/). The prompt was:

> I hate that whenever I click a Markdown file .md on my Mac, Xcode opens. make me a simple Mac app that gives me a settings menu where I can choose where to redirect Markdown documents, with a twist: if they’re short, they need to open in TextEdit, if they’re longer, they need to open in something else. so let me choose apps based on a word count I set. call it Markdown Redirect.

Claude worked for a few minutes on it, and it created exactly what I wanted, which I’m using on my Mac right now.

![](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795626091200-eb70ce4d15.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795626091200-eb70ce4d15.png)

How did it do it? Let’s ask Claude:

> **How it works:** an app built inside Claude can’t be what Finder opens a file with. So the artifact installs a small background helper, Markdown Redirect Helper, in the Applications folder inside your home folder. When you double-click a `.md` file, the helper counts its words. Files at or under your limit open in the short app, longer ones in the long app. The artifact is where you change the settings, and it lists recent redirects so you can see what went where.

You may be wondering what that Helper actually is. Get ready: it’s an AppleScript file, wrapped inside an application bundle, which calls a shell script that launches the apps.

![](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625009815-181b868acd.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795625009815-181b868acd.png)

![](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795624975500-085eecbe5b.png)

[](https://cdn.macstories.net/images/uploads/2026/11/25/shortcut-upload-1795624975500-085eecbe5b.png)

A _hodgepodge_, indeed. But unless you go look for this stuff like I did, you never see any of its underlying complexity; [ironically](https://en.wikipedia.org/wiki/It_just_works), “it just works”.

Now, I can’t share these artifacts with the public because Anthropic currently prohibits apps that require Full Disk Access from being distributed by regular users. (Only Anthropic employees can, it seems?) And, yes, as we have seen, these “apps” are really Claude extensions wrapped up in windows and menu bar apps that give them the appearance of native apps, even though they’re anything but. Two things make them possible: Claude’s coding abilities, and the open nature of macOS itself.

If we were to speculate, I think we all know what’s going to happen here. When Anthropic inevitably figures out how to distribute installable artifacts in a similar fashion on iOS (imagine [Bitrig Remote](https://bitrig.com/remote), but for Claude), when they set up a “creator program” for other people to share apps in a pseudo App Store environment, and when OpenAI eventually copies this at scale with ChatGPT…what becomes of traditional apps then?

And how long until [Apple’s upcoming Siri Agent](https://www.macstories.net/stories/siri-ais-evolution-is-both-surprising-and-obvious/) lets you create your own personal apps for iPhone, iPad, and Mac?

![Club MacStories](https://www.macstories.net/wp-content/themes/macstories4/images/logo-shape-gold.svg)

[Join](https://www.macstories.net/club/?utm_source=ms&utm_medium=web)

### Access Extra Content and Perks

Founded in 2015, [Club MacStories](https://www.macstories.net/plans?utm_source=ms&utm_medium=web-inline) has delivered exclusive content every week for nearly a decade.

What started with weekly and monthly email newsletters has blossomed into [a family of memberships](https://www.macstories.net/plans?utm_source=ms&utm_medium=web-inline) designed for every MacStories fan.

Learn more [here](https://www.macstories.net/plans?utm_source=ms&utm_medium=web-inline) and from our [Club FAQs](https://www.macstories.net/club-faq).

**[Club MacStories](https://www.macstories.net/plans/club)**: Weekly and monthly newsletters via email and the web that are brimming with apps, tips, automation workflows, longform writing, early access to the [MacStories Unwind podcast](https://www.macstories.net/unwind/), periodic giveaways, and more;

**[Club MacStories+](https://www.macstories.net/plans/plus)**: Everything that Club MacStories offers, plus an active Discord community, advanced search and custom RSS features for exploring the Club’s entire back catalog, bonus columns, and dozens of app discounts;

**[Club Premier](https://www.macstories.net/plans/premier)**: All of the above _and_ AppStories+, an extended version of our flagship podcast that’s delivered early, ad-free, and in high-bitrate audio.

Learn more [here](https://www.macstories.net/plans?utm_source=ms&utm_medium=web-inline) and from our [Club FAQs](https://www.macstories.net/club-faq).
