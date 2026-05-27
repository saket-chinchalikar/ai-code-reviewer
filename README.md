# 🤖 AI Code Review GitHub Bot

> A **Spring Boot** webhook server that listens for GitHub pull request events, fetches the code diff, sends each changed file to **GPT-4o** for review, and posts the feedback as inline PR comments — automatically, on every PR you open.

![Status](https://img.shields.io/badge/Status-In_Development-yellow?style=for-the-badge)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=spring&logoColor=white)](https://spring.io/projects/spring-boot)
[![OpenAI](https://img.shields.io/badge/GPT--4o-000000?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

## The problem

Code review is slow, inconsistent, and often skipped on solo or small-team projects. This bot attaches to your GitHub repos and gives every PR an instant first-pass review — catching bugs, style issues, and improvement suggestions before a human even looks at it.

---

## How it works

```
GitHub PR opened
      │
      ▼
POST /webhook  (Spring Boot)
      │
      ├── Verify HMAC-SHA256 signature  ◄── rejects tampered requests
      │
      ├── Parse PR event (repo, PR number, changed files)
      │
      ├── Fetch code diff per file  ◄── GitHub Java API (kohsuke)
      │
      ├── Filter noise
      │     └── Skip: binary files · auto-generated · files > 500 lines
      │
      ├── GPT-4o review per file  ◄── Spring WebClient (async)
      │     └── Returns: issues with severity, line number, fix suggestion
      │
      ├── Map feedback → GitHub diff positions
      │
      └── Post inline comments to PR  ◄── GHPullRequest.createReview()
            + Summary top-level comment (score, issue count, files reviewed)
```

---

## Planned features

- [ ] `POST /webhook` with HMAC-SHA256 GitHub signature verification
- [ ] PR diff fetching per changed file using `org.kohsuke:github-api`
- [ ] GPT-4o code review with structured JSON output (severity + line + suggestion)
- [ ] Inline PR comments mapped to exact diff line positions
- [ ] Summary top-level comment: overall score + issue breakdown
- [ ] Noise filtering: binary files, auto-generated code, large diffs
- [ ] `.codereview.yml` config — teams set strictness, languages, ignored files
- [ ] `@Async` processing — webhook returns `200 OK` instantly, review runs in background
- [ ] Docker + Railway deployment (persistent webhook URL)

---

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.x · Spring WebFlux |
| GitHub integration | `org.kohsuke:github-api` |
| LLM | OpenAI GPT-4o via Spring `WebClient` |
| JSON parsing | Jackson |
| Config | SnakeYAML (`.codereview.yml`) |
| Deployment | Docker + Railway |

---

## Sample review comment (planned output)

```
🔴 ERROR — Line 42 in UserService.java

Potential NullPointerException: `user.getEmail()` is called without a null check.
`findById()` returns `Optional<User>` but the result is accessed without `.orElseThrow()`.

Suggested fix:
  User user = userRepository.findById(id)
      .orElseThrow(() -> new UserNotFoundException(id));
```

---

## Getting started

> ⚠️ **This project is in active development.** Setup instructions will be added as the project is built.

```bash
git clone https://github.com/saket-chinchalikar/ai-code-reviewer.git
cd ai-code-reviewer
# Requires Java 21 + a GitHub Personal Access Token + OpenAI API key
# Setup instructions coming soon
```

---

## Configuration (planned)

Add a `.codereview.yml` file to any repo you want reviewed:

```yaml
strictness: standard        # strict | standard | lenient
languages:
  - java
  - python
ignore:
  - "**/*.generated.java"
  - "**/migrations/**"
  - "package-lock.json"
```

---

## Roadmap

- [ ] GitHub App (instead of webhook) for easier multi-repo setup
- [ ] Review history dashboard — track issues found per repo over time
- [ ] Support for GitLab MRs
- [ ] Slack notification when review is posted

---

## License

[MIT](LICENSE) · Built by [@saket-chinchalikar](https://github.com/saket-chinchalikar)
