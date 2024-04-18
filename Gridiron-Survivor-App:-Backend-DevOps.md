By Ram Backers (Backend/DevOps) : Eddie Vazquez, Adam Morsa

# Summary
Summarize the entire doc, highlighting the process you went through and the tech stack you
decided on, with a brief explanation why

# Background

Summarize in paragraph form what the app is going to do

The application is going to be a football survivor game where the last participant standing will be
the winner. A user may enter the game at the beginning of the football season by purchasing a
spot with an entry fee- these fees are added to the reward pot. The user may purchase as many
spots as desired. For each spot, the user will be able to submit their team pick before each
game at a designated time, but they will be unable to pick a team that have previously chosen. If
their team wins, they may move to the next round. If their team pick loses, they are out. At the
end of the season, any users still remaining split the pot evenly amongst themselves.

There will be a commissioner of the game that will oversee the game and make any updates if
needed.

# Requirements

Give a very high level bullet list of the features you'll be building. Highlight requirements that
informed your technology choice

* The user will be able to enter the game at the beginning of the season and purchase a spot in the game for each entry fee submitted. They may not enter when the season starts.
* The user will be able to pick from a team playing that week. They may not pick the same team twice during the game and must pick by a certain time before the football game starts
* If the user’s team loses, they are eliminated
* If the user’s team wins, they continue in the game
* The commissioner is able to update team picks, etc as needed

# Tech Stack Recommendations

**Tech stack recommendations** — outline frontend, backend, and ops technology choices, any
other tools or third party services. Give a brief justification as to why you chose each one

**Alternatives considered** — discuss top alternatives and why they ultimately weren't chosen.
This helps give future readers/maintainers context into your decisions, heading off "I wonder if
they considered using Fortran instead" trains of thought


# Repo: GitHub Author: Adam Morsa

## Problem:
We need a place where we can host our code and collaboratively contribute to it.
Solution Requirements:
- Must support git
- Must support pull requests
- Must support issues and milestone tracking

## Solution:

GitHub will be used as our code repository. Not only is it widely used and familiar to all team
members, but it has built in issue tracking, project boards, milestones, sprint tracking, and even
CI/CD via GitHub Actions all built in. Keeping as many solutions as possible in one place will be
a great boon to the project and the entire team, and GitHub, frankly, has it all. For anything that
we can’t do on GitHub, nearly every software engineering application out there supports some
kind of GitHub integration.

In addition, all team members are familiar with GitHub. No further onboarding is required.
We will create a LetsGetTechnical GitHub org and utilize the Teams feature to assign our team
members to the project.

## Security Considerations:
- GitHub is a globally trusted code hosting platform managed by Microsoft. This means we
have enterprise-level security built into the platform. (That said, our code will be open
source before long)

## Cost Analysis:
- While a paid Org offers several desirable features (such as wikis and assigning issues to
multiple team members), most of those features are free on public repos. Since our code
will be public, the paid tier is not necessary. This solution will cost us nothing to
implement.

## Operational Readiness:
- Creating an org, teams, and the repo itself are trivial matters. (And already completed).
We’re good to go, no further setup needed on the repo itself.

## Risks:
- Depending on the scope of the project, there might some day come a time where we
want access to the paid features.
Solutions Considered and Discarded:
- GitLab and BitBucket: While either would work fine as repos, there is no compelling
reason to use either one over GitHub.

Work Required:
- (M) Need to set up an Org, a Team, and a Repo. (Already done)
- (XL) Project Manager will need to set up project boards, milestones, and sprints.
- (L) Engineers will need to stay on top of their assigned issues, moving their tasks
through the project boards as they complete work on them, to ensure we always have a
clear picture of the project’s status.

# CI/CD: GitHub Actions Author: Adam Morsa
## Problem:
We need a solution to handle the CI/CD process of automating testing, building, and deploying.

## Solution Requirements:
- Should support custom workflows
- Ideal solution would be adjacent to our repo (GitHub)
## Assumptions:
- We are using GitHub as our repo

## Solution:

GitHub Actions is an ideal solution to handle our CI/CD process. It works seamlessly with our
repo, aligning with our the philosophy that solutions across the app should be as centralized as
possible. It is also simple to create custom workflows, allowing us to set up our CI/CD pipeline to
our exact needs.

GitHub Actions is a robust CI/CD tool which will enable us to quickly iterate on our code, while
automatically catching errors before they go live.

## Security Considerations:

- Keeping our CI/CD solution in the same ecosystem as our repo ensures the fewest
number of hands handling our application’s data.

## Cost Analysis:

- GitHub Actions is completely free of charge for public repositories.
- For private repositories, GitHub Actions is limited to 500MB of storage and 2,000
minutes/month on the Free plan.
Operational Readiness:
- GitHub Actions is already a part of GitHub, where our repo is hosted. It is immediately
ready for us to begin writing workflows.
- If we have any problems using GitHub Actions, the documentation and community
around the tool is robust. Solutions should never be far.

