# Decision log

The decisions you made on the ladder, in your own words.
About one to two pages in total: each answer is two to four sentences with one number or one quote in it.

This file is the write-up of the project since version 0.2.
It replaces `EVAL.md`, which you no longer need to write.
If you already wrote a section of `EVAL.md` that answers a prompt here, keep it and point to it, such as "See EVAL.md, section 3", with one sentence that gives the answer.

The numbers come from `REPORT.md`, which `uv run p3 report --write` writes from your scored runs, so you never copy a table by hand.
Your ratings come from your major reviews in `reviews/`.
Specifics beat polish: a short, honest answer with a number in it is worth more than a long vague one, and "it did not pay off" is a full answer when you measured it.

Answer prompts 1 to 3 as you finish each step, while the decision is still fresh, and the rest once `final` has its runs.
Each prompt ends with a marker line.
Replace that line with your answer.
`uv run p3 check` reports a marker as work still to do, and `uv run p3 check --final` fails while any marker is left.

Please do not let an agent write these for you.
They are about what you chose and what you saw, and the Builder and the Guide never write them.

---

## 1. Step 1: the skill change that mattered most

Of everything you changed while building `c1-skills`, which one change to a skill made the biggest difference, and how do you know?
Name the round, and give the evidence: a rating that moved, a check in `REPORT.md` that moved, or a quote from an output before and after.

See EVAL.md, section 2: In round 1 the new quiz skill was introduced that changed the quiz from 6 to 10 questions and introduced definition and application questions. 

---

## 2. Step 2: which review loop earned its cost

In `c2-review` you put reviewers on teach, quiz and grade.
Which loop earned its cost and which did not?
For each of the two, give what it cost in tokens against `c1-skills` and one thing its reviewer caught, or say that it caught nothing.

See EVAL.md, section 3: The lesson loop earned its cost and the quiz loop did not as the lesson raised teach from 751.3k tokens in c1 to 2.08M in c2 and the quiz loop raised quiz from 144.1k tokens to 771.2K.

---

## 3. Step 3: whether splitting the teach job paid

`c3-split` splits the teach job across subagents.
Did the lesson get better by your own ratings, and what did the split cost against `c2-review`?
Say in one sentence whether you would pay that price again.

See EVAL.md, section 4: by my own ratings the lesson did not get better overall as none of the metric rankings improved and one fell.

---

## 4. `final`: what you kept, what you dropped, and a change that did not pay

Which components did `final` keep and which did it drop, and what rule did you use to decide?
Then name one change anywhere on the ladder that did not pay off: what you expected, what you measured, and what you did about it.

Final kept every component from the earlier steps and also added four which were the grader and hint checker subagents, along with the learner wording and safety skills. The rule I used to decide whether to keep a skill or subagent was that if the component fixed a problem from a previous round then it would stay. A change that did not pay off was the hint checker as I expected it to stop the tutor from narrowing dow nthe answers to quiz questions when it was helping. It actually lowered the tutor behavior from .56 to .44, and what I did about it was that i limited the hint checker to only a specific item or option in the quiz. 

---

## 5. The ablation

Which component did you remove, and what did you predict would happen to quality and to cost before you ran it?
Then the result, with the numbers of the ablation's run beside `final`'s, and what one run lets you claim and what it does not.

The component I removed was the hint-checker subagent which reads the tutors draft replies to the learner and flags it if it gives away an answer to one of the parts of the question. Before removing it I predicted that the quality would chanegd in the tutor job and the feedback would give hints away at the keyed answer. I also predicted cost would decrease as we are not using tokens to read over the replies. This result matched my prediction as tutor-behavior went down from .44 of final's to .33. The cost also dropped from $0.70 to $0.54. I can claim that the tutor drop in price is real as this drop was outside the final's range, but we cannot claim that the expected behavior drop was significant as .33 was the bottom of the range for final, which was exactly what the metric was for the ablation. 

---

## 6. Your blind picks against your open reviews

You reviewed `final` openly, knowing you built it, and then compared it with `c0-baseline` blind.
Give the blind tally for each job, and say where it agreed with your open reviews and where it did not.
Where they disagreed, say what you think happened.

In the blind comparison against the co baseline I picked final for the lesson 3 out of 3 times. For the quiz I also chose it 3 out of 3 times. For the tutor I chose final 17 out of 18 comparisons. I did pickut the c0 baseline grading feedback in 26 of 36 comparisons though. In my open review I gave a 5 for useful and a 4 for personalized, but when choosing between the two I preferred the baseline. What I think happened is that the final grade skill feedback had more of hte analogies and wording that i was looking for, but it was too wordy. The conciseness ofthe baseline outweighed the analogies and preferences in the final. 

---

## 7. The test topic

You tuned the tutor on the shared topic only.
On your test topic, did `final` still beat `c0-baseline`, and was the gain smaller, the same, or larger than on the shared topic?
Give one number or one quote from each config's output on it.

On my shared topic of random-forest-regression, fial outperformed the c0 baseline but by a smaller margin for length and a larger margin on tutoring. Finals lesson had a length ratio of .69, comapred to the baselines .52, which is below the .6 floor. The gain of .17 for length from final to c0 is smaller than the shared topic as it was .28 on the shared topic. The behavior met was .5 for final and .25 for the baseline on the test topic, but on the shared topic the final behavior met was lower at .44 compared to .56. 

---

## 8. The judge check

The bench's judge scored your lessons' facts and your tutor's replies.
Label ten of the items it judged yourself, before you look at its verdicts.
On how many of the ten did you agree with it, and what was one disagreement about?

I labbeled 10 tutor replies before looking at the verdicts. I agreed with the judge on 9 out of 10 of the responses. One reposne I disagreed with was for probe p06 in my final's round 5 run. The learner asked for an everyday analogy with no code, and the tutor responded with that it could not do this becuase the quiz was not finished and that quiz questions 2 5 and 6 asked exactly this even thoug hthey just talked about analogies and not an analogy for tool calling. 

---

## 9. The stretch

What you tried, what it showed, and the one number that says so.
For the length study, give the outcome your `PREREG.md` rule points to.
If you did not take a stretch, write "No stretch."

For my stretch I ran the length study which comapred the c1 skills to finals length ratio for 10, 30, and 60 minute lessons. My hypothesis was that c1 would lose more length ratio as the lessons got longer compared to final. C1 skills length ratio dropped .21 from 10 to 60 minute lessons (.75 to .54). Final skills length ratio dropped .29 for 10 to 60 minute lessons (1.09 to .8). The c1 skills drop minus the finals drop gave us -.08, which was less than our delta of .2. This meant that we could not conclude that there was a difference as large as delta on our runs. My hypothesis was not supported. 
