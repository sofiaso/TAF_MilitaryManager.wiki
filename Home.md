**# Test Strategy **
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Stages | When | Where | How | Responsible persons | Notes
-- | -- | -- | -- | -- | --
Testing requirements | Unavailable |   |   | QA team | There are no written requirements. Only user stories can be used instead.
Code review | On pull-request, on demand | GitHub | GitFlow, Code Conventions | Dev team | Pull-requests must be approved at least by 2 teammates.
Static code analysis | Per each realize | Locally / GitHub repo | Manual code analizing | Dev team, QA team | It should be performed by ATQC and provide results to Dev team.
Unit testing | Regression testing after each code pushing to repo | Locally / On CI server | Run locally in VisualStudio or automatically with CI functionality. | Dev team | CI server should be deployed
Integration testing | Regression testing after each code pushing to repo | Locally / QA  environment | API tests in VisualStudio with PlayWright | QA team | API tests based on checklist
UI-testing | Scheduled daily regression testing.On demand testing. | Locally / QA  environment | UI tests with PlayWright according to user stories in JIRA | QA team | PlayWright based on checklist tests.OS: Windows.Browser: Chrome(Chromium?)Reporting: must be clarified
Deployment |   | Locally |   | Dev team | Deploy manually
Retesting | On demend after every fixed bug | Locally / QA  environment | Using all types of tests | QA team | Each bug that was founded and fixed should be retested (until the end of the sprint).
Acceptance testing | Before each release | QA environmet | According to the tasks in JIRA | QA team | Each developed feature should be tested

<!--EndFragment-->
</body>
</html>
