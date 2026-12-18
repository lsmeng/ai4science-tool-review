# AI for Science tool review (pilot)

An informal, community-run review for Claude skills and connectors, run as a pilot by members of the AI for Science community. It started on 9 November 2026 and is open, with no end date. Discussion and announcements are on the AI for Science Discourse. This is a community experiment, not an official Anthropic review or certification.

## Why

Anyone can share a skill or connector on GitHub, but a scientist from outside a subfield can not easily tell whether it installs and reproduces known results. Here a volunteer reviewer from the field or a nearby one runs a specific version of the tool on one or two cases with known answers and posts a short report. If the cases are reproduced, the submission gets a `tested` label with a link to the report. The label means one reviewer reproduced those cases on that version, it is not a guarantee of general correctness.

## Submitting a tool

Open a new issue with the **Tool submission** template. You will be asked for a link to the tool and the version or commit, the authors, what it needs to run, a short description, the field, and one or two test cases with known answers that a reviewer can start from. You can submit tools you wrote or tools from your group. Test cases should use open data and free endpoints, so a reviewer does not need paid credentials.

Before a submission goes to a reviewer, an AI agent does a short pre-check: it looks at the form, the repository and the license, and runs the test cases in a container. If something obvious is broken, this is reported back on the issue first, so reviewers do not spend their time on a tool that does not install. The pre-check results are not shown to the reviewer, so they can be compared with the human report later.

To keep the reviews balanced, each group who submits a tool is asked to also review one tool from another group during the pilot, if there is one in a field close to yours (a student or postdoc from the group is fine). Two groups do not review each other's tools. We keep a simple public count of the reviews each group has done.

## Reviewing

Sign up with the reviewer form (link on the Discourse post). You choose your subfields and how many reviews you are willing to do during the pilot. Submissions are assigned in turn. When you get one, please reply on the issue within 3 days to accept or pass, and post your report as a comment on the issue within about a week, using the [review report template](REVIEW_TEMPLATE.md). Most reviews should take about half a day.

AI agents may run the same tools in the background, and reviewer reports may be compared with their results, to learn how far automated testing can be trusted. This comparison does not affect the label of a tool during the pilot.

A review is not a peer review of a paper. The questions are simple: does it install, does it reproduce the known cases, and what are its limits.

Reviewers do not handle tools from their own group or close collaborators. When the organizer submits a tool, an independent volunteer outside the group handles any disagreement on that issue.

Skills and connectors run code on your machine. Please look through the repository before installing, and run unfamiliar tools in a container, a VM or a restricted account without sensitive keys. If a submission needs paid credentials, proprietary software or hardware you do not have, please pass on it.

## Outcomes

- `tested`: the cases were reproduced on the reviewed version
- `tested-with-caveats`: reproduced, with notable limitations
- `needs-changes`: installation failed or the cases did not match

After `needs-changes` the author may push fixes and post the new commit on the same issue, for a brief re-check by the reviewer (if willing) or the organizer. A label applies only to the version that was reviewed. When Lingsen sets `tested` or `tested-with-caveats`, the tool is automatically listed below with its reviewed commit and report; removing that label or setting `needs-changes` removes the listing.

## Tested tools

<!-- tested-tools:start -->
| Tool | Version | Field | Result | Reviewer | Report | Date |
| --- | --- | --- | --- | --- | --- | --- |

None yet.
<!-- tested-tools:end -->

## Recognition

Reviewers and the tools they reviewed are listed on the Discourse. Authors of tools that pass receive one issue comment with a badge they may paste at the top of their README; it applies only to the reviewed commit. We do not edit authors' repositories.

## Organizer

During the pilot a small script matches submissions to reviewers by field, and Lingsen Meng (UCLA) confirms the assignments and steps in when a submission is not picked up or when author and reviewer disagree. If you would like to help with another field, please reply on the Discourse.

## Labels

- `submission`: added automatically when a tool issue is opened
- `field:<name>`: routes the submission, e.g. `field:earth-science`
- `assigned`, `in-review`, plus the three outcomes above

## License

Review reports are published under CC BY 4.0. All other material in this repository is copyright Lingsen Meng, all rights reserved. See [LICENSE](LICENSE).
