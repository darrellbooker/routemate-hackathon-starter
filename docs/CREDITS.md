# Stretch your Copilot credits

Copilot chat, agent mode, the CLI, code review and the cloud agent spend AI credits (1 credit = US$0.01). Tab completions in the editor do not. Plans and allowances change, so check your plan page for current numbers.

## How credits get spent
- You pay for tokens going in (your instructions, open files, the whole chat history) and tokens coming out (the answer).
- Every new message resends the whole conversation, so message 30 in a thread costs far more than message 1.
- Agents make many model calls per task. One long agent run can cost more than a hundred quick questions.

## Eight habits
1. **Completions are free.** Let Tab do the typing.
2. **Instructions are read every time.** A good `.github/copilot-instructions.md` stops you re-explaining your stack.
3. **One task, one chat.** Start a fresh chat per issue. In Copilot CLI, use `/context` to see usage and `/compact` to shrink it.
4. **Scope before you spend.** "Implement issue #4 per PRD section 2," not "build the app."
5. **Cloud agent for well-written issues only.** Vague issue, expensive wrong pull request.
6. **Check your balance the night before.**
7. **Team play.** One teammate on a paid plan runs the agents; everyone else reviews, tests and uses completions.
8. **Paying is a strategy.** Know the rules first: on the Student plan, upgrading and later downgrading drops you to Copilot Free and you must reapply for Student.

## Already paying for another AI?
Do the thinking there and the building here. Use Claude, ChatGPT or Gemini for the PRD, user stories, architecture options, test ideas and error explanations. Claude's desktop app can connect to your local repo folder and write `PRD.md` or `HANDOFF.md` directly. Then let Copilot build against those files. Never let two AIs edit the same files at the same time: commit, switch, pull.
