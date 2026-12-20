# KQL Basics – Beginner to Practical

A beginner-friendly guide to learning Kusto Query Language (KQL) through practical examples and real-world SOC scenarios.

The objective is to help beginners understand KQL operators, write queries independently, and develop foundational SIEM investigation skills using Microsoft Sentinel.

---

# 1. Learning Objectives

By completing this guide, you will learn to:

- Understand basic KQL operators and functions.
- Filter and select relevant log records.
- Sort and identify unique records.
- Perform basic aggregations and calculations.
- Create calculated columns and apply conditions.
- Work with time-based filters.
- Build practical queries for SOC investigations.

---

# 2. Introduction to KQL

## 2.1 What is KQL?

Kusto Query Language (KQL) is a query language developed by Microsoft to retrieve and analyse data stored in different tables.

It is commonly used to work with logs, events, and other data.

## 2.2 Where is KQL Used?

KQL is used in different Microsoft platforms, including:

- Microsoft Sentinel
- Azure Monitor
- Log Analytics
- Microsoft Defender XDR

## 2.3 Why is KQL Important for SOC Analysts?

SOC analysts use KQL to retrieve and analyse security logs during investigations.

It helps analysts filter events, identify suspicious activities, understand the sequence of events, and correlate information from different log sources.

---

# 3. Topics Covered – KQL Operators and Functions

This section introduces 15 essential KQL operators and functions with syntax, practical examples, and explanations.

All examples use Microsoft Sentinel log tables wherever applicable.

---

# Topic 1: Filtering and Selecting Data

## 1.1 where – Filter Records

**Purpose:**

Filters records based on specified conditions. Only records matching the condition are returned.

**Syntax:**

```kql
TableName
| where ColumnName == "Value"
```

**Practical Example: Find failed sign-in attempts**

```kql
SigninLogs
| where ResultType != "0"
```

**Explanation:**

- `SigninLogs`: Authentication log table.
- `where`: Applies a filtering condition.
- `ResultType != "0"`: Returns unsuccessful sign-in attempts.

**SOC Use Case:** Identify failed authentication attempts during an investigation.

## 1.2 project – Select Columns

**Purpose:**

Displays only the required columns from the input dataset.

**Syntax:**

```kql
TableName
| project Column1, Column2, Column3
```

**Practical Example: Display important sign-in details**

```kql
SigninLogs
| project TimeGenerated, UserPrincipalName, IPAddress, ResultType
```

**Explanation:**

- `TimeGenerated`: Event timestamp.
- `UserPrincipalName`: User account.
- `IPAddress`: Source IP address.
- `ResultType`: Authentication result.

**SOC Use Case:** Display only relevant fields during an authentication investigation.

## 1.3 project-away – Remove Columns

**Purpose:**

Removes specified columns while retaining all other columns.

**Syntax:**

```kql
TableName
| project-away Column1, Column2
```

**Practical Example:**

```kql
SigninLogs
| project-away TenantId, OperationName, Category
```

**Explanation:**

Removes the specified columns from the query output while retaining the remaining fields.

**SOC Use Case:** Remove unnecessary fields to make investigation results easier to review.

---

# Topic 2: Sorting and Identifying Records

## 2.1 sort – Sort Records

**Purpose:**

Arranges records in ascending or descending order based on a specified column.

**Syntax:**

```kql
TableName
| sort by ColumnName asc
```

Or:

```kql
TableName
| sort by ColumnName desc
```

**Practical Example: Display the latest sign-in events first**

```kql
SigninLogs
| sort by TimeGenerated desc
```

**Explanation:**

- `desc`: Descending order (newest first).
- `asc`: Ascending order (oldest first).

**SOC Use Case:** Review the most recent security events during an incident investigation.

## 2.2 take – Limit Results

**Purpose:**

Returns a specified number of records from the input dataset.

**Syntax:**

```kql
TableName
| take Number
```

**Practical Example: Display the latest 10 sign-in events**

```kql
SigninLogs
| sort by TimeGenerated desc
| take 10
```

**Explanation:**

