---
layout: default
---
# Firefox Profile Manager Privacy Policy

Published policy for Firefox Profile Manager.

Firefox Profile Manager is a local Windows desktop application that organizes Firefox profile records and reviews YouTube information. It uses YouTube API Services. The Google Privacy Policy applies to Google's processing. [Google Privacy Policy](https://policies.google.com/privacy)

Profile labels, optional account labels and notes, channel links, classifications, and research notes are stored on the computer. The application uses an API key to request public channel and video metadata, thumbnails, and statistics. For a channel you explicitly authorize through Google, it requests read-only YouTube Analytics and verifies the linked channel. Google handles sign-in in Firefox. Reports are used for local display and comparison of individual channels; the application does not operate a hosted reporting service or sell the data.

Requests go to Google and YouTube services over HTTPS. Access tokens are held in memory. The API key, OAuth Desktop configuration, and refresh grants are stored in Windows Credential Manager. Local SQLite files contain management data and applicable public or authorized report caches. Limited OAuth event records can include the event date, channel identifier and operation result, without token values. Firefox manages its own browsing and session data.

Public payloads, snapshots and cached authorized reports are subject to a 30-day retention rule. The application checks and cleans relevant stores during startup or use and refreshes data when requested. It cannot run cleanup while closed. Channel references and user-created records can remain until removed. CSV exports and offline backups are user-managed copies. Delete or refresh copies containing API data within the applicable retention period. Extended statistical retention and derived metrics are disabled pending the relevant approval.

Choose Disconnect in the OAuth dialog to request Google revocation and remove the selected local grant and its report cache. You can also revoke access in Google Account permissions. To delete local YouTube research records, disconnect first and remove the last local link for the channel. Deleting a management profile does not remove the Firefox profile folder. Remove copies you exported separately. Local deletion does not delete YouTube content. Other connections sharing the same grant may require reconnection. [Google Account permissions](https://myaccount.google.com/permissions)

For privacy questions or deletion assistance, contact [nguyen.van.ke.187@gmail.com](mailto:nguyen.van.ke.187@gmail.com).

[Home](index.html)
