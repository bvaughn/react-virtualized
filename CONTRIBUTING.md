[Issues, Not Pull Requests](#pull-requests) | [Bug Reports](#bugs) | [Features Requests](#features) | [Running Local Demo](#running-local-demo) | [Running Tests](#running-tests)

# Contributing to this project

Please take a moment to review this document in order to make the contribution process easy and effective for everyone involved.

Following these guidelines helps to communicate that you respect the time of the developers managing and developing this open source project.
In return, they should reciprocate that respect in addressing your issue or assessing your feature request.

<a name="pull-requests"></a>

## Please open an issue, not a pull request

This project doesn't accept pull requests from outside contributors. AI tools have made it easy to write a fix, so a well-written bug report is more useful to me than a patch. I'll review it and make the change myself if it's needed.

If you already have a fix, you're welcome to link to a branch on your fork in the issue.

By sharing a patch, you agree to allow the project owner to license your work under the same license as that used by this project (MIT).

## Using the issue tracker

The issue tracker is the preferred channel for bug reports but please respect the following restrictions:

- Please **do not** use the issue tracker for personal support requests (use [Slack](https://react-virtualized.now.sh)).
- Please **do not** derail or troll issues. Keep the discussion on topic and respect the opinions of others.

<a name="bugs"></a>

## Bug reports

A bug is a _demonstrable problem_ that is caused by the code in the repository.
Good bug reports are extremely helpful - thank you!

Please only report problems that you or someone else has actually run into. Every extra guard or edge case is code I have to maintain, so "this could theoretically happen" usually isn't enough. Please describe in your own words what you were doing and what went wrong. Issues without this may be closed without detailed review.

Guidelines for bug reports:

1. **Use the GitHub issue search** &mdash; check if the issue has already been reported.
2. **Check if the issue has been fixed** &mdash; try to reproduce it using the latest `master` or development branch in the repository.
3. **Isolate the problem** &mdash; create a [reduced test case](http://css-tricks.com/reduced-test-cases/) and a live example (using a site like [Plunker](http://plnkr.co/)).

A good bug report shouldn't leave others needing to chase you up for more information.
Please try to be as detailed as possible in your report.
Which versions of react-virtualized and react are you using?
What steps will reproduce the issue? What browser(s) and OS experience the problem?
What would you expect to be the outcome?
All these details will help people to fix any potential bugs.

Example:

> Short and descriptive example bug report title
>
> A summary of the issue and the browser/OS environment in which it occurs.
> If suitable, include the steps required to reproduce the bug.
>
> 1. This is the first step
> 2. This is the second step
> 3. Further steps, etc.
>
> `<url>` - a link to the reduced test case
>
> Any other information you want to share that is relevant to the issue being reported.
> This might include the lines of code that you have identified as causing the bug,
> and potential solutions (and your opinions on their merits).

<a name="features"></a>

## Feature requests

Feature requests are welcome.
But take a moment to find out whether your idea fits with the scope and aims of the project.
It's up to _you_ to make a strong case to convince the project's developers of the merits of this feature.
Please provide as much detail and context as possible.

<a name="running-local-demo"></a>

## Running Local Demo

You can run the local documentation site (with live demos) using [pnpm](https://pnpm.io/) like so:

```bash
cd <root>
pnpm install
pnpm dev
```

The local app will then be available at http://localhost:3300 (the port is configured by the `"react-lib-tools": { "devServerPort" }` field in `package.json`).

<a name="running-tests"></a>

## Running Tests

You can run unit tests using [pnpm](https://pnpm.io/) like so:

```bash
cd <root>
pnpm test
```
