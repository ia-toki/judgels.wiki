This guide is intended for the supervisors, managers and administrators managing the contests.

## Judgels Services

Judgels is composed of several interacting services, which may be deployed selectively:

| Service Name | Description |
| --- | --- |
| Raphael | React.js single-page-app used as the frontend for the new (non-legacy) services |
| Jophiel | Single-sign-on service; handles auth and user management |
| Uriel | Handles competitions (registration, submissions, scoreboard generation, clarifications) and grading for bundle item (non-programming) submissions |
| Gabriel | Grades programming submissions |
| Sealtiel | A message queue service, mostly used for communication between Uriel and Gabriel |cd 
| Sandalphon (legacy) | Problem repository: stores problem content, configuration and extra files |
| Jerahmeel (legacy) | Handles training lessons and problems |

## Deploying Judgels

// TODO