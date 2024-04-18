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

# Application Insights:
- Eddie looking into Azure, AWS CloudOps

# Payments: Stripe:
- Non-issue, it's gambling so we won't be doing it for now