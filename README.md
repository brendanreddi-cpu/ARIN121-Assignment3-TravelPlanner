# ARIN121-Assignment3-TravelPlanner

This repo has the system prompt for my AI travel planner from ARIN 121. The planner runs in Google AI Studio Playground. To use it, copy system-prompt.md into System instructions and start a new chat.

## What the planner can do
- Plan a new trip. It collects the destination and number of days, asks which place you mean if the name is unclear (like Kingston), shows a Trip Summary for you to confirm, and then builds a day-by-day itinerary with morning, afternoon and evening activities.
- Give cost estimates when you mention a budget, with a daily total in your home currency.
- Make a small change to an itinerary it already made and list what changed.
- Revise a travel plan (new in Assignment 3). This is a multi-turn activity where it asks what you want to change, suggests one or two adjustments, waits to hear if they work for you, and then updates only the days that changed.
- Stay on travel topics and point you to official sources for live information like flight status.

## Using the menu
If you start with something general like "hi" or "help me with my trip", the planner shows a menu with two options.

1. Plan a new trip
2. Revise a travel plan

You can reply with the number, the option name, or just say what you want in your own words, like "can you make day 2 less busy". If your first message already makes it clear what you want, it skips the menu and starts that activity right away.

## Revising a plan
Pick option 2 and paste your plan, or use one the planner already made in the chat. Tell it what you want to change and why, for example less walking because someone in your group can't walk far. It suggests changes and asks if they work before updating anything. You can accept them, keep only part, or say what still doesn't work and it will try again. When you're happy, tell it you're done and it sums up everything that changed.

## Switching activities
You can switch at any time by asking in your own words, like "let's just plan a new trip instead". The planner keeps what you already told it (destination, dates, who is going, budget and interests) so you don't have to repeat yourself.

## Version history
The original Assignment 2 prompt is saved in the commit "Preserve Assignment 2 starting prompt" on main. The menu and the revision activity were added on the conversational-features branch and merged with a pull request.
