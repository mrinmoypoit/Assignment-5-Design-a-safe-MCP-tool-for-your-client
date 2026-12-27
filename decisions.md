# Decisions: Assignment 5

Name: Mrinmoy Poit
Roll: 1524
Repository URL: https://github.com/mrinmoypoit/Assignment-5-Design-a-safe-MCP-tool-for-your-client

## My card

```
Roll 1524
  Client:          faculty_agent
                   An agent used by teachers. It may publish a new notice. It must never delete one. Runs over stdio.
  Constraint:      tiny_answers
                   Every tool result must fit in your token budget (count 4 characters as 1 token).
  Token budget:    300 tokens per tool result
  Rate limit:      10 calls per minute (HTTP only)
  Personal notice: IIT-2026-224  (your server must be able to find it)
```

## Decisions (one page at most)

Write three to five. Each one: the options you considered, your choice, what it costs, and what would make you change it. Tie each to your card.

### 1. Tool list

**Options:**
**Choice:** (list your tools: name, one-line purpose)
**Cost:**
**I would change it if:**

### 2.

### 3.

## Security policy

| Caller | May call | May not call | How it is enforced |
| ------ | -------- | ------------ | ------------------ |
|        |          |              |                    |

What my server does with the club notice IIT-2026-155:

## Change request (from 13 December)

What changed, how old callers keep working, and the test that proves it:

## Audit of `community/`

| Problem | File and line | Version | Why it is dangerous |
| ------- | ------------- | ------- | ------------------- |
|         |               |         |                     |

**Connect it? Yes / No, because:**

## Agent log

| What I asked the agent for | What I checked first | What I checked after |
| -------------------------- | -------------------- | -------------------- |
|                            |                      |                      |
