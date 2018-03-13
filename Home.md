Welcome to the A-B-Testing-Udacity wiki. Here I will describe the analysis I did on the final project. The answers were verified in the quiz page of the course.

# Problem Formulation

Suppose there are two options on a course overview page students can click:

- **start free trial:** _Students will be asked to enter their credit card information, and then they will be enrolled in a free trial for the paid version of the course. After 14 days, they will automatically be charged unless they cancel first._

- **access course materials:** _Students will be able to view the videos and take the quizzes for free, but they will not receive a verified certificate._

In this experiment we tested the following change: Students who clicked "start free trial" were asked how many hours per week will dedicate to the course. If the student indicated 5 or more, they would be taken through the checkout process as usual. Else, a warning would appear indicating that courses usually requires more time. At this point, the student would have the option to continue enrolling in the free trial, or access the course materials for free instead. [This screenshot](https://drive.google.com/file/d/0ByAfiG8HpNUMakVrS0s4cGN2TjQ/view) shows what the experiment looks like.

The hypothesis was that this might set clearer expectations for students upfront, thus reducing the number of frustrated students who left the free trial because they didn't have enough time, without significantly reducing the number of students to continue past the free trial and eventually complete the course.

The unit of diversion is a cookie, although if the student enrolls in the free trial, they are tracked by user-id from that point forward. The same user-id cannot enroll in the free trial twice.
