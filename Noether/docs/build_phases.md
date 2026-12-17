# Noether — Build Phases

## Phase I: Job Discovery and Management

### Job Discovery
- Users define their Dream Tier list of target companies.
- Users select the roles, job families, seniority levels and locations they are interested in.
- Fetch job postings from supported career platforms and ATS APIs, including Workday, Greenhouse, Lever, Ashby, SmartRecruiters and other supported sources.
- Use Google Jobs (SerpAPI) as an additional discovery source for companies with custom career portals.
- Normalize job descriptions and metadata into a standardized schema.
- Deduplicate jobs discovered across multiple sources.
- Track job publication dates, first-seen dates and last-seen dates.

### Job Management
- Store jobs in a database.
- Support filtering, searching, sorting and bookmarking.
- Allow users to categorize and track interesting opportunities.
- Maintain basic application records and manually updated application statuses.

### Company Intelligence
- Identify recruiters and employees working in similar roles at target companies.
- Surface publicly available professional profiles and LinkedIn handles where available.

## Phase II: Resume and Job Understanding

### Candidate Intelligence
- Upload and parse user resumes.
- Extract skills, experience, education and qualifications.
- Identify career preferences, aspirations and role preferences.
- Generate structured candidate profiles.
- Support resume version management.

### Job Intelligence
- Analyze and parse job descriptions.
- Extract required skills, preferred skills, experience requirements and responsibilities.
- Identify seniority, job family and technical expectations.
- Generate structured job profiles.

## Phase III: Personalized Job Intelligence

### Job Matching and Ranking
- Match candidate profiles against available jobs.
- Combine semantic similarity with structured matching features.
- Rank opportunities based on:
  - Technical skill alignment.
  - Experience and seniority alignment.
  - Career trajectory and role preferences.
  - Job freshness and publication date.
  - Target company tier preferences.
  - Location and employment preferences.
  - Compensation expectations.
- Prioritize recently posted opportunities, particularly jobs posted within the current week.
- Allow users to customize ranking preferences.

### Job Insights
- Explain why an opportunity is a good or poor match.
- Highlight matching skills and relevant experience.
- Identify missing skills and experience gaps.
- Suggest learning paths and areas for improvement.
- Provide actionable recommendations for improving job readiness.

### Compensation Intelligence
- Estimate compensation ranges based on company, role, location, seniority and relevant years of experience.
- Show base salary, bonus, equity and total compensation separately wherever data is available.
- Compare compensation across target companies.
- Show data sources, observation dates and confidence levels.
- Identify whether an opportunity is financially competitive.
- Benchmark compensation against comparable roles and experience levels.

## Phase IV: From Discovery to Application

### Application Assistance
- Tailor resumes to specific job descriptions.
- Generate and customize application responses.
- Pre-fill application forms where supported.
- Support user-reviewed application submission.
- Maintain resume and application response versions.

### Application Intelligence
- Track application statuses, deadlines, assessments and interviews.
- Maintain application history and event timelines.
- Integrate with email providers to identify application-related communications.
- Detect application confirmations, assessments, interview invitations, rejections and offers.
- Match incoming emails with existing application records.
- Suggest status updates for user confirmation.

### Offer and Compensation Intelligence
- Generate personalized compensation and offer analysis.
- Compare multiple offers across companies.
- Evaluate base salary, bonuses, equity and total compensation.
- Assist users with compensation negotiation.

### Personalized User Experience
- Generate personalized motivational messages following rejections.
- Celebrate job offers with contextual, personalized messages.
- Avoid generic motivational content by considering the user's career goals and progress.
- Provide encouragement and relevant next steps within the portal and daily digest.

### Daily Job Digest

| Section | Information |
|---|---|
| 1. Daily Overview | New jobs, relevant jobs and high-priority opportunities |
| 2. Top Opportunities | Ranked jobs with match explanations |
| 3. Application Priorities | Jobs to apply for, saved jobs and pending follow-ups |
| 4. Skill Intelligence | Frequently requested skills and emerging requirements |
| 5. Company Intelligence | Hiring activity across target companies |
| 6. Application Updates | Changes in application status, deadlines and reminders |
| 7. Compensation Intelligence | Relevant compensation benchmarks and offer insights |
| 8. Recommended Actions | Specific tasks to move the job search forward |

## Cross-Cutting Engineering Requirements

- Authentication and user management.
- Data privacy, security and integration permissions.
- Background processing and scheduled ingestion.
- API reliability, retries and error handling.
- Logging, monitoring and observability.
- LLM evaluation and output validation.
- Automated testing and CI/CD.
- Cost monitoring and performance optimization.
