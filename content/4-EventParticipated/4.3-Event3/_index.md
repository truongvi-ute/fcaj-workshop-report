---
title: "Event 3"
date: 2026-12-05
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City

### Event objectives

- Explore software development tools introduced at AWS re:Invent 2026.
- Learn how Kiro and AI can support the software development lifecycle.
- Build a full-stack application within a time limit.
- Practice requirements analysis, problem-solving, and time management.

### Organizers and speakers

- AWS First Cloud AI Journey.
- AWS Student Builder Group HUFLIT and the wider AWS Student Builder Group community.
- An AWS Community Builder presented the session on Kiro and AI-SDLC.

### Key highlights

#### Watch Party – AWS re:Invent 2026

The event opened with highlights from the Kiro session at AWS re:Invent 2026. The introduction helped me understand how AI can assist with programming, organizing work, and tracking progress on a software project.

#### Kiro and the AI-assisted software development lifecycle

The technical session explored how AI can support requirements analysis, planning, design, implementation, testing, deployment, and maintenance.

I was particularly interested in how to give Kiro context. When working on an existing project, I need to describe the codebase, business requirements, and constraints the tool should follow when proposing changes.

#### Build Time – Mini-hackathon

Participants had 90 minutes to use Kiro and the AgentWorks workflow to build **Take Ownership**, an online shop for refurbished laptops, phones, and tablets.

The application had two main parts.

- **The storefront** let customers search and filter devices by category and condition, view product details, manage a cart, and place orders.
- **The admin area** let the store owner add and edit products and review orders.

#### Developing the backend

During Build Time, I was responsible for the backend of [Take Ownership](https://github.com/truongvi-ute/take-ownership). I focused on two groups of APIs.

**Product management**

- Return product listings and individual product details.
- Handle search and filtering requests.
- Track stock levels, device condition, and battery percentage.
- Support adding and updating products.

**Order processing**

- Receive order details and check stock availability.
- Calculate order totals and shipping fees.
- Create orders, return order codes, and update inventory.
- Provide an order list for the administrator.

The backend enforced the following business rules.

| Scenario | Expected behavior |
| --- | --- |
| Subtotal of VND 500,000 or more | Apply free shipping |
| Subtotal below VND 500,000 | Charge VND 30,000 for shipping |
| Product sold out | Reject the order |
| Requested quantity exceeds available stock | Return an error message |
| Order placed successfully | Deduct the quantity sold from stock |

#### Results

- Built the core shopping and administration features.
- Completed the order processing APIs and integrated them with the user interface.
- Developed 20 backend test cases with pytest for shipping fees and inventory rules.
- Used GitHub to manage the source code and track changes during development.

### What I learned

#### Developing software with AI

- Provide context and business rules before asking AI for programming assistance.
- Break complex requirements into tasks with specific outcomes.
- Review the code and verify application behavior after each change.

#### Backend development

- Define the inputs, responses, and error cases for each API.
- Validate orders and keep inventory counts consistent.
- Use automated tests to check critical business rules.

#### Time management

- Prioritize required features before working on optional ones.
- Reserve time for integration and testing in the development plan.

### Applying what I learned

In future projects, I can use Kiro to analyze requirements and plan development. For each business rule, I will first write a few examples of inputs and expected results. These examples give the AI clearer instructions and help me check the code before integration.

### My experience at the event

Of the three events I attended, the Watch & Build Party gave me the most time to build a working product. With only 90 minutes, I had to identify which APIs the frontend needed first to complete the checkout flow.

One detail I remember clearly was the free shipping threshold. Two carts worth VND 499,999 and VND 500,000 differ by just one đồng, yet their shipping fees differ by VND 30,000. This example showed me why a test should cover the exact threshold. I also needed to check inventory on the backend to prevent customers from ordering more units than the shop had in stock.

Some optional features were still unfinished when time ran out. I learned to control the scope of the work and reserve time to check the features that directly affected customers. Kiro helped me implement changes faster, and I remained responsible for verifying that they met the business requirements.

<img src="/images/4-EventParticipated/aws-reinvent-2026-watch-and-build-hcmc.png" alt="A group photo at the AWS re:Invent 2026 Watch &amp; Build Party in Ho Chi Minh City" width="800" height="600" loading="lazy" style="max-width: 100%; height: auto;">
