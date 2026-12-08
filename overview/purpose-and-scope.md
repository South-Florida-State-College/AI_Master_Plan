---
description: >-
  What the pilot is for, what is in and out of scope, and how it fits with
  existing tools such as Copilot Chat.
---

# 2. Purpose and scope

**Purpose.** Give South Florida State College a college-owned AI workspace that can grow from a small staff pilot to broader employee and student use. The first pilot sets up useful local chat, private workspaces and cited answers from approved SFSC sources, and produces the evidence leadership needs to decide what comes next.

**Table 2.** Pilot scope

| In scope for the pilot                                                                                                                                                                                                                                                                                                                                                                                                                | Out of scope until separately approved                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p>• Two workstations: a sandbox (Desktop 1) and a staff pilot host (Desktop 2)<br>• Three to six named staff on campus or VPN, signed in with Entra ID<br>• SFSC Assistant with cited answers from steward-approved public SFSC sources<br>• Checklist workflow on public or fictional documents<br>• General Chat with personal history and approved public or fictional uploads<br>• One local chat model and local embeddings</p> | <p>• Cloud inference and automatic cloud fallback<br>• External web search in chat, public sharing and cross-chat memory<br>• Live connectors to Banner, SharePoint/Teams, Element451 or other systems<br>• Scheduled personal agents, document (artifact) generation and external actions<br>• Internal, confidential or regulated data<br>• Student access and off-campus access without VPN</p> |

## How the pilot fits with existing tools

SFSC staff may already have Microsoft Copilot Chat. Microsoft offers it at no additional cost with Microsoft 365 A1, A3 or A5 licenses when users sign in with a school account \[17]. Copilot Chat is grounded in the web. It uses organizational content only when a user adds it to a prompt, works in Outlook, or uses a pay-as-you-go agent \[18]. SFSC's license tier and whether Copilot Chat is turned on still need to be confirmed <mark style="background-color:yellow;">**\[license status TBD – confirm with IT]**</mark>.

The local pilot is **not a replacement** for Copilot Chat. Copilot Chat is better suited to open-ended drafting and general questions. The pilot targets what Copilot Chat does not do by default: answer from a curated, steward-controlled set of SFSC sources with citations and effective dates, on infrastructure SFSC controls, as the base for later internal content. Appendix D compares the local pilot, Copilot Chat, ChatGPT Edu and Gemini for Education.

## Status

This is a planning draft. The design reflects the project requirements, the original v0.1 plan and the v0.2 pilot runbooks (Appendix A.1). It has not been deployed or tested on SFSC equipment. Workstation specifications, application entitlements, approvals, implementation behavior and measured performance remain to be verified.
