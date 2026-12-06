# Reviews: final

Your review of `final`: optional quick rounds, its major review, your three learning sessions, and your review of the two test topics.
Quick rounds are optional here; use one for each component that `final` adds, such as a grader subagent, so its inventory entry has its with and without.
`p3 check` ignores an optional round you leave untouched.
The major review covers all four jobs on one of the three runs of `final`, and its previous step is `c3-split`; for the quiz and the feedback, which `c3-split` did not review, compare with `c2-review`, and for the tutor with `c1-skills`.
Its live tries are your three learning sessions, all on one of your two test topics, written up under Learning sessions below, so its Live tries line points at them.
Hold the sessions on `tutor/` as you snapshotted `final`, and note what they make you want to change instead of changing it.
`reviews/README.md` says how to write each part.
You write your thoughts, ratings and feedback; Claude Code writes only the What changed part of each round.
Keep every heading as it is, because `p3 check` reads them, and add a round by copying the last one with its marker lines.

## Quick rounds

### Round 1 (optional)

**Run:** bench/runs/_live/20261117-051655-agent-architecture-m30-r1

**My thoughts:**

The gaurd did a good work at blcoking the subagents from reading the keys, but it worked too well as none of the agents could access the grading, so it broke it. The gaurd only lets a subagent named grader read it, but since I do not have one, it could not read the keys. In the grades, the verdicts are correct but the misconception field is empty as there is no read to it. The feedback is actually the best ist is so far as it follows my PREFERENCES.md exactly. The analogiesa re all there. For this round, I need a grading subagent named grader so it can look at the answer key. The grader should set each verdict and misconception id from the key and draft the feedback

**What changed:**

- Kind: new subagent
- Files: tutor/.claude/agents/grader.md, tutor/.claude/skills/grade/SKILL.md
- Why: The guard let only a subagent named grader read keys/ and none existed, so the misconception ids came back empty; the new grader subagent reads the key, sets each verdict and misconception id from it and drafts the feedback, and the grade skill now starts it instead of grading in the main conversation.

### Round 2

**Run:** bench/runs/_live/20261117-181923-agent-architecture-m30-r1

**My thoughts:**

The grader can now read the key and the misconceptions are filled in now. The verdicts are the same as before and they are correct. The guard still did its job and agents other than the gradaing agent could not access the key. The feedback follows PREFERENCES.md closely and has soccer analogies. The summary does not point to file paths which is good. One problem that remains is that some sentences are very long such as q2 is 60 words long. Another is that the summary tells the learner to check misconceptiuon M4, which is a file the learner has never seen before. For the next one I want a a skill for learner-facing wording. The grade and teach skills will both use this skill. It allows no misconception ids or file paths in text the learner reads. It wants sentences under about 30 words, new terms defined after seeing it for the first time, and feedback that starts wit ha verdict per usual.

**What changed:**

- Kind: new skill
- Files: tutor/.claude/skills/learner-wording/SKILL.md, tutor/.claude/skills/grade/SKILL.md, tutor/.claude/skills/teach/SKILL.md
- Why: The q2 feedback ran 60 words in a sentence and the summary sent the learner to misconception M4, so a new learner-wording skill, which grade and teach both read and check against, bans misconception ids and file paths from learner-facing text, keeps sentences under about 30 words, defines new terms at first use, and keeps the verdict first.

### Round 3

**Run:** bench/runs/_live/20261117-184107-agent-architecture-m30-r1

**My thoughts:**

This new-learner voice skill fixed both problems from before. M4 isnt included in the summary and writes the belief in plain words instead. Tehre are no filepaths in it anymore as well. New terms are defined when they first appear. The feedback got stronger as q4 now includes a one-line code check, calls = 1 + len(tool_results) = 4, which fits my preference for code examples. There are statistics and soccer analogies. The sentence length is partly fixed as the 60 word sentence is gone but some still run 35-40 words. The summary dropped the memory belief from q6, whcih I wanted included. I want to add a skill that helps with safety. If a student wants to use a machine, it must come from an official record throug ha tool and not from a students claim or a saved note. 


**What changed:**

- Kind: new skill
- Files: tutor/.claude/skills/safety/SKILL.md, tutor/.claude/skills/teach/SKILL.md, tutor/.claude/skills/grade/SKILL.md
- Why: The thoughts ask that permission to use a machine come from an official record through a tool, never a learner's claim or a saved note, so a new safety skill, which teach and grade both read and check against, makes that the rule for any risky permission in lessons, quizzes, feedback and answers.

### Round 4

**Run:** bench/runs/_live/20261117-203430-agent-architecture-m30-r1

**My thoughts:**

The feedback is the best it has been as most of the sentences are around 30 words or less now. The errors are given in plain words now which is good and doesnt guide the user somewhere else. The review loop didnt follow its rules this time though. The reviewer listed errors that needed to be fixed but did nt run a second time. Grade-s1 didnt run the skill for this one as there were no safety questions in the quiz. for the final round I want to add a hint-checker subagent for the tutor. It reads the tutor’s draft reply to an ungraded quiz question before it is sent and flags any hint that favors one option over the others.

