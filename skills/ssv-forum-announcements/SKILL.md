---
name: ssv-forum-announcements
description: "Generate Forum messages for a given URL. Use when asked for Forum announcements of a snapshot voting."
---
 
Create a Forum markdown announcement text using the following markdown template:
 
<template>
Voting is now live :vertical_traffic_light: 
[<url></url>](<url></url>)
 
[LIST OF DELEGATES WITH @MENTION]
<template>
 
- Replace <url/> with the given URL or ask for it. 
- Always generate one announcement for each URL given.
- DO NOT fetch any data from snapshot or the internet. This is a static template.
- Always output as markdown. Markdown links should have the link also as display name.