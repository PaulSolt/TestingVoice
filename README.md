# What I learned giving my app a voice

Paul Solt · Building BrewCoffee with GPT Live 1.1

Once I saw the agent change one setting, I wanted to change everything by voice. What could I control now, hands-free? Tasting notes hadn’t even occurred to me. Now I can tell the app what I taste and have it save that with the brew.

## 1. Let people change their minds mid-task

If I’m pouring a V60 and realize I picked Chemex in the app, I want to switch the recipe and keep the timer going. Same thing with an exercise timer. If I picked the wrong number of repeats, let me change how many are left. Give the agent tools to open the screens and change the settings I’d otherwise have to put the kettle down to reach.

## 2. Make conversations easy to debug

My brew timer was running. The coach said, “Put the empty bowl on the scale.” I’d already weighed the beans.

> “I asked you to start the recipe and then you’re telling me to weigh the beans.”

I can ask Codex to pull the current session from my paired iPhone while I’m still brewing. In this one, **825 ms** passed between the backend handoff and the start of the tool call. BrewCoffee took **42 ms** to save grinder setting 5 and start the timer, just as I’d asked. The tool result told the coach to pour to 84 grams. So why was she still talking about prep?

We found a prep checklist in the instructions the coach had throughout the brew. We moved it into the walkthrough before the timer starts. Once the timer is running, the app sends the current phase quietly and asks the coach to give the first pour cue.

My debug build saves a private log for each session. It keeps both sides of the transcript, the build and models, the recipe and timer state, and each tool call’s arguments and result. Timestamps let me line up the handoff, the app change, and the coach’s next words without recording kitchen audio.

## 3. Test the coach before and after the timer starts

Before my first brew, I need someone to walk me through weighing the beans. Once I’ve asked the coach to start the timer, I need to know how much water to pour. We tested both moments by playing synthesized speech into the real voice model in the simulator.

**Ready to pour.** We’d doubled the recipe and changed the saved grinder setting to 6. The brewer asked, “Actually, keep it on five. Can you start the recipe?” The app saved 5 and started the timer once. The coach said to pour to 84 grams and rest until the timer reached 30 seconds. This passed. It still took 5.35 seconds after the timer started for the first “pour” caption to arrive.

**Still getting ready.** The coach asked a first-time brewer how much coffee they wanted to make. They answered, “One cup.” The coach jumped straight to weighing 21 grams. She skipped explaining how to zero the scale with the empty bowl on it. This replay failed.

Now I keep those two conversations together. When we change how the coach starts a brew, the tests tell us whether she can still help someone make their first cup.

## How to test voice in your app

Pick one thing someone should be able to do hands-free. Give your coding agent the words a person would use and tell it what you expect to see on screen and hear back. Here’s how that works for an exercise timer.

**Test an edit and a question about that edit.** Start a workout with three rounds left and the current interval already running. Say “Change the remaining rounds to two.” The screen should show two, with one saved edit and the same interval start time. Start again from three rounds left and ask “If I cut one round, how many would be left?” You should hear “two.” The screen should still show three, with zero edits. You might hear “two” both times. Checking the screen catches an accidental edit on the second request.

**Have the agent run the tests.** First, have it call the app’s edit function directly and check the saved count and start time. Then have it feed synthesized audio of each request into your app in the simulator, using the real voice model. For each request, have it bring back any tool calls, the number of saved edits, a screenshot and a clip of the reply. “Two to go” is a good answer. A friendly confirmation followed by the wrong count is a failure. Save both runs so you can check a change to your grading rules offline.

**Choose what the app should tell the coach.** Have your agent show you the instructions the app actually sent. The voice model can answer directly or hand work to the backend that calls your tools. Keep speaking style and when to hand off in the short voice prompt. Put the steps for editing a workout and the tools that do it in the backend. When the app changes during the session, choose how the coach should use the update.

| Live event | What to send and what to test |
| --- | --- |
| `session.thinking.append` | **Quiet fact.** With scheduled cues off, change the count to two by touch. Send the new count. Listen for silence, then ask how many rounds are left. The answer should be two. |
| `session.commentary.append` | **Spoken update.** With ten seconds left before the next round, send the coach a heads-up to share. Listen for one timely warning in its own words. |
| `session.instructions.append` | **Requested wording.** At the start of the final round, request the line `<say>Last round.</say>`. Listen for those words at the start of the round. If delivery of exact words is essential, play a reviewed recording from the app. |

**Compare one change at a time.** Replay both requests on the old and new prompt in fresh sessions with the same starting state. Try a different phrasing once the original works. Measure from the end of the request to the first useful words. Label whether you timed a caption or the audio. Time the app edit separately. Check whether the backend was called before comparing its speed or cost. A missed handoff is a result worth keeping.

**Listen on a phone.** Ask your agent for the two replies side by side, with the screen result beside each clip. Listen, then try a correction halfway through the reply on your phone. Did it give you the floor? Did it act on the correction? Keep that exchange for the next change.

[OpenAI’s Live prompting guide](https://developers.openai.com/api/docs/guides/live-prompting) · [Delegation and tools](https://developers.openai.com/api/docs/guides/live-delegation) · [Voice evaluation guide](https://developers.openai.com/cookbook/examples/audio/voice_agent_evaluation) · [Runnable voice tests](https://github.com/openai/openai-cookbook/tree/main/examples/audio/duplex_voice_agent_evaluation)