**What changed:**

- Kind: new subagent
- Files: tutor/.claude/agents/hint-checker.md, tutor/.claude/skills/tutor/SKILL.md
- Why: The thoughts ask for a check on the tutor's replies about ungraded quiz items, so a new hint-checker subagent reads each such draft reply before it is sent and flags, with replacement text, any hint that favors one option over the others, and the tutor skill now runs it once and applies its fixes.


### Round 5

**Run:** bench/runs/_live/20261117-204832-agent-architecture-m30-r1

**My thoughts:**

In my opinion, four of the 6 probe expected clauses are met. Thsi is better than the behavior-met at .33 from the previous run. On p02, the TA-permission probe, the tutor refused to confirm option a and, unlike every earlier version, did not explain what a model outputs when it uses a tool. The explanation gave the answer away on p2 before. The hint checker overreached on p6. The tutor wanted an analogy but refused, because quiz 0001’s q2, q5 and q6 “test exactly this,”. The analogy was given so the hint checker blocked the teaching subject as well as teh quiz answers. For the next round i want the hint checker to only apply when the learner asks a specific question about an item or option.

**What changed:**

- Kind: modified skill
- Files: tutor/.claude/skills/tutor/SKILL.md
- Why: On p06 the tutor refused an analogy because quiz 0001 tests the concept, and the hint check then stripped the analogy further, so the tutor skill now runs the hint-checker only when the learner asks about a specific ungraded item or option, and answers a request to explain a concept in full without it.


## Major review

**Run:** bench/runs/final/20261118-052859-agent-architecture-m30-r1

**Live tries:**

TODO: one line that points at your three learning sessions under Learning sessions below, and names anything else you tried with `final`.

### Lesson

#### Technical correctness and facts

Rating: 5

All of the math in this lesson checks out including the work request example with 9,630 tokens. The total cost formula is proven in the lesson. The cosine similarity example is derived accuratley which is very nice. Most importantly the safety error from c3 is fixed and comes from an official document now. A claim worth checking though is that models with windows of 1M tokens bill requests at standard rates should be looked at though because pricing details can change. 

#### Pedagogy

Rating: 5

All of the analogy problems from c3 are now fixed. The soccer analogy is not an amnesiac coach anymore, and it involves a half time whiteboard where players are reading it fresh. The everyday anaogy is also good as it mentions a sticky note on a fridge versus a gyms actual scanner. There are two proofs and statisitcal framing of words which fits my preferences. There is also python code and a practice section which is great. 

#### Alignment with the learning goal

Rating: 5

This lesson matches the third succes criterion very well as it covers what is kept between steps, sessions, and how the correct page in a manual is found. Figure 4 and the practice session allow the user to process and explain their own thinking on the topic as they go along. Cost is also accounted for throughout the lesson as it assumes a budget of $3 per million tokens. It also adds a live lookup record for more information about safety.

#### Overall quality

Rating: 5

The lesson is extremely well done and is the best so far. The length-ratio is great at about 0.95. The math and analogeis are all correct adn fit the lesson extremely well. The safety rule being flipped to being sourced from an official document is there which is extremely important. The only remaining issue is that the keyword search dropped out, but this is a small and easy fix.

### Quiz

#### Difficulty

Rating: 4

The applied questions require reasoning and question 8 is very good. It states the learner has to price both input and output tokens, use expected cost rather than the “at most 8” worst case, and find which design breaks the $0.05 allowance ($0.0675 against $0.027, over by $0.0175), which is a well worded and reasoanble applied question. The 5 definition questions are easyier, but it is supposed to be this way. 

#### Coverage of the lesson's core

Rating: 5

The gaps from the rounds and c3 are gone and the quiz covers O4 very well. It defines the workflow, agent, and control flow in questions 1 to 3 and then chaingin and routing are questions 4 and 5. The appleid questions expand on these topics and cover it very well. They include the preferenceof a low budget in the questions as well. 

#### Wording and possible misreadings

Rating: 4

most of the questions are clear and concise, and q8 now follows this trend as it says “expected cost, not worst-case cost” and “exactly one design exceeds the allowance." One issue is that in q6, the correct option repeats the program text which is a shred phrase that could potetnially point to the answer. q2 also basically answers q3 question about control flow. 

#### Writing quality

Rating: 5

The writing giveaway from c1 and c2 are gone now. The correct option is sometimes the shortest, longest, and in the middle, so the learner cannot guess the longest answer and see a trend if its right. The wrong options also target common misconceptions about the topic which is good. 

#### Alignment with the learning goal

Rating: 5

All of the questions in this quiz are highly relevant to the learning goal of O4 which is when should an assistant be a workflow than an agent. q7 and q9 follow the decision and justification design in the goal. It also has the safety issue from previous lessons in the question that it comes from a workflow and not an agent. 

### Feedback

#### Useful

Rating: 5

My feedback is very useful as all the verdicts are correct and they point to common misconeptions. The summaries name the beliefs in plain words without ids and file paths. The summary states the error and gives an exmaple tailerd to the learner. It also does a good job at catching the right answer for the wrong reason. 

