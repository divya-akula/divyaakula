---
layout: post
title: "Building a Project Request Agent with the Standard Harness"
byline: "A hands-on introduction to instructions, topics, variables, and tools in Copilot Studio"
date: 2026-08-16 08:00:00
author: Divya Akula
categories: CopilotStudio
tags:
- Copilot Studio
- Agents
- Topics
- Power Platform
- SharePoint
- Standard Harness
cover: "/assets/posts/2026-08-16-creating-agents-with-standard-harness/creating-agents-with-standard-harness.jpeg"
thumbnail: "/assets/images/thumbnails/creating-agents-with-standard-harness.jpeg"
---

## Introduction

In my previous post, I explored the difference between Standard Harness, GitHub Copilot Harness, and Copilot Chat Harness.

In this post, we will build a small Project Request Agent to understand the fundamentals of a structured, business-process-oriented agent. The goal is not to build a production-ready solution. It is to understand the building blocks and see how they work together.

This walkthrough uses the **classic Copilot Studio experience**, which is the authoring experience for agents powered by the Standard Harness. If Copilot Studio opens in the new experience, turn off the **New experience** toggle before you begin.

## Use Case

Let’s follow a hands-on learning approach and explore the core parts of Copilot Studio through one use case.

We will build a **Project Request Agent**. A user can submit a new project request or check the status of an existing one. The agent collects the required details and calls a flow to create or retrieve a record in a SharePoint list, which acts as the external data source for this example.

The Project Request Agent is a good Standard Harness example because the process follows a defined path:

1. A user starts a project request.
2. The agent collects the required details.
3. The agent confirms the request details.
4. A flow saves the request to SharePoint.
5. The agent returns a confirmation to the user.

> 📌 **Note:** Before starting, make sure that you have access to Copilot Studio, Power Platform, and a SharePoint site where you can create a list.

## Basic Nuances of Copilot Studio

Before we build, let’s look at the building blocks we will use.

| Building block | What it does in our Project Request Agent |
|---|---|
| **Instructions** | Define the agent’s role, tone, boundaries, and the information it must collect. |
| **Topics** | Create guided conversation paths for submitting a project request or checking its status. |
| **Nodes** | Define the individual steps within a topic. Question nodes collect details, condition nodes control branching, and message or tool nodes continue the conversation or perform an action. |
| **Variables** | Hold values such as project name, objective, priority, target date, and estimated effort during the conversation. |
| **Tools** | Perform actions outside the conversation, such as creating or retrieving a SharePoint list item. |
| **Testing** | Checks successful submission, missing information, and project-status lookup. |

Questions and conditions are not separate top-level building blocks in this model. They are node types used inside topics to build the conversation path.

The key point is that tools are not simply responses. They are capabilities that let the agent call connectors, APIs, or flows. In this example, our flows provide the deterministic part of the solution: one creates a project request, while the other retrieves a project’s current status. The SharePoint list sits outside the agent as a data source; the agent reaches it through those flows and the SharePoint connector.

## What We Will Build

For this first version, we will keep the build focused on two user experiences:

1. **Submit a Project Request** — collects project name, objective, request owner, priority, target date, and estimated effort; then creates a SharePoint list item.
2. **Check Project Request Status** — lets users ask for the current status of a known project request.

We will use two flows:

- **Create Project Request** — creates a new item in the `Project Requests` SharePoint list.
- **Get Project Request Status** — finds a project request and returns its status.

## Step 1: Create the Project Requests List

Before creating the agent, we need somewhere to store project requests.

I created a SharePoint list called **Project Requests** from an Excel workbook. Importing from Excel is a quick way to turn column headings into SharePoint columns and sample rows into list items.

Create a list with these columns:

| Column | Suggested type | Example |
|---|---|---|
| Project Name | Single line of text | Customer Feedback Hub |
| Objective | Multiple lines of text | Collect feedback from customer-facing teams in one place |
| Request Owner | Single line of text | Maya Shah |
| Priority | Choice | Low, Medium, High |
| Target Date | Date | 2026-10-15 |
| Estimated Effort | Choice | Small, Medium, Large |
| Status | Choice | New, Submitted, In Review |

To import the sample workbook, open your SharePoint site and select **New** > **List** > **From Excel**. Upload the workbook, select the table or sheet to import, name the list `Project Requests`, review the inferred column types, and select **Create**.

> 💡 **Why start with sample data?** It gives the status-lookup flow something real to retrieve before the agent creates its first request.

![Screenshot placeholder: Project Requests SharePoint list with sample project records](/assets/posts/2026-08-16-creating-agents-with-standard-harness/project-requests-sharepoint-list.png)

## Step 2: Create the Standard Harness Agent