First, records are sorted by timestamp. Then the query returns only 10 records.

**SOC Use Case:** Quickly review a limited number of recent events.

## 2.3 distinct – Find Unique Values

**Purpose:**

Returns unique values from one or more specified columns, eliminating duplicate combinations.

**Syntax:**

```kql
TableName
| distinct ColumnName
```

**Practical Example: Identify unique source IP addresses**

```kql
SigninLogs
| distinct IPAddress
```

**Practical Example: Identify unique user and IP combinations**

```kql
SigninLogs
| distinct UserPrincipalName, IPAddress
```

**SOC Use Case:** Identify unique IP addresses or accounts involved in security events.

---

# Topic 3: Counting and Aggregation

## 3.1 count – Count Records

**Purpose:**

Returns the total number of records in the input dataset.

**Syntax:**

```kql
TableName
| count
```

**Practical Example: Count failed sign-in attempts**

```kql
SigninLogs
| where ResultType != "0"
| count
```

**Explanation:**

Filters unsuccessful sign-in records and counts the matching events.

**SOC Use Case:** Measure the volume of failed authentication attempts.

## 3.2 dcount – Count Unique Values

**Purpose:**

Calculates the approximate number of distinct values in a specified column.

**Syntax:**

```kql
TableName
| summarize dcount(ColumnName)
```

**Practical Example: Count unique source IP addresses**

```kql
SigninLogs
| summarize UniqueIPs = dcount(IPAddress)
```

**Explanation:**

If an IP address appears 100 times but there are only 8 unique IP addresses, `dcount()` returns approximately 8.

**SOC Use Case:** Identify the approximate number of unique IP addresses involved in authentication activity.

## 3.3 summarize – Aggregate Records

**Purpose:**

Groups records based on specified columns and performs calculations such as count, sum, average, and distinct count.

**Syntax:**

```kql
TableName
| summarize AggregationFunction() by ColumnName
```

**Practical Example: Count failed sign-ins per user**

```kql
SigninLogs
| where ResultType != "0"
| summarize FailedAttempts = count() by UserPrincipalName
```

**Explanation:**

- `summarize`: Groups records and performs aggregation.
- `count()`: Counts records in each group.
- `by UserPrincipalName`: Groups records by username.
- `FailedAttempts`: Names the calculated output column.

**SOC Use Case:** Identify accounts experiencing repeated authentication failures.

**Another Example: Find users with more than 5 failed attempts**

```kql
SigninLogs
| where ResultType != "0"
| summarize FailedAttempts = count() by UserPrincipalName
| where FailedAttempts > 5
```

---

# Topic 4: Calculated Columns and Conditions

## 4.1 extend – Create New Columns

**Purpose:**

Creates new calculated columns or adds values to existing records.

**Syntax:**

```kql
TableName
| extend NewColumn = Expression
```

**Practical Example: Create a sign-in status column**

```kql
SigninLogs
| extend SignInStatus = iff(ResultType == "0", "Success", "Failure")
| project UserPrincipalName, IPAddress, SignInStatus
```

**Explanation:**

- `extend`: Creates a new column.
- `SignInStatus`: Name of the new column.
- `iff()`: Evaluates the condition and returns the appropriate value.

**SOC Use Case:** Create readable classifications for security events.

## 4.2 iff – Conditional Expression

**Purpose:**

Evaluates a condition and returns one value if true and another value if false.

**Syntax:**

```kql
iff(Condition, TrueValue, FalseValue)
```

**Practical Example: Classify authentication results**

```kql
SigninLogs
| extend Status = iff(ResultType == "0", "Success", "Failure")
| project UserPrincipalName, ResultType, Status
```

**Explanation:**

- If `ResultType == "0"`, returns `Success`.
- Otherwise, returns `Failure`.

**SOC Use Case:** Quickly classify authentication events based on their result.

## 4.3 case – Evaluate Multiple Conditions

**Purpose:**

Evaluates multiple conditions and returns the result associated with the first matching condition.

**Syntax:**

