# Poonam Mishra
## Short Bio

I am a second year undergraduate from BITS Pilani, India pursuing my majors in M.Sc Chemistry and B.Tech Mechanical. I do programming as a hobby, and every time I do it I get awed by the tons of things that could be done in the field of computing! My major interest lies in backend development, addressing testing issues and learning new frameworks.

## Profile Links

[Gmail](poonammishra24398@gmail.com) |  [GitHub](https://github.com/mish24) | [Facebook]()

## GSoC17 Project Proposal

For GSoC 2017 with Systers, I am working on the Automation Testing project. This will also include writing the unit tests, compatibility (cross browser supports) updates, functional and redirection tests, and finally security tests for the project [MACC](https://github.com/systers/MACC). The project is undergoing extensive development this time, form the frontend and the backend point of view! And my work is to make the development as Test driven as possible, helping create a smooth flow for the working, and reporting issues and bugs as early as possible before we present any software to the users.

### Weekly Status Report for Week 1 (May 30 - June 05)

1. **What have you accomplished this week (list specific items accomplished)?**

The first week for me was mostly about understanding the collaboration between MACC and AUT teams, and how things work and understanding how we have to open the Pull Requests and give the updates. Moving on to the development and testing part, I have mostly done the following works

* This year we decided to try out `Pytest` for the purpose of both automated and unit testing. It's much more pythonic and easier to understand, the libraries are amazingly channelised. I finalised all the libraries I need to use for the project, along with deciding how the directories must be placed. 

* Second most important thing was creating the conftest file for the tests. This specialises all the configurations necessary for running the tests.

* I learnt about using fixtures and wrote tests for setup for the project and checking whether the connection is established properly.

2. **What issues or roadblocks have you encountered this week?**

* The first roadblock I faced was to decide the changes in the timeline because of the collaboration issues. This required a bit of editing of the timeline I proposed.

* It took me some time to understand markers and fixtures for the tests written. The fixtures for the negative tests were pretty new to me, and I decided to postpone the work for sometime and divide my time for the automated tests.

3. **Have they been resolved, and if so, how?**

* Yes! The problems have been solved, It needed a lot StackOverflow for the guidance. I asked my mentors for the fixtures and the progress is still ongoing.

4. **Do any of the issues or roadblocks still exist and what steps have been taken to resolve them?**

No, the issues are constantly addressed and the roadblocks have also been address by my mentors and admins!

5. **Is further assistance necessary to resolve existing issues?**

No further assistance is required.

6. **What do you plan to accomplish next week?**

Next week is basically writing the tests for the dashboard page, open up new issues and write the basic redirection unit tests for the project. We also had to get the codebase cleaned up (both code and syntax wise) and ready for writing further tests, mostly PEP8 suport.

7. **How does your progress compare to your project schedule?**

The work is going smoothly, I have edited my timeline a bit. And the mentors were also informed all the time about the updates.

***
### Weekly Status Report for Week 2 (June 06 - June 12)
1. **What have you accomplished this week (list specific items accomplished)?**

A new week, new enthusiasm after the weekend! I learned some new things this week, with a lot of focus on understanding basics.

*  This week was really fun, for I had a lot of creativity used to understand what a [geckodriver](http://toolsqa.com/selenium-webdriver/how-to-use-geckodriver/) is, what's its importance for the automated tests, and how is this different from using Firefox in Windows. So, Linux uses a driver ( like Gecko and Chromium ) to start their browsers. I had a in-depth understanding of what these drivers are, and how does Selenium recognize the browser with these. 

* The coding part - the primitive automated tests! While my developer friends were revamping the website design, I thought it would be a great idea to test the front-end functionalities while the work is ongoing. This included writing tests for headers, footers and the dashboard page :)

2. **What issues or roadblocks have you encountered this week?**

The main problem was setting up the correct Selenium version along with the geckodriver and the Ubuntu version compatibility. 

3. **Have they been resolved, and if so, how?**

A bit of googling resolved the issue.

4. **Do any of the issues or roadblocks still exist and what steps have been taken to resolve them?**

No roadblocks exist anymore with regards to the functional testing setup.

5. **Is further assistance necessary to resolve existing issues?**

No. 

6. **What do you plan to accomplish next week?**

Next week I plan to write the tests for models and start with the intermediate level unit testing

7. **How does your progress compare to your project schedule?**

The work is on schedule, with a few interchanges in the deadlines.

***
### Weekly Status Report for Week 3 (June 13 - June 19)
1. **What have you accomplished this week (list specific items accomplished)?**

* This week my major focus was on intermediate level unit testing. This involved writing unit tests for the major models - users, Pcuser, Pcsa posts etc. This is done via defining a set up function which initiated all the information required to create models. After that, there are a bunch of assertion statements which just check whether what we want as to show to users as a developer is what's shown or not.

* There are not only correct assertions to be made, sometimes we need to see that there are no redundant values in the database, for the sake of which we count a specific types of objects made, or assert negatives and then prove that they are still not there.

* Hence all in all, I wrote positive, negative and redundancy tests for the Django based user models, expanded them to Pcuser and Pcsapost models as well. 

2. **What issues or roadblocks have you encountered this week?**

My third week had the major number of roadblocks - for there was an update to be performed related to the Django version, and hence the field types of the new models would lead to the entire change in how the database exists.

3. **Have they been resolved, and if so, how?**

No, the issue still persists and I am also contributing to solve the problems in the upgrades. For this purpose, I moved to work with the MACC people more specifically this week just to work with the updates and follow a test driven development approach while we're moving the project to a new version.

4. **Do any of the issues or roadblocks still exist and what steps have been taken to resolve them?**

The same roadblock still exists to some extent, but we're constantly addressing it!

5. **Is further assistance necessary to resolve existing issues?**

My mentors and [admin](https://github.com/MeepyMay) are really helpful and almost always available to clear the doubts I get.

6. **What do you plan to accomplish next week?**

Intermediate functional testing along with all the redirection tests, checking the status codes.

7. **How does your progress compare to your project schedule?**

The work was slower and a bit behind the schedule. But I am sure once the upgrade has been made, our work will become much faster.

***
### Weekly Status Report for Week 4 (June 20 - June 26)
1. **What have you accomplished this week (list specific items accomplished)?**

TBD

2. **What issues or roadblocks have you encountered this week?**

TBD

3. **Have they been resolved, and if so, how?**

TBD

4. **Do any of the issues or roadblocks still exist and what steps have been taken to resolve them?**

TBD

5. **Is further assistance necessary to resolve existing issues?**

TBD

6. **What do you plan to accomplish next week?**

TBD

7. **How does your progress compare to your project schedule?**

TBD

***