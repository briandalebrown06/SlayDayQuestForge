# SlayDay QuestForge

SlayDay QuestForge is a local-first SwiftUI prototype for a gamified ADHD and memory-support to-do app. It turns daily tasks into quests, routines into rituals, reminders into a town crier, memory notes into Echo Cards, focus sessions into a forge, money management into a treasury, and accountability into buddy/party mechanics.

## What is included

### Quest and calendar layer
- Daily Quest Board with Now / Next / Later / Someday buckets
- Calendar picker and visual day route
- Quick quests
- Recurring quest templates
- Difficulty, XP, gold, boss damage, critical flags, and buddy assignment
- Built-in task breakdown for common overwhelming tasks
- Sanctuary Mode: shows only the smallest next quests when overwhelmed
- Brain Dump: turns lines that look like actions into quests and everything else into memory echoes

### ADHD routine and reminder layer
- Routine Rituals with step-by-step subquests
- Reminder time editor for routines and templates
- Local notification scheduler scaffolding
- Critical tasks and rescue-worthy flags
- Gentle language and low-shame recovery framing

### Game / reward layer
- Boss progress and story lines
- Multiple unlockable world themes
- XP, levels, gold, streaks, and daily win bonus
- Reward shop for themes, titles, badges, and cosmetics
- Party boss damage from real-life progress

### Memory layer
- Memory Vault for notes, promises, ideas, links, appointments, screenshots, quotes, and decisions
- Echo Card resurfacing with cadence options
- Review memory for XP and coins
- Convert memory items into quests with breakdown support

### Focus / body-doubling layer
- Focus Forge timer
- 5 to 120 minute sessions
- Optional buddy assignment
- Shareable body-double invite
- Focus session log
- Focus minutes award XP, coins, and party boss damage

### Money layer
- Treasury for bills, subscriptions, debt, savings goals, and paydays
- Manual due-date/cadence tracker
- Upcoming money raids list
- Budget Vaults with visual progress bars
- Money items generate daily Treasury quests when due

### Accountability buddy layer
- Local buddy profiles
- Oathstone daily pledge system
- Shareable oath messages
- Rescue pings for critical stuck tasks
- Cheer XP for supporting buddies
- Party boss for group accountability without punishing missed tasks

### Potion cabinet
- Medication reminders/logging model
- Medication tasks auto-generate daily Potion quests
- Optional critical buddy rescue assignment

## How to open
1. Unzip the archive.
2. Open `SlayDayQuestForge.xcodeproj` in Xcode.
3. Select an iPhone simulator.
4. Set your own signing team and bundle identifier if needed.
5. Build and run.

## Important honesty note
This project was authored in a Linux container. I could not compile it against Apple’s SDKs here because Xcode is not available in the environment. The code is structured as an Xcode-ready SwiftUI iOS project, but expect a normal Xcode validation pass for signing, simulator quirks, warnings, and any SDK-specific fixes.

## What is intentionally local-first
The accountability system is designed to work without a backend:
- buddies are stored locally
- pings and invites use ShareLink
- no real-time sync
- no cloud identity
- no automatic texts or push notifications to other people

For a production app, the next layer would be CloudKit, Firebase, Supabase, or a custom backend for real accounts, shared party bosses, buddy status, push notifications, and invite links.

## Suggested next production steps
1. Compile in Xcode and fix any local SDK warnings.
2. Add app icons and launch assets.
3. Add CloudKit or a backend for true buddy sync.
4. Add WidgetKit for lock-screen reminders.
5. Add real calendar integration with EventKit.
6. Add SwiftData migration instead of JSON for long-term persistence.
7. Add StoreKit for paid themes or premium sync.
8. Add privacy review, accessibility audit, and ADHD-specific user testing.
