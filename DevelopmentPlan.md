# SuomiApp - Development plan

This app is a vocabulary training app, based on the previous version v1.0.0, but completely rewritten and new with new functions. The goal of the app to practice vocabulary lists with many different learning modes: flashcards, writing, listening (this mode is general so all languages can be practiced). Also, for Finnish there are new modes where some words are missing from a text and they have to be written to the correct from based on hints and an essay writing helping mode.

# Software engineering practices
The usual development practices will be followed: documentation building with sphinx, running the pytest unit tests automatically on Github CI/CD, also pre-commit hooks for linting, typing, formatting, docstrings..., also code coverage calculation on CI/CD. They follow similar configurations as https://github.com/halmosb/docker-builder 
The package should be pip installable and uv will be used for package management.

# General comments
- All of the functionalities from the previous version v1.0.0 should be reimplemented and improved. The format of the previous wordlists could be kept.
- There should be a graphical user interface, which should work on computers (this should theoretically work on all major operating systems, but testing will be only on Ubuntu linux), and also they should work on Android phones. For the gui maybe kivy is good.
- The progress of practice should be saved and there should be achievements which keep motivation going. Also the practice time and points over time should be visible and also reminders for daily practice should be sent.
    - The streak for practice every day should be rewarded. Also goals for daily and weekly goals should be possible to set.
- New features include:
    - Timed practice (e.g. practice one wordlist for 15 minutes, and repet the terms until it passes). It should be possible to hide/show the timer.
    - The interface og the GUI should be multilingual, and it should be shown in a language that is currently practiced (including all the settings and messages) and there should be a question mark mutton, which shows the translation of each setting if needed in another language.
    - Show the progress of the time spent and points on plots.
    - The word lists and example texts should come from different sources: in this repo there should be many example wordlists for different topics for beginer, intermediate and advanced learners for finnish, english, and hungarian terms. But also there should be a possibility to add wordlist from another (possibly) private git repositories.

# Vocabulary training mode
- All functionalities from the previous version: especially the different options which can be set in write mode should also be ana available option, plus new options added.
- This should be general so it would work with all languages.
- Practice in this mode inluding reading the expressions should work without internet (internet might be required to update the word lists).
- Changes to the current implementation are:
    - There are some TODOs written to the main.py of v1.0.0, they should be implemented.
    - There should be a quickstart which starts a random wordlist, and one which continues from the last wordlist.
    - The progress of learning each wordlist should be tracked (the progress of how well each word in a word list is known should only be tracked if it is reasonably simple), but the overall familiarity (or at least practice time/number of practices) fr each wordlist should be tracked.
    - In write mode if there are special characters (which can be typed easily) in a wordlist then there should be buttons to write them.
    - It should be possible to hide/show the number of terms left in each wordlist.
    - In flashcards mode it should be possible to step back, if we incorrectly pressed the wrong button (that we know or did not know the previous term).
    - There should be a way to denote in the wordlists that words in different order are also accepted. E.g. {hei}/{hello} could mean that they are accepted as hei, hello or in different order (depending on a setting).

# Text gap filling mode
- It is enough if this feature only works for Finnish language.
- The mode should be similar to [Revita](https://revita.cs.helsinki.fi).
- In this mode some words are missing from a text, and the task is to write the missing words in the text. The basic form of the word should be given and there should be optional hints for which word form is missing. There should be more attempts for writing the correct word.
- This mode can require internet or a small LLM to work for the hints, and for optional translations for the words/sentences.

# Essay writing
- It is enough if this feature only works for Finnish language.
- The mode should be similar to the (maybe not anymore available) essay writing function of [Revita](https://revita.cs.helsinki.fi).
- This mode should be an empty text box, where I could write a text and if I make a mistake, then it gives suggestions on how to write that correctly.
- This mode can require internet or a small LLM to work for the hints.
