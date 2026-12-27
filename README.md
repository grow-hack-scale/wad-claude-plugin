# We Are Distributed for Claude

Most job boards show you roles you can't apply for from where you live. This plugin helps Claude find open jobs you can apply for from where you live, compare what they pay, and read each ad for the things that rule people out before you spend an evening applying.

## What's in it

- **The job search skill** tells Claude how to run a job search with you: agree what you're after, search, read the ads, and come back with a short list and a reason for each role.
- **The We Are Distributed connector** gives Claude four tools that anyone can use without an account: search jobs, get a job, where can I be hired, and what does it pay. Two more need a free We Are Distributed account: save a job to your Job Tracker, and see the jobs you saved.

## Try it

- "I'm a customer success manager in Lisbon. Find me remote jobs I can apply for."
- "Read these three ads and tell me what would rule me out."
- "Save the second one to my Job Tracker."
- "What do senior data engineers get paid in the United Kingdom?"

## What it sends and what it doesn't do

When Claude uses a tool, it sends what the search needs to `https://mcp.wearedistributed.org/mcp`: the kind of role, the place, and any filters such as company or minimum salary. The skill tells Claude never to put your name, contact details, CV or current employer in a search. We keep a count of which tool ran and whether it worked, and nothing about what was asked.

If you save a job, Claude asks you to sign in to We Are Distributed first. The connector then adds that job to your Job Tracker, under Pending. It can also list the jobs under Pending. It can't move or delete a job, or see your answers and stories.

The plugin runs no scripts and installs nothing else. It never applies for a job, contacts an employer or writes your application answers.

Privacy policy: https://wearedistributed.org/legal/privacy-policy
Help: support@wearedistributed.org
