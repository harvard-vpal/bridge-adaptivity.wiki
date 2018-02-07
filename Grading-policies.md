As student enters a collection and progresses through activities, the bridge calculates a total score for the sequence, that is between 0.0 and 1.0 . This score is passed back to the LMS as the percentage grade for the LTI component. The grading policies that are currently available for instructors to use are described below:

## 1. Points Earned
Let a_i denote the points available for the i'th activity in the sequence. Let e_i denote the student's points earned for the i'th activity in the sequence. Let Q, the threshold (a configurable parameter) be a positive integer. Then the sequence score is sum(e_i)/(max(Q,sum_i(a_i)). The effect of Q, a "minimum available points threshold" is to encourage students to keep doing problems in the sequence until the sum of the available points in the sequence is greater than Q, otherwise they will not be able to attain full credit.

## 2. Trials Count


## 3. Grade on Sequence Completion
Score = 0.0 until sequence is completed, at which point the grade is 1.0 . This policy is designed to encourage topic mastery and full sequence completion.