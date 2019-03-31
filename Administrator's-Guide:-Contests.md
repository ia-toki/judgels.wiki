Contests are events in which users can submit solutions to programming and non-programming problems for a period of time.

Contests have the following general settings:

| Setting | Description |
| --- | --- |
| JID | A unique ID identifying a contest. Contest JIDs have a `JIDCONT` prefix. |
| Name | The name of a contest that will be displayed to users. |
| Slug | A URL-friendly version of the contest name, usually in `kebab-case`. |
| Style | Determines the scoring rules and allowed problem types for the contest. |
| Begin time | Determines when contestants can enter the contest. |
| Duration | Determines how long the contest will run after the begin time. (If using the virtual contest module, a separate duration is used per contestant, so that a contestant's actual end time is the earliest between the end times determined by the contest duration and the contestant-specific duration). |
| Description | A public description of the contest. |

## Roles

**Contestant**: participates in a contest.
- See problems
- Submit answers
- See his/her own submissions
- See verdicts for his/her own programming submissions (but not for non-programming submissions)
- See frozen scoreboard
- Ask clarifications (if enabled)

**Supervisor**: help to monitor a contest by doing actions that are mostly invisible to the contestant. A supervisor may be given extra management permissions selectively.
- See contestants list
- See all submissions
- See programming submission verdicts (but not for non-programming submissions)
- See clarifications (if enabled)
- See unfrozen scoreboard

**Manager**: actively manage a contest.
- *(all supervisor permissions)*
- Edit contest settings
- Add/remove problems
- Add/remove contestants, supervisors, managers and admins.
- See all submissions and verdicts
- Regrade submissions
- Answer clarifications (if enabled)
- Add/remove contestants and supervisors
- Give extra management permissions to supervisors

**Administrator**:
- *(all manager permissions)*
- Create contests

Note: the Uriel administrator role is different from the global (Jophiel - SSO) administrator user role. This administrator role is specific to Uriel. Most administrative tasks in Uriel requires the Uriel administrator role and will not recognize the global administrator role.

## Contestants

Users must be set as contestants of a contest to be able to participate in a contest, either by self-registration (using the Registration module) or by being added by a manager or administrator.

## Problems

// TODO

## Contest Styles

// TODO

## Announcements

// TODO

## Modules

// TODO