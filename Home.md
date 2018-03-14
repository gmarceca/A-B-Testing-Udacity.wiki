Welcome to the A-B-Testing-Udacity wiki. Here I will describe the analysis I did on the final project. The answers were verified in the quiz page of the course.

# Problem Formulation

Suppose there are two options on a course overview page students can click:

- **start free trial:** _Students will be asked to enter their credit card information, and then they will be enrolled in a free trial for the paid version of the course. After 14 days, they will automatically be charged unless they cancel first._

- **access course materials:** _Students will be able to view the videos and take the quizzes for free, but they will not receive a verified certificate._

In this experiment we tested the following change: Students who clicked "start free trial" were asked how many hours per week will dedicate to the course. If the student indicated 5 or more, they would be taken through the checkout process as usual. Else, a warning would appear indicating that courses usually requires more time. At this point, the student would have the option to continue enrolling in the free trial, or access the course materials for free instead. [This screenshot](https://drive.google.com/file/d/0ByAfiG8HpNUMakVrS0s4cGN2TjQ/view) shows what the experiment looks like.

The hypothesis was that this might set clearer expectations for students upfront, thus reducing the number of frustrated students who left the free trial because they didn't have enough time, without significantly reducing the number of students to continue past the free trial and eventually complete the course.

The unit of diversion is a cookie, although if the student enrolls in the free trial, they are tracked by user-id from that point forward.

# Experiment Design

## Metric Choice
Possible metrics (absolute practical significance level in parenthesis):

-  **Number of cookies:** number of unique cookies to view the course overview page. (dmin=3000)
-  **Number of user-ids:** number of users who enroll in the free trial. (dmin=50)
-  **Number of clicks:** number of unique cookies to click the "Start free trial" button (which happens before the free trial screener is trigger). (dmin=240)
-  **Click-through-probability:** number of unique cookies to click the "Start free trial" button divided by number of unique cookies to view the course overview page. (dmin=0.01)
-  **Gross conversion:** number of user-ids to complete checkout and enroll in the free trial divided by number of unique cookies to click the "Start free trial" button. (dmin= 0.01)
-  **Retention:** number of user-ids to remain enrolled past the 14-day boundary (and thus make at least one payment) divided by number of user-ids to complete checkout. (dmin=0.01)
-  **Net conversion:** number of user-ids to remain enrolled past the 14-day boundary (and thus make at least one payment) divided by the number of unique cookies to click the "Start free trial" button. (dmin= 0.0075)

### Invariant Metrics Selected

- **Number of cookies:** this is not expected to change since the warning message appears after sign-in in the home page.

- **Number of clicks:** this is not expected to change since the warning message appears after click the "Start free trial" button.

- **Click-through-probability:** the same argument as the ones mentioned before.

### Evaluation Metrics Selected

- **Gross conversion:** this is sensible by definition to the change we are testing.

- **Net conversion:** this is essential to track since we want to test in the end if students, after reading the warning message, find clearer expectations on the course and so reducing the number of frustrated students.

## Measuring Standard Deviation (SD)

[This spreadsheet](https://docs.google.com/spreadsheets/d/1MYNUtC47Pg8hdoCjOXaHqF-thheGpUshrFA21BAJnNc/edit#gid=0) contains rough estimates of the baseline values for each metric on a sample size of 40000 cookies per day.

To estimate the SD analytically, we first need to make an assumption on the distribution behind each metric. For the ones considered, we can assume they follow a binomial distribution since there are just two outcomes: students enroll after clicking or not.

The std formula for the binomial is:

<img src="https://latex.codecogs.com/gif.latex?SD&space;=&space;\sqrt{\frac{p(1-p)}{N}}\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;(1)" title="SD = \sqrt{\frac{p(1-p)}{N}}\ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ (1)" /></a>

**Net conversion estimate:**

This metric represents the probability that a student who clicked will pay, given by:

<img src="https://latex.codecogs.com/gif.latex?P(pay|click)=\frac{N_{payments}}{N_{clicks}}=0.1093" title="P(pay|click)=\frac{N_{payments}}{N_{clicks}}=0.1093" /></a>

We calculate the number of clicks for 5000 cookies and replace it in the denominator of Eq.(1). We know that for 40000 cookies there are 3200 clicks, so for 5000 we estimate 400 clicks. Then, 

<img src="https://latex.codecogs.com/gif.latex?SD&space;=&space;\sqrt(\frac{0.1093(1-0.1093)}{400})=0.0156" title="SD = \sqrt(\frac{0.1093(1-0.1093)}{400})=0.0156" /></a>
