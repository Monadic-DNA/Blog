---
title: "Monadic DNA Explorer arrives on Android and iPhone with daily discoveries and an illustrated story of your DNA"
description: "Explorer is now a native app for Android, and a public beta for iPhone is open on TestFlight. It brings a new discovery every day, My DNA Story, encrypted favorites and notes, shareable discovery cards, Apple Health and Health Connect support, and a single shared engine across web and mobile, with your DNA still processed entirely on your device."
pubDate: 2026-12-21T12:00:00-05:00
author: "Monadic DNA Team"
tags: ["mobile", "iOS", "Android", "announcement", "explorer"]
image: "/Screenshots/20261216_explorer_mobile_hero.png"
imageFull: "/Screenshots/20261216_explorer_mobile_hero_full.jpg"
---

Monadic DNA Explorer now lives on your phone. Explorer for Android is available today on [Google Play](https://play.google.com/store/apps/details?id=com.monadicdna.explorer), and Explorer for iPhone is available as a public beta on [TestFlight](https://testflight.apple.com/join/KnPAc4zz), with the App Store release to follow. Both are fully native apps, and both match your raw DNA file against more than one million published genetic associations right on the device. Over the same two months we redesigned the whole experience, so opening Explorer now feels less like searching a research database and more like getting to know yourself a little better each day.

## A new discovery every day

Home opens with a greeting and a Daily discovery, a finding from your own results with its own illustration and a link to the study behind it. Below it sit Favorites, Journal, Notes and Interests, along with a Weekly digest that gathers new picks for you every Sunday.

Interests let you decide what you want to hear about. Choose from topics like nutrition and caffeine, sleep, mind, appearance, fitness, skin, mood, healthy aging and women's health, and your daily discoveries and Sunday digest follow those choices. Turn on notifications to get a discovery each morning at 9, with the digest arriving in its place on Sundays.

Save any finding as a favorite, write a private note on any study, and look back over everything you've discovered in your Journal. Favorites, notes and interests are encrypted along with the rest of your data.

[![Home with Favorites, Journal, Notes, Interests and the Weekly digest, next to the Discovery interests screen](/Screenshots/20261216_explorer_daily_discovery.png)](/Screenshots/20261216_explorer_daily_discovery_full.jpg)

## Your DNA has a story

New users start with First Five Discoveries, a short illustrated tour of five findings from their own results. Each one explains the trait in plain English, shows how strong the evidence is, and links to the match itself.

After the tour comes My DNA Story, an illustrated book built around your matches. Its nine chapters cover your mornings, how you recharge, how you move, what you see in the mirror, growing older and more. The first chapter is free. Explorer Premium unlocks the rest, along with optional AI-written reflections for each chapter and a PDF of the book you can keep.

[![The first of five discoveries, and the My DNA Story table of contents](/Screenshots/20261216_explorer_dna_story.png)](/Screenshots/20261216_explorer_dna_story_full.jpg)

## Explore your traits, then share them

Eight illustrated collections organize your results into Nutrition, Sleep, Mind, Appearance, Fitness, Skin, Mood and Aging. Trait cards were redesigned with colors for each category and a plain-English interpretation at the top. The genetic details, including the variant, your genotype and the effect size, are one tap away. Labels now say clearly whether an effect applies to your full genotype or to each copy of a variant, and flag results where the study didn't report a direction.

Every finding also has a Study quality and context section. It shows how many people took part, which ancestry groups were studied, and whether the result was replicated, so you can judge a finding before you put any weight on it.

Any finding can become a discovery card to share with friends. Pick a format (My discovery, The science, or Just for fun), a color theme, and whether to add a QR code. You decide whether the card names your trait, and only the image itself is shared.

[![Explore your traits on Home, and the discovery card preview with formats, themes and sharing options](/Screenshots/20261216_explorer_traits_and_sharing.png)](/Screenshots/20261216_explorer_traits_and_sharing_full.jpg)

## Ask your DNA anything

Chat answers now appear word by word as they're written. Each answer lists the studies it drew on, with the variant, your genotype and the result for each, along with any personal or health details that were used. Suggested follow-up questions appear under each reply. If a request is interrupted, your question and attachments are kept so you can try again without retyping anything.

On any study, Explain with AI gives a short, practical summary that takes into account the study's quality and what you've told Explorer about yourself. You can continue that conversation in Chat. Research mode, part of Premium, explores your question from up to ten angles.

[![A Chat answer about skin, and an AI explanation of a freckling study](/Screenshots/20261216_explorer_ask_your_dna.png)](/Screenshots/20261216_explorer_ask_your_dna_full.jpg)

## Apple Health and Health Connect

Connect Apple Health on iPhone or Health Connect on Android, and Chat and reports can take your activity, sleep and heart trends into account. Your health records stay on your phone. Explorer only includes summaries such as 30-day averages, and only after you've allowed AI sharing.

## Private by design, on every phone

Your DNA, results, favorites and notes are kept in an encrypted vault on your phone that opens with your face, your fingerprint or your passcode. There's no account to create and nothing to sign in to. Before anything goes to an AI provider, Explorer shows you what will be shared and asks you to approve it, and your raw DNA file is never sent. nilAI, which processes requests inside a secure enclave, is still the default provider.

Optional sync keeps your data up to date across your devices using encrypted records stored in your own iCloud or Google account. Monadic DNA doesn't run that storage.

Reports came along too. The Health report is free. Healthspan, Top traits and Overview are included with Premium, or you can buy a pass for a single report. Purchases are handled by the App Store and Google Play.

[![The locked Home screen welcoming you back, and the Reports tab](/Screenshots/20261216_explorer_private_and_reports.png)](/Screenshots/20261216_explorer_private_and_reports_full.jpg)

## One engine for web and mobile

Behind the scenes, Explorer's genetics engine was rewritten in Rust, and the web app, Android and iPhone now all run the same code. File parsing, matching, scoring, report preparation and the story are compiled to WebAssembly in the browser and to native libraries on phones, so a result reads the same wherever you look at it.

The rewrite also made Run All much faster. Matching now runs on up to four threads at once, and in our testing the web app analyzed a 100,000-study catalog against a full 23andMe genome in under three seconds. On phones, the research catalog ships inside the app, so your first analysis doesn't have to wait for a large download.

## The new look comes to the web

The redesign is on [explorer.monadicdna.com](https://explorer.monadicdna.com) as well, with the illustrated stories, encrypted Favorites, and matching that starts automatically once your file is loaded.

If you don't have a raw DNA file yet, Explorer now introduces Batcher, an app we're building that will let you get your DNA sequenced privately and anonymously. You can sign up to be notified as soon as it's ready.

## Built on the GWAS Catalog

Every finding in Explorer comes from the [GWAS Catalog](https://www.ebi.ac.uk/gwas/), which is run jointly by EMBL's European Bioinformatics Institute (EMBL-EBI) and the US National Human Genome Research Institute (NHGRI). Its curators read each published genome-wide association study, check the details, and record the results in a consistent format that anyone can use for free. The catalog that ships inside the phone apps holds more than one million associations from about 67,000 studies.

We're grateful to the curators, developers and scientists who build and maintain the GWAS Catalog, to the researchers and study participants behind every association in it, and to the public funding that keeps it open. Explorer would not exist without their work.

## Still private, still open

None of this changes how Explorer treats your data. Your DNA file is read and matched on your own device, and the only thing that ever leaves it is the short text needed to answer a question you've chosen to ask. Explorer continues to be developed openly at [github.com/Monadic-DNA/Explorer](https://github.com/Monadic-DNA/Explorer), and we welcome feedback and contributions.

Monadic DNA Explorer is for education and research. A genetic association doesn't mean you have, or will develop, a condition, and AI explanations can contain mistakes. For medical decisions, talk to a qualified healthcare professional.

Get Explorer for Android on [Google Play](https://play.google.com/store/apps/details?id=com.monadicdna.explorer), or visit [explorer.monadicdna.com](https://explorer.monadicdna.com) to see what's new.

On iPhone, join the beta on [TestFlight](https://testflight.apple.com/join/KnPAc4zz). Install Apple's free TestFlight app, then open the link on your iPhone. You can send us feedback straight from TestFlight, and we'll share the App Store link as soon as the iPhone app is live.

Thank you for supporting privacy-first genomic research and education.
