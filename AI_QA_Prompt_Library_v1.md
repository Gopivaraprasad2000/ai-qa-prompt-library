# AI QA Prompt Library v1

Prompts I use for AI-assisted manual testing, tested on the public demo store practicesoftwaretesting.com (Toolshop). Every output was checked against the live page before use.

---

## 1. Test cases (template v1)

```
Role: You are a senior QA engineer writing manual test cases.

Context:
App: [practicesoftwaretesting.com, Register page, /auth/register]
Fields, all required: first name, last name, DOB (YYYY-MM-DD), country (dropdown), postal code, house number, street, city, state, phone, email, password.
Password rule shown on the page: at least 8 characters, upper and lower case, a number and a symbol.
Observed behavior: the Register button stays enabled; on submit, an error shows under each invalid field.

Task: Write 15 test cases: 4 positive, 7 negative, 4 edge.
Must cover: each field left empty, invalid email (at least 3 formats), duplicate email, each password rule, 8 character boundary, future DOB, spaces only input, an HTML script tag typed into the name fields, accented names (José, Zoë), double click Register.

Constraints:
One condition per test case.
Do not invent exact error messages. If you don't know the text, write "Error shown under [field]".
Every case gets its own test data. Each case that creates an account uses a unique email.
No intro or summary text.

Format: a table with these columns: Test Case ID, Module, Sl.No, Test Scenario, Test Case, Steps to Reproduce, Expected Result, Actual Result, Screenshot, Environment, Test Data.
```

**What changed and why:** My first version only said "mandatory fields and password strength". Both tools missed House number, and GPT gave 12 valid cases out of 15. Listing the real fields and the exact password rule raised that to 14 (GPT) and 15 (Claude). One case still came out vague because the prompt didn't describe what the page does on submit, so I added the "Observed behavior" line.

---

## 2. Bug report

```
Role: You are a QA engineer writing a bug report for a developer.

Facts I observed on [page URL] ([browser, OS]):
- [What the page says or promises]
- [Input 1] gave: [exact result]
- [Input 2] gave: [exact result]
- [Repeatability: same result each time?]

Task: Write one bug report with these fields: Title, Environment, Steps to Reproduce, Expected Result, Actual Result, Severity, Notes.

Constraints: Use only the facts above. Do not guess the cause or suggest a fix.
```

**What changed and why:** Nothing in the output. Because I gave it only observed facts and told it not to guess, it had nothing to invent. I set Severity myself based on business impact, since that is a judgment call, not the AI's.

---

## 3. Test data

```
Role: You are a QA engineer preparing test data.

Context: [page URL]. Fields: [full list with formats, e.g. DOB YYYY-MM-DD]. Rules shown on the page: [exact rules].

Task: For each field give 2 valid, 3 invalid and 2 boundary values.

Columns: Field, Value, Type (Valid, Invalid or Boundary), Reason, Expected on page.

Constraints: Use fake data only. Emails must use example.com. Do not invent validation rules; if a rule is not given above, mark the row "Rule unknown, needs checking". If you need more information, ask before answering.
```

**What changed and why:** My first version left out DOB, City and State, asked for Gmail addresses, and was unclear about what "10 users" meant. The AI didn't ask questions even though I told it to; it guessed rules instead. I tested 3 of its guesses on the live page: the 18+ age rule was real, the 6-digit postal code rejection was real, but "names with numbers are invalid" was wrong (Liam123 was accepted). Lesson: every AI-guessed rule has to be checked on the page.