Open [Copilot Studio](https://copilotstudio.microsoft.com), make sure the **New experience** toggle is turned off, and select the environment where you created the SharePoint list.

Choose **Create blank agent**, then use these details:

| Setting | Value |
|---|---|
| Name | Project Request Agent |
| Description | Helps users submit project requests and check the status of existing requests. |
| Primary language | English |

Once the agent is created, open its **Overview** page and add the following instructions.

```text
You are a Project Request Agent.

Help users submit a new project request or check the status of an existing project request.

For a new request, collect the project name, objective, request owner, priority, target date, and estimated effort. Confirm the details with the user before creating the request.

For a status request, ask for the project name if it is missing. Return the status clearly. If no matching project is found, say so and invite the user to check the name or submit a new request.

Keep responses friendly, concise, and focused on project requests.
```

Instructions give the agent its purpose and boundaries, but they do not create integrations by themselves. We still need to add flows that can create and retrieve SharePoint items.

![Screenshot placeholder: Project Request Agent overview and instructions](/assets/posts/2026-08-16-creating-agents-with-standard-harness/project-request-agent-instructions.png)

## Step 3: Create the Create Project Request Flow

From the Copilot Studio navigation, select **Tools**, then select **New tool** > **Agent flow**. Agent flows are designed for repeatable, deterministic business processes: the flow receives inputs from the agent, performs actions, and returns a response.

Name the flow **Create Project Request**.

### Define the inputs

Add inputs for the information collected by the agent:

| Input | Type |
|---|---|
| ProjectName | Text |
| Objective | Text |
| RequestOwner | Text |
| Priority | Text |
| TargetDate | Text |
| EstimatedEffort | Text |

### Add the SharePoint action

Add a SharePoint **Create item** action. Select your SharePoint site and the `Project Requests` list, then map each flow input to its corresponding list column.

Set **Status** to `New` for every newly created request.

Finally, add the response back to the agent. Return a simple confirmation message, including the project name and the item ID if you want to expose it to the user.

Save the flow and add it to the Project Request Agent as a tool.

> 📌 **Name and describe tools clearly.** The agent uses tool names and descriptions to understand when a tool is appropriate. A name such as `Create Project Request` is far more useful than a generic name such as `Flow 1`.

![Screenshot placeholder: Create Project Request agent flow with SharePoint Create item action](/assets/posts/2026-08-16-creating-agents-with-standard-harness/create-project-request-flow.png)

## Step 4: Create the Get Project Request Status Flow

Create a second agent flow named **Get Project Request Status**.

This flow needs one input:

| Input | Type |
|---|---|
| ProjectName | Text |

Add a SharePoint **Get items** action that searches the `Project Requests` list for the supplied project name. Configure the flow so it returns the matching project's name and status.

For this learning example, use distinct project names. In a production solution, use a unique request ID or define what should happen when multiple project names match.

Add a condition after the SharePoint action:

- If a matching item is found, return the project name and status to the agent.
- If no item is found, return a clear not-found response.

Save the flow and add it to the agent as a tool.

## Step 5: Create the Submit a Project Request Topic

Go to the agent’s **Topics** page and create a new topic called **Submit a Project Request**.

Add trigger phrases such as:

- `I want to submit a project request`
- `Create a new project request`
- `I have a project idea`
- `Submit a project`

Then build the guided path with question nodes. Store each answer in a variable.

| Question | Variable |
|---|---|
| What is the project name? | `ProjectName` |
| What is the objective of this project? | `Objective` |
| Who owns the request? | `RequestOwner` |
| What is the priority: Low, Medium, or High? | `Priority` |
| What is the target date? | `TargetDate` |
| What is the estimated effort: Small, Medium, or Large? | `EstimatedEffort` |

Add a message node that summarizes the information and asks the user to confirm it. If the user confirms, add an action node that calls **Create Project Request** and maps the topic variables to the flow inputs.

If the user does not confirm, let them restart or end the conversation politely. This is a simple example of how conditions give a topic a controlled path.

![Screenshot placeholder: Submit a Project Request topic with question, confirmation, and action nodes](/assets/posts/2026-08-16-creating-agents-with-standard-harness/submit-project-request-topic.png)

## Step 6: Create the Check Project Request Status Topic

Create a second topic called **Check Project Request Status**.

Use trigger phrases such as:

- `Check my project status`
- `What is the status of my project?`
- `Project request status`
- `Where is my project request?`

Ask for the project name if the user has not already supplied it. Then add an action node that calls **Get Project Request Status** and passes the project-name variable into the flow.

The agent can then show the returned status or explain that it could not find a matching request.

## Step 7: Test the Agent

Use the test pane to run these three scenarios before publishing:

| Scenario | What to verify |
|---|---|
| Successful submission | The agent collects every value, asks for confirmation, creates a SharePoint item, and returns a clear success message. |
| Missing information | The agent asks for the missing detail instead of submitting an incomplete request. |
| Status lookup | The agent finds a known project and returns its current status; it handles an unknown project gracefully. |

After a successful submission, open the SharePoint list and confirm that the new item has the correct values and that its status is `New`.

![Screenshot placeholder: Testing pane showing a successful project request submission](/assets/posts/2026-08-16-creating-agents-with-standard-harness/project-request-agent-test.png)

## What This Build Taught Me

This small agent is intentionally structured. It does not need to decide between many open-ended paths. It gathers known information, applies simple validation, calls a deterministic flow, and stores the outcome in a known system.

That is exactly why it is a useful Standard Harness example.

The agent provides the conversational experience. Topics provide the guided conversation paths. Variables carry data through those paths. Agent flows perform the repeatable work. SharePoint gives us a simple system of record.

## Where We Go Next

In the next post, I will move to the GitHub Copilot Harness and explore what changes when the work becomes more reasoning-heavy and less deterministic. We will look at skills, tools, and how the authoring experience differs from this Standard Harness build.

## Resources

- [Create and delete agents powered by the Standard Harness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-first-bot)
- [Use shared tools from the Tools page](https://learn.microsoft.com/en-us/microsoft-copilot-studio/library-add-actions)
- [Create a SharePoint list from an Excel spreadsheet](https://support.microsoft.com/en-us/sharepoint/lists/data-and-lists/create-a-list-based-on-a-spreadsheet)