```kql
case(
    Condition1, Result1,
    Condition2, Result2,
    DefaultResult
)
```

**Practical Example: Classify sign-in results**

```kql
SigninLogs
| extend Status = case(
    ResultType == "0", "Success",
    ResultType == "50053", "Account Locked",
    ResultType == "50126", "Invalid Credentials",
    "Other Failure"
)
| project UserPrincipalName, ResultType, Status
```

**Explanation:**

- First condition identifies successful sign-ins.
- Second condition identifies account lockouts.
- Third condition identifies invalid credentials.
- Default value classifies all other results.

**SOC Use Case:** Categorize authentication events into meaningful investigation groups.

---

# Topic 5: Time-Based Filtering

## 5.1 ago() – Relative Time Filtering

**Purpose:**

Calculates a datetime relative to the current UTC time.

**Syntax:**

```kql
ago(TimePeriod)
```

**Practical Example: Find events from the last 24 hours**

```kql
SigninLogs
| where TimeGenerated > ago(24h)
```

**Explanation:**

Returns events generated within the last 24 hours.

**Common Time Expressions:**

| Expression | Meaning |
|---|---|
| `ago(1h)` | Last 1 hour |
| `ago(24h)` | Last 24 hours |
| `ago(7d)` | Last 7 days |
| `ago(30d)` | Last 30 days |
| `ago(15m)` | Last 15 minutes |

**SOC Use Case:** Investigate recent authentication or security events.

## 5.2 between – Filter Within a Range

**Purpose:**

Filters records whose values fall within a specified range, including both boundaries.

**Syntax:**

```kql
TableName
| where ColumnName between (StartValue .. EndValue)
```

**Practical Example: Find events from the last 24 hours**

```kql
SigninLogs
| where TimeGenerated between (ago(24h) .. now())
```

**Explanation:**

- `ago(24h)`: Starting time.
- `now()`: Current time.
- `between`: Includes values within the specified range.

**SOC Use Case:** Investigate security events within a defined time window.

## 5.3 datetime – Define Specific Dates

**Purpose:**

Represents date and time values in KQL.

**Syntax:**

```kql
datetime(YYYY-MM-DD HH:MM:SS)
```

**Practical Example: Find events after a specific date**

```kql
SigninLogs
| where TimeGenerated > datetime(2026-12-01)
```

**Practical Example: Find events between specific dates**

```kql
SigninLogs
| where TimeGenerated >= datetime(2026-12-01)
| where TimeGenerated < datetime(2026-12-08)
```

**Explanation:**

Returns events from December 1 through December 7, 2026.

**SOC Use Case:** Investigate events during a specific incident period.

---

# 4. Practical Exercises

Practice the following exercises using the KQL operators and functions covered in this guide.

Try to write each query independently before checking other references.

## Exercise 1: Filtering and Selecting Data

1. Display successful sign-in attempts.
2. Display failed sign-in attempts.
3. Display only UserPrincipalName, IPAddress, and TimeGenerated.
4. Remove unnecessary columns from the output.
5. Find failed sign-ins and display the username, IP address, and timestamp.

## Exercise 2: Sorting and Identifying Records

1. Display the latest 20 sign-in events.
2. Display the oldest 10 sign-in events.
3. Identify unique usernames.
4. Find unique IP addresses associated with failed sign-ins.
5. Display the latest 5 failed sign-in events.

## Exercise 3: Counting and Aggregation

1. Count the total number of sign-in events.
2. Calculate the number of unique users.
3. Count failed sign-in attempts for each user.
4. Identify unique IP addresses used by each user.
5. Find users with more than 10 failed sign-in attempts.

## Exercise 4: Calculated Columns and Conditions

1. Create a new column to identify successful and failed sign-ins.
2. Use `iff()` to classify authentication results.
3. Use `case()` to classify different sign-in results.
4. Create a column combining username and IP address.
5. Identify sign-ins from a specific IP address as Trusted or Untrusted.

## Exercise 5: Time-Based Filtering

