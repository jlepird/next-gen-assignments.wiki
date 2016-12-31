This page provides an overview of how developer's edits ultimately reach the end user. The diagram below shows the development ecosystem:

![Talent Marketplace Development Ecosystem](https://github.com/jlepird/next-gen-assignments/blob/master/docs/dev_cycle_chart.png)

We'll now provide a brief overview of the purpose of each of the tools. 

#### Github
Github synchronizes development work across multiple developers. The code displayed [here](https://github.com/jlepird/next-gen-assignments) is the most up-to-date version available. Each developer has a copy of this code on his/her computers. 
Developers update their local copy by running `git pull` and can post their changes with `git push`. 

Git also provides numerous other functions, for example, [development statistics](https://github.com/jlepird/next-gen-assignments/graphs/contributors) and this wiki.

#### Travis CI (Continuous Integration)
Travis serves three purposes:

1. It verifies the code currently displayed on Github by running unit tests. These unit tests are automated verification of the code and are housed in the [tests/](https://github.com/jlepird/next-gen-assignments/tree/master/tests) folder. These unit tests are summarized by the [`phpunit.xml.dist`](https://github.com/jlepird/next-gen-assignments/blob/master/phpunit.xml.dist) file.
2. It calculates code coverage statistics of those unit tests (see Codecov below). 
3. It updates the page served on [cloud.gov](https://cloud.gov).

When Github gets new code, it notifies Travis to trigger a build. The build is a set of scripts controlled by the [`.travis.yml`](https://github.com/jlepird/next-gen-assignments/blob/master/.travis.yml) file, which accomplishes the above steps. 

The [![Build Status](https://travis-ci.org/jlepird/next-gen-assignments.png)](https://travis-ci.org/jlepird/next-gen-assignments) icon on the README file comes from Travis. When all unit tests pass, the icon appears green. If any unit tests fail, the icon will turn red.

#### Codecov
Codecov is a service that evaluates the effectiveness of the unit tests run by Travis. As Travis runs the unit tests, it calculates which lines of code the unit tests are verifying and which ones are not. It then reports these statistics to Codecov, which provides an easy-to-use interface to see which lines of code are unverified. 

The flair [![codecov](https://codecov.io/gh/jlepird/next-gen-assignments/branch/master/graph/badge.svg)](https://codecov.io/gh/jlepird/next-gen-assignments) comes from Codecov, and displays the percentage of source lines of code covered by unit tests. Ideally, this number should be 100%. 

#### Cloud.gov
[Cloud.gov](https://cloud.gov) is the website host. After Travis uploads the latest source code, cloud.gov follows the instructions in the [`manifest.yml`](https://github.com/jlepird/next-gen-assignments/blob/master/manifest.yml) file to set up the website. It then serves the website at [https://af-talent-marketplace.app.cloud.gov/login.php](https://af-talent-marketplace.app.cloud.gov/login.php). 

While serving webpages, cloud.gov also provides summary statistics to NewRelic. 

#### New Relic
New Relic listens to the data provided by cloud.gov as it serves webpages. Every time a user clicks on a link on the page, this trigger is sent to New Relic. New Relic then compiles these data and provides comprehensive statistics about website use.