# Handover: Modernising Imperium Galactica (Open-IG)

*Prepared on 13 December 2026 for another LLM taking over this conversation.*

## 1. Who you are helping

An experienced software engineer (staff level, full-stack systems work). English is not his first language, but it is very good, so there is no need to simplify. He has decided to start a solo hobby project and plans to build it with AI assistance, so expect to do hands-on work with him.

## 2. The plan

Build on Open-IG (https://github.com/akarnokd/open-ig) instead of rewriting Imperium Galactica from scratch. The goal is to redo the game UI to modern standards while keeping the gameplay and aesthetics as close to the original as possible.

- 2D game framework, Unity preferred.
- One hobby contributor: him.
- Take the game files from Open-IG and start hacking, using AI.
- Free and open source; the licence is still to be decided.

The earlier idea (a GoFundMe-funded team rewriting the game from scratch in Unity) was dropped.

## 3. What has been established

**The original game.** Developed by Digital Reality, published by GT Interactive, released in 1997 (DOS/Windows). It is a single-player 4X game with real-time space and ground combat and full-motion video (FMV). As far as I know, the original source code was never released. I did not verify this beyond general knowledge.

**Open-IG already exists.**

- A Java reimplementation by Dávid Karnok: https://github.com/akarnokd/open-ig
- LGPL licensed. Roughly 1.79 GB repository, about 253 stars, about 129 open issues. Latest version I found was 0.95.211 (beta). I could not confirm how active development currently is.
- It is **standalone**. Early versions (up to 0.72) needed the original game files, but from 0.8 onwards it does not.
- It ships the original assets **with permission from Digital Reality**, according to the project’s own README. That permission is documented for Open-IG. I have not seen anything showing it extends to a separate Unity project.
- It already goes beyond the original: new trade screen, AI improvements, higher quality graphics, random galaxy generation, a campaign editor, big display support. Its wiki says it does not aim to be a pixel-perfect or behaviour-perfect replica.
- Run it via open-ig-launcher.jar (`java -jar open-ig-launcher.jar`), per the wiki.

## 4. Effort estimate (and its status)

My first estimate (25–35 person-months for a from-scratch Unity rewrite) no longer applies. The current plan reuses Open-IG’s game logic and data and replaces only the UI, as a solo hobby project. I have not read the code, so there is no defensible new number yet.

The main cost drivers will be how cleanly Open-IG separates rendering and UI from game logic, and the language boundary: Open-IG is Java, Unity uses C#. These are the architecture options as I see them (my analysis, not verified against the code):

1. Unity front end talking to the unchanged Java game core, running as a separate process over a local protocol.
2. Port the game logic to C# and drop the Java core entirely.
3. Stay in Java and replace the UI with another 2D framework (for example libGDX or JavaFX), so there is no language boundary. This is not what he asked for, but it may be the cheapest path.

## 5. Corrections to earlier statements

1. I first said the videos and assets were a legal blocker. For Open-IG itself that is wrong: Digital Reality gave permission. Whether a Unity project could rely on it is an open question.
2. I first described Open-IG as reading the original data files. That was true only of early versions.

## 6. Open questions to work through

- Architecture: does he accept a bridge to the Java core or a port to C#, or would he consider staying in Java? He prefers Unity, but the cost differs a lot between the options above.
- Licensing: Open-IG’s code is LGPL. Digital Reality’s permission covers Open-IG shipping the original assets. Does it allow redistributing them in a separate derivative project? His own UI code licence is still to be decided; keep the assets separate from it until this is clear.
- Who holds the Imperium Galactica IP now? (The trademark history is murky: Digital Reality reportedly lost it after GT Interactive’s bankruptcy. Verify before relying on this.)
- Would the author, Dávid Karnok, welcome contributions or a UI fork? Contributing upstream may beat forking.
- What counts as modern UI standards for him: resolution and UI scaling, window handling, input methods (mouse, touch, controller), accessibility, desktop only or other platforms?

## 7. Suggested next steps

1. Read the Open-IG repository: package structure, how rendering is separated from game logic, size of each module, and test coverage. **This is the key step I could not do.** Code plugins were unavailable in this chat, so I only worked from web search results and project pages.
2. List every screen of the game (galaxy map, colony, research, production, fleet, diplomacy, trade, space and ground battles, and so on) and note which are the most UI-heavy.
3. Check the project’s recent commit activity and open issues to judge its health.
4. Pick an architecture, then build one screen end to end (a vertical slice) to test it before committing.
5. Produce a revised effort estimate from what the slice shows.
6. Check the licensing and trademark situation properly.

## 8. Caveats

Everything about Open-IG above comes from web search snippets, not from reading the code or running the game. Treat the figures (stars, size, version) as approximate and re-check them.
