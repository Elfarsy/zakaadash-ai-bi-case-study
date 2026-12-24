# User Stories

Generic examples written for this portfolio.

## US-01: Check what the system understood

**As a** business owner, **I want** to see how my file was read, **so that** I can fix a mistake before it reaches a chart.

```gherkin
Scenario: A column type is wrong
  Given I uploaded a spreadsheet
  When "order_date" was read as text
  Then I can change its type to date
  And the preview updates immediately

Scenario: The file cannot be read
  Given I uploaded a damaged or password-protected file
  Then I see the reason in plain language
  And nothing is added to my datasets
```

## US-02: Accept or skip a cleaning step

**As an** operations manager, **I want** to approve each fix, **so that** I know why my numbers changed.

```gherkin
Scenario: Accept a suggestion
  Given the system suggests merging two branch names
  When I accept
  Then the affected rows are updated in my dataset
  And the original file is unchanged
  And the step appears in the history with an undo option
```

## US-03: Ask a question in Arabic

**As a** business owner, **I want** to ask in my own words, **so that** I do not need to learn a tool.

```gherkin
Scenario: The question is clear
  When I ask "أنهي فرع مبيعاته قلت الشهر ده؟"
  Then I see how the question was understood
  And I see a one-sentence answer and a chart
  And I can see the rows behind the answer

Scenario: The question is ambiguous
  When I ask "أحسن منتج"
  Then I am asked whether "best" means revenue or quantity

Scenario: The data cannot answer
  When I ask about profit and my file has no cost column
  Then I am told that cost data is missing
  And no number is invented
```

## US-04: Get told when something changes

**As an** operations manager, **I want** an alert on an important number, **so that** I do not have to check it daily.

```gherkin
Scenario: The threshold is crossed
  Given an alert for revenue falling more than 10% week over week
  When it falls by 12%
  Then I receive one alert with the change and a link to the data
  And I am not alerted again for the same drop
```
