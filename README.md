# Stagetrac

Stagetrac is job and workshop management software for manufacturers and workshops. This plugin connects your Stagetrac account so you can ask about your jobs in plain English.

## Questions to try

- "Using Stagetrac, what needs my attention today?"
- "Using Stagetrac, which jobs are overdue and by how many days?"
- "Using Stagetrac, compare the estimated and booked hours on job 1234."
- "Using Stagetrac, summarise the latest weekly brief."

## What you need

A Stagetrac account as an owner, admin or supervisor, at a company that has AI apps turned on. Add the plugin, choose **Authenticate**, then sign in to Stagetrac. There are no keys to copy and nothing else to configure.

## What it can and cannot do

- It is read-only. It cannot change anything in Stagetrac.
- It reads job numbers, status, processes, tasks, dates, estimates, hours for a whole job, how many issues there are and their type, and briefs.
- It does not share the names of workers, customers or jobs recorded in Stagetrac, or what people type in comments, issues and notes.

## Network and security

- The plugin contains no code, scripts or hooks. It only points to Stagetrac's hosted MCP server at `mcp.stagetrac.com`.
- Sign-in uses OAuth. No password or key is stored in this plugin.
- You can disconnect at any time in Stagetrac, under **Account settings**, then **AI apps**.

[Privacy policy](https://stagetrac.com/privacy/) | [Terms](https://stagetrac.com/terms/) | [Support](https://stagetrac.com/contact/)

## Licence

The files in this repository are under the MIT licence. The Stagetrac name, logo, software and service are not covered by it.
