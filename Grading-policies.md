As student enters a collection and progresses through activities, the bridge calculates a total score for the sequence, that is between 0.0 and 1.0 . This score is passed back to the LMS as the percentage grade for the LTI component. The grading policies that are currently available for instructors to use are described below:

## 1. Points Earned
Summary: **Overall score is the proportion of points earned out of either the total possible points earnable, or the threshold Q, whichever is higher.**

Detail: Let a_i denote the points available for the i'th activity in the sequence. Let e_i denote the student's points earned for the i'th activity in the sequence. Let Q, the threshold (a configurable parameter) be a positive integer. Then the sequence score is sum(e_i)/(max(Q,sum_i(a_i)). The effect of Q, a "minimum available points threshold" is to encourage students to keep doing problems in the sequence until the sum of the available points in the sequence is greater than Q, otherwise they will not be able to attain full credit.

## 2. Trials Count
Summary: **Overall score is the number of attempts made divided by the threshold Q, or 1 if the number of attempts made is greater than Q.**

Detail: Let t_i denote the student's count of trials for the i'th activity in the sequence. Let Q, the threshold (a configurable parameter) be a positive integer. Then the sequence score is sum(t_i)/(max(Q, sum_i(t_i)). The effect of Q, a "minimum attempts threshold" is to encourage students to keep doing problems in the sequence until the sum of the attempts made in the sequence is greater than Q, otherwise they will not be able to attain full credit.


## 3. Grade on Sequence Completion
Summary: **Overall score is 0 if sequence is incomplete, and 1 once sequence is complete.**

Detail: Score = 0.0 until sequence is completed, at which point the grade is 1.0 . This policy is designed to encourage topic mastery and full sequence completion.

## 4. Engine grade
Summary: **Grading policy determined by engine.**