## Risks:
- We should be cautious of using third-party Actions from the marketplace, as they may
contain malicious code.
- We must never to store any plaintext secrets in our actions.
- Credentials should be scoped to the minimum required permissions to execute the job.

## Solutions Considered and Discarded:
- While other solutions for CI/CD exist, it makes the most sense for us to keep it tightly
coupled to our repo with GitHub Actions.

## Work Required:
- (XL) As the application begins getting built, the DevOps team will need to build Actions
and Workflows to automate our testing, building, and deploying.

## References:

![Screenshot 2024-04-18 144339](https://github.com/LetsGetTechnical/gridiron-survivor/assets/66279068/7913df74-77d6-4050-a71d-e1a454a121e0)

# DB/Auth: Supabase Authors: Adam Morsa and Eddie Vazquez
## Problem:

We need a solution for storing our user’s data and handling authentication.
## Solution Requirements:
- Database should support the shape of our data
- Auth should support SSO/OAuth

## Assumptions:
- Our application’s data is spreadsheet-shaped already- we are, after all, converting a
spreadsheet-based process into an application.

## Solution:
We’ve decided on utilizing Supabase to manage both our DB and Auth.
Supabase’s DB features are built around PostgreSQL, an open-source, powerful
object-relational database, which is the perfect fit for the type of data we’ll be handling in this
application. The interface for viewing and managing the database is top-notch, as well.
Supabase’s Auth features offer a wide range of SSO and OAuth options, and the
implementation is exceedingly simple. There is no indeed for us to manually manage auth and
juggle tokens from route to route- Supabase handles it all, and supports unlimited API requests.

## Security Considerations:
- Supabase’s security features are robust. <a href = "https://supabase.com/security">Read all about them here</a>.

## Cost Analysis:
- The free version provides 500MB DB storage, 1GB file storage, 5GB bandwidth, and up
to 50k active users- more than enough to support the application in its early stages.
- If/when we need to scale up, $25/month offers a significant upgrade to everything above,
along with 7 days of daily DB backups, logging, and personal email support.

## Operation Readiness:
- Supabase is notoriously easy to set up.
- If we encounter issues using Supabase, the robust documentation and a quickly growing
community around the product will ensure solutions are never far.

## Risks:
- When docs fail to illuminate a problem, we often fall back on the community around the
tech. Since Supabase is a newer platform, the surrounding community is not as large as,
say Firebase. However, the community is rapidly growing.
## Solutions Considered and Discarded:
- Firebase uses a NoSQL database, which is not appropriate to the shape of our data.

## Work Required:
- (L) Need to set up tables for user and commissioner data, along with appropriate queries
- (L) Need to set up a table to store sports data queried from API to serve to users
- (S) Need to set up the OAuth

## References:
<a href = "https://supabase.com/docs">Supabase Docs</a>
<a href = "https://supabase.com/security">Supabase Security</a>

# Hosting: Vercel Author: Adam Morsa

## Problem:
We need a place to host our application.

## Solution Requirements:
- Must support Next.js application
- Must support logging and alerts
## Assumptions:
- Our app will be built using Next.js
## Solution:
We’ve decided on going with Vercel for hosting for now. With Vercel being the creators of
Next.js, it is the ideal platform to get our app up and running quickly for the MVP. While its
analytics and logging features are not as robust as Azure, they should suit us well enough in the
early stages. Read more about <a href = "https://vercel.com/docs/analytics">analytics</a> and <a href="https://vercel.com/docs/observability/runtime-logs">logging</a>.

Regarding alerts, we can configure notifications through the Vercel dashboard, which enables
us to view and manage alerts about deployments, domains, integrations, accounts, and usage.
Alerts can be viewed on the dashboard, and sent via email or SMS if needed. <a href = "https://vercel.com/docs/dashboard-features/notifications">Read more here</a>.
As the app and our needs grow, we may migrate to Azure for its advanced features, such as
Application Insights and advanced monitoring.
## Security Considerations:
- Vercel boasts strong security best practices across the board. <a href="https://vercel.com/docs/security/overview">Read more here</a>.
Cost Analysis:
- The Free plan is more than enough to support our application in its early stages.
- If, in the future, we run up against limits in the Free plan, the Pro plan is $20/mo- or, we
just switch to Azure using Shashi’s Azure fund.
## Operational Readiness:
- Vercel is the native platform for Next.js apps. Minimal configuration is required.
## Risks:
- None that I can conceive
Solutions Considered and Discarded:
- Azure DevOps. While features such as advanced monitoring and Application Insights are
very tempting, it’s overkill for this stage of the product. As the product takes shape, we
may yet transfer the application to Azure.

## Work Required:
- (S) Connect repo to Vercel
## References:
<a href = "https://vercel.com/docs">Vercel Docs</a>
<a href = "https://vercel.com/docs/analytics">Vercel Analytics</a>
<a href = "https://vercel.com/docs/observability/runtime-logs">Vercel Logging</a>
<a href = "https://vercel.com/docs/security/overview">Vercel Security</a>