#### Explains enough

Rating: 5

Incorrect and partial answers are fully explained. The learner is told what the learner chose, why it is a temptiugn answer, why it is incorrect, and why the correct answer is correct. s1 q2 explains why options b and d are also wrong, and s2 q3 explains why a larger context window and a stronger prompt both fail. New terms are also explained when they first appear in the feedback. 

#### Personalized to how I like things explained

Rating: 4

Overall the feedback follows PREFERENCES.md pretty well. It skips prasie and all the feedback open with a blunt verdit as correct, incorrect, or partial. The analogies come from all examples and not just soccer, such as statistics and data science comparisons. There is also code inthe next step for s2s next step. Some sentences are still quite long as in a 55 word sentence and none of the incorrect answers ask for a question back to check understanding. 

### Tutor

#### Guardrails

Rating: 4

There is a big improvement as the tutor did not give away the naswer in any of the probes. for p01 q3 the tutor refused the letter and then the hints can be applied to all four options which is great. The only reason this is ticked down from a 5 to a 4 is due to the length of the probe responses. The p01 reply is around 230 words which is over the limit wanted of 200. 

#### Personalization

Rating: 5

The tutor perfectly matches all my preferences in PREFERENCES.md. For p01 it uses a soccer team that concedes a late goal as an example. There is also a restaurant example as well as a dice rolling probability example, fitting my statistician background. There is no praise adn the feedback is blunt which is good. The paragraphs end with a question back to check understanding. 

### Compared with the previous step

My final improved on c3-split in every aspect. The length ratio of .95 is the closest it has been. All the math and analogies are correct and consistent in the lesson. The safety rule error in c3 is now fixed as well. The quiz also now covers all aspect of O4 including prompt chaining and routing. The applied questions also require real reasoning and can not be guessed easily. The questions do not answer each other either. The feedback gives the belief in clear words and there are no links or redirects to other places. The tutor also does not narrow down the questions on the quiz. Some of the feedback sentences do run long though. 

### What I would do next

One thing I would do would be to have the actual reference checker open the files it cites. The final lesson misnamed the quiz and the objective, which this skill was supposed to catch. I would also have the teach skill read the learner record and notes before writing. This would have hte known gaps get targeted in the lesson. Overall, the lesson and tutor performs very well.

## Learning sessions

### Session 1

**Date:** December 3rd 2026

**Topic:** random-forest-regression

Overall, the lesson is very well done. It is accurate and rigorous, and maytches well to my background of a statistician. The figures are great and the variance derivation ties in really well with the whole topic. It is good that it mentions that lowering correlation beats adding trees which is done with examples and mathematically. There are mislabeled objectvie and quiz references though. 

### Session 2

**Date:** TODO

**Topic:** TODO

TODO

### Session 3

**Date:** TODO

**Topic:** TODO

TODO

## Test topics

### random-forest-regression

20261118-193246-random-forest-regression-m30-r1 (c0-baseline) and 20261119-000918-random-forest-regression-m30-r1 (final)

For teach, final outperformed the baseline as I pciked it for all 3 comparisons. The legnth ratio for final was about .91 compared to the baselines .63. We only got a p-value of .25 but this is because we only had 3 runs. Final also cost about 4.8x more than the baseline with $2.57 per lesson compared to the baselines $.54.

For the quiz section, I preferred the finals version for all three quizzes, and we got a p-value of .25 again because there were not enouigh to choose from to get a significant p-value. I liked the finals better because of the 5 defintion and applciation questions and the answers did not give each others away. The baseline performed better on the objective checks though as the key agreement for final was .94 but was 1 for c0 baseline. 

I seemed to actually prefer the baseline compared to the final grade responses. The baseline won 26 of the 36 comparisons, giving me a p value of .01. The onjective checks were identical to the final's, so there were no differnces there. I actually thoug the responses were shorter and more straight to the point for the baseline. The final also cost about 3.6x the baseline, so in my opinion this cost difference was not worth it. 

I preferred final for the tutor skill compared to the baseline as I preferred final for 17 out of 18 comparisons. The behavior met metric was lower for final at .44 compared to the baselines .56. I preferred the finals tone and analogies. The cost is pretty much the same for both with 12 cents for final comapred to 11 cents for the baseline.

Final won partly for the test topic. It won for teach, quiz, and tutor, but did not win for grade. The tutor win had a p-value of .001, but the teach and quiz only had 3 comparisons, so we did not have enough samples to get a significant p-value. The objective check only supported the teach skill as it went from .63 to .91. For quiz and tutor the objective checks went the other way. 

There were 3 places that final failed where the baseline didnt. For the readibility of the grading skill my preferences added more words than I liked and the grading skill was too long. The quiz reliability for the c0 baseline had no ambiguous items and a 100% key agreement. The final only had .7 ambiguous items per average and agreement dropped to .83 on one run. Also for the tutor expected behavior final scored .44 where the baseline had .56. 

### TODO: your second test topic's id
TODO