1. Find sign-in events from the last 1 hour.
2. Find failed sign-ins from the last 7 days.
3. Find events from the last 30 days.
4. Retrieve sign-in events between two specific dates.
5. Find successful sign-ins from the last 24 hours.

---

# 5. Real-World SOC Scenarios

This section includes practical investigation queries using the operators covered in this guide.

## Scenario 1: Identify Repeated Failed Sign-ins

**Objective:** Find users with more than 10 failed sign-in attempts in the last 24 hours.

**Investigation Query:**

```kql
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize FailedAttempts = count() by UserPrincipalName
| where FailedAttempts > 10
| sort by FailedAttempts desc
```

**What to investigate:**

- Which accounts have repeated failures?
- Are failures concentrated on a particular account?
- Could the activity indicate password guessing or brute-force attempts?

## Scenario 2: Identify Multiple IP Addresses Used by Users

**Objective:** Find users accessing accounts from more than 5 unique IP addresses in the last 7 days.

**Investigation Query:**

```kql
SigninLogs
| where TimeGenerated > ago(7d)
| summarize UniqueIPs = dcount(IPAddress) by UserPrincipalName
| where UniqueIPs > 5
| sort by UniqueIPs desc
```

**What to investigate:**

- Which accounts have activity from multiple IP addresses?
- Are the IP addresses expected for the user's activity?
- Are there any suspicious IP addresses?

## Scenario 3: Identify Multiple Users Targeted by One IP

**Objective:** Find IP addresses generating failed sign-in attempts against multiple users.

**Investigation Query:**

```kql
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize
    FailedAttempts = count(),
    TargetedUsers = dcount(UserPrincipalName)
    by IPAddress
| where FailedAttempts > 10 and TargetedUsers > 3
| sort by FailedAttempts desc
```

**What to investigate:**

- Is one IP address targeting multiple accounts?
- Are the attempts occurring within a short period?
- Could the activity indicate possible password spraying?

## Scenario 4: Review Recent Successful Sign-ins

**Objective:** Display the latest 20 successful sign-in events.

**Investigation Query:**

```kql
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType == "0"
| project
    TimeGenerated,
    UserPrincipalName,
    IPAddress,
    AppDisplayName
| sort by TimeGenerated desc
| take 20
```

**What to investigate:**

- Are there unfamiliar source IP addresses?
- Are users accessing unexpected applications?
- Are there unusual authentication patterns?

**Note:** These queries help identify potentially suspicious activity. Further investigation is required before confirming an incident.

---

# 6. Key Takeaways

After completing this guide, beginners should understand:

| Operator / Function | Purpose |
|---|---|
| `where` | Filter records |
| `project` | Select columns |
| `project-away` | Remove columns |
| `sort` | Sort records |
| `take` | Limit results |
| `distinct` | Find unique values |
| `count` | Count records |
| `dcount` | Count approximate unique values |
| `summarize` | Group and aggregate records |
| `extend` | Create calculated columns |
| `iff` | Evaluate one condition |
| `case` | Evaluate multiple conditions |
| `ago()` | Calculate relative time |
| `between` | Filter within a range |
| `datetime` | Represent date and time |

After completing these topics, readers should be able to:

- Filter and select relevant log records.
- Sort and identify unique records.
- Count and aggregate security events.
- Create calculated columns and apply conditional logic.
- Perform time-based filtering.
- Combine multiple operators to investigate basic SOC scenarios.

The main objective is to understand how each operator works and how multiple operators can be combined to analyse log data.

---

# 7. Next Steps

After completing the beginner-level topics and exercises, move to Intermediate KQL.

The next module will cover:

1. `join` – Combine data from multiple tables.
2. `union` – Combine records from different tables.
3. `parse_json()` – Extract information from JSON fields.
4. `mv-expand` – Expand dynamic arrays into individual records.
5. `let` – Create reusable variables.
6. Advanced aggregations – Perform more detailed analysis using aggregation functions.

**Next Module:** Intermediate KQL – Practical Queries and SOC Investigation Scenarios.

---

*Learning approach: Understand the syntax, execute the query, examine the output, and modify the conditions to explore different results.*
