For every user story there is a need for at least 3 automated tests, categorized into 3 types;

* A "Sunny day test" a testcase that tests valid, expected inputs to verify a system works under normal, error-free conditions.
* A "Rainy day test" a testcase that tests edge cases, errors, and adverse conditions rather than ideal ("sunny day") scenarios.
* An Abuse / Security test in which you test against hacking attempts like cross-site-scripting and SQL-injection attempts.

Every test should also be ran in 3 different browsers;

* Chome
* Firefox
* Safari

Every test should also be tested against different screenwidths;

* < 600px wide (Mobile)
* < 900px wide (Tablet portrait mode)
* < 1200px wide (Tablet landscape mode)
* < 1800px wide (Normal monitors)
* \> 1800px wide (Widescreen monitors)