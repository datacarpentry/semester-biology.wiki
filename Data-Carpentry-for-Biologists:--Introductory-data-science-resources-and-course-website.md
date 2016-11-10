# Fork our course: A semester-long Data Carpentry course for biologists

*This is post is co-authored by [Zack Brym](http://zackbrym.weecology.org/) and
Ethan White*

Over the last year and a half we've been actively developing a semester-long
Data Carpentry course designed to be integrated into existing graduate and
undergraduate curricula.

[Data Carpentry for Biologists](http://www.datacarpentry.org/semester-biology/)
contains teaching materials for teaching scientists how to work with data
better. It includes introductions to data management and databases, data
manipulation and analysis, and data visualization. In short, it covers the same
general types of material as a 2-day
[Data Carpentry workshop](http://www.datacarpentry.org/workshops/), but the
materials are designed around a full length university course instead of a
workshop. The material uses R and SQLite, and we have some materials for Python
as well. The examples and exercises focus on biological questions and
working with real data. There is an emphasis on using best practices to produce
reusable and reproducible data analysis.


### Active-learning Teaching Materials

Computing is best learned through actively working on problems but just diving
in to computing is challenging for most scientists. This course is designed
around this by combining short live coding introductions to concepts, followed
by the students immediately working on a related exercise and then additional
exercises later. This follows the "I do", "We do", "You do" approach to teaching
these concepts, which leverages the benefits of
[active-learning](https://en.wikipedia.org/wiki/Active_learning) and
[flipped classrooms](http://www.datacarpentry.org/semester-biology/about/flipped-classes/)
without leaving students who are less comfortable with the material feeling lost
The bulk of class time is spent working on
[assigned exercises](http://www.datacarpentry.org/semester-biology/assignments/)
with the instructor moving around the room helping guide students through things
they don't understand and engaging with students who are thinking about more
advanced applications of what they've learned.

This approach is the result of lots of reading and Ethan's experiences teaching
this and related courses over the last 6 years at both Utah State University and
the University of Florida. It seems to work well for both students that get the
material easy and those that find it more challenging. We've also tried to make
these materials as
[useful as possible for self-guided students](http://www.datacarpentry.org/semester-biology/START-for-self-guided-students/).


### Open course development

Software Carpentry and Data Carpentry have shown how powerful collaborative
lesson development can be and we're interested in bringing that to the
university classroom. Therefore we have designed the course materials to be
modular and easy to modify, and the course website easy to clone and set up. All
of the teaching materials and associated website files are openly available at
the
[Data Carpentry for Biologists repository on GitHub](https://github.com/datacarpentry/semester-biology)
under CC-BY and MIT licenses. The course materials are all written in
[Markdown](http://daringfireball.net/projects/markdown/basics) and everything
runs on [Jekyll](http://jekyllrb.com/) on
[GitHub Pages](https://pages.github.com/). Making your own version of the course
should take less than an hour. We've developed documentation for how to
[create your own version of the course](http://www.datacarpentry.org/semester-biology/docs/course/course-customization/)
and how to
[contribute to development](http://www.datacarpentry.org/semester-biology/docs/). Exercises
and assignments are modular and changing exercises and assignments simply
involves reordering items in a list. Adding new exercises involves creating them
as Markdown files and then adding them to the list of exercises for an assignment.


## Get Involved

If you teach, or want to teach, a course like this, we'd love to get you
involved. Here are some useful links for getting started.

- [I want to teach the course](http://www.datacarpentry.org/semester-biology/docs/course/course-customization/).
- [I have some feedback](http://www.datacarpentry.org/semester-biology/docs/course/contributing/).
- [I want to contribute to the project](http://www.datacarpentry.org/semester-biology/docs/course/contributing/).


We want you to make getting involved as easy as possible. We've worked hard to
provide documentation and help resources for students and instructors. Students
can find all they need to know at our
[student start guide](http://www.datacarpentry.org/semester-biology/START-for-self-guided-students/). Instructors
have access to
[course content and site design documentation](http://www.datacarpentry.org/semester-biology/docs/).

If your having trouble finding something or getting something to work, or simply
have some feedback about the course please [apen a new issue at GitHub](https://github.com/datacarpentry/semester-biology/issues/new)
or [send us an email](mailto:datacarpentrysemester@weecology.org).