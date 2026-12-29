# Typing

DISCLAIMER: This README.md document had help from Claude, the AI assistant created by Anthropic. It is also an HTML website wrapped into a macOS app with Deskifier (see: the badge in the bottom right corner of the app). Windows support may come soon.

A minimalist, macOS typing speed test web application built for quick, distraction-free sentence practice.

## Overview

**Typing** lets you measure your typing speed and precision in timed sentence mode. Select a duration, focus the typing area, and start typing to get real-time feedback and detailed post-test metrics.

## How to Use

1. **Choose a Test Duration:** Select either **15s** or **30s** at the top of the interface to set the sentence timer.
2. **Focus the Typing Area:** Click on **"Click here or press any key to focus"** (or simply press any key on your keyboard) to activate the prompt.
3. **Start Typing:** Begin typing the displayed sentences. The countdown timer starts automatically on your first keystroke, updating your live **WPM** and **Accuracy** as you type.
4. **Review Your Results:** Once the timer hits `0`, view your session breakdown, including net WPM, accuracy percentage, character count, and raw WPM.
5. **Continue Practicing:** Click **Next Test** (or use a keyboard shortcut) to load a new set of sentences and start another round.

## Metrics Explained

| Metric | Description |
| :--- | :--- |
| **WPM (Net Words Per Minute)** | Your adjusted typing speed accounting for errors. |
| **Accuracy** | The percentage of correctly typed characters out of total characters entered (`correct / total chars`). |
| **Raw WPM** | Your unadjusted typing speed before factoring in mistakes. |
| **Time / Mode** | Displays the active timer duration (`15s` or `30s`) and current test mode (`sentence mode`). |

## Keyboard Shortcuts & Controls

* `Tab + Enter` or `Esc` — Restart the current typing test.
* **15s / 30s** — Switch the sentence timer duration.
* **Restart Sentences** — Reset the current prompt and timer back to zero.
* **Next Test** — Advance to a fresh sentence prompt after completing a run.
