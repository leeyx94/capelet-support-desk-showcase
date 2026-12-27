# Capelet Support Desk

**Bilingual e-commerce support prototype with policy citations**

[简体中文](README.md) · [30-second video](media/Capelet-Support-Desk-Demo.mp4) · [Online video showcase](https://capelet-support-desk-demo.todaypay-6043.chatgpt.site)

> Portfolio showcase only. This repository contains documentation and a demonstration video, not application source code. The project is an independent, AI-assisted JavaScript prototype using a fictional electronics store and sample policies.

## The problem

Support teams repeatedly answer questions about returns, refunds, warranties and shipping. A short answer alone can be difficult to verify, and an undocumented request should not be presented as a confirmed policy.

Capelet Support Desk matches supported questions to documented clauses and exposes the source passage. When the sample policies do not cover a request, it offers an on-page follow-up draft for human review.

## Features and scope

| Feature | What the prototype demonstrates |
| --- | --- |
| Chinese and English | Language switching and question matching within a predefined vocabulary |
| Policy lookup | Four sample articles covering returns/refunds, warranties, shipping/tracking and Arc Dock compatibility |
| Source citations | The original policy clause with a link to the relevant passage |
| Return-window checks | A rule-based decision against a sample 30-day policy when delivery age and unopened condition are explicit |
| Uncovered questions | An explicit no-match state and a local follow-up draft using a sample email address |
| Responsive UI | Question entry, policy navigation and source dialogs across screen widths |

## What the 30-second video shows

1. Ask whether an unopened item delivered 35 days ago can be returned; inspect the out-of-window result and policy citation.
2. Change the input to 30 days; inspect the within-window result.
3. Ask about shipping to Poland; because the sample policy does not cover it, create a support follow-up draft instead of receiving an unsupported promise.

[Watch or download the video](media/Capelet-Support-Desk-Demo.mp4)

The [online showcase](https://capelet-support-desk-demo.todaypay-6043.chatgpt.site) provides video playback. It is a video presentation page, not a live interactive support application.

## Development work

- Built the responsive interface and interactions with HTML, CSS and JavaScript.
- Organized bilingual clauses and citations across four sample policies.
- Implemented constrained vocabulary/tag matching and explicit return-window rules.
- Added language switching, source inspection and an on-page fallback draft flow.
- Used AI tools to assist development and checked behavior against the demonstration scenarios.

## Implementation boundaries

- Answers use rules and original policy excerpts; no large language model or vector database is connected. This is not a general-purpose semantic assistant.
- Return checks cover explicit demonstration inputs, not a complete order-management or return-approval workflow.
- Follow-up drafts remain on the current page. They do not send email or create real tickets.
- Store, product and policy content is fictional. This showcase is not evidence of a production client deployment.
- This repository contains no application implementation, customer records, credentials or backend services.

## Stack and purpose

**HTML5 · CSS3 · JavaScript · Responsive UI · Chinese/English · Policy citations · Rule-based decisions · AI-assisted development**

The project demonstrates translating a support scenario into an inspectable interaction flow, with clear boundaries between documented answers and questions requiring human confirmation.

## Content use

This repository is public for portfolio viewing. Application source code is not distributed here. No additional license to copy, modify or redistribute the documentation or demonstration assets is granted.
