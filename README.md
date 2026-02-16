# MyEman AI-Powered Customer Service Center: System Specification

**Author:** Manus AI
**Date:** February 16, 2026
**Version:** 1.0

## 1. Introduction

This document provides a detailed technical and functional specification for the MyEman AI-Powered Customer Service Center. The objective of this initiative is to build a state-of-the-art, integrated support system within the MyEman client portal. This system will provide subscribed companies with instant, 24/7 assistance through an AI-powered chatbot, a robust ticketing system, and a seamless live chat handoff to human agents, thereby enhancing user satisfaction, improving operational efficiency, and delivering a world-class customer experience.

The specification is based on a thorough analysis of the existing MyEman portal codebase, database structure, and backend services. It outlines the proposed architecture, data models, user flows, and implementation roadmap required to bring this vision to life.

## 2. System Overview

The AI Customer Service Center is designed as a unified support hub, integrating three core components into the existing client portal:

1.  **AI Assistant:** An intelligent, multilingual chatbot that serves as the first point of contact. It leverages the existing `ai-assistant` Supabase function, powered by Google's Gemini 2.5 Pro via the Lovable AI Gateway, to provide instant answers, perform data analysis, and guide users.

2.  **Ticketing System:** An enhanced version of the current basic ticketing functionality. This will be a full-featured system for creating, tracking, and managing support requests, complete with status updates, conversation threads, and SLA monitoring.

3.  **Live Chat with Human Handoff:** A new real-time chat solution that allows users to seamlessly transition from a conversation with the AI Assistant to a human Customer Service Representative (CSR) during business hours. CSRs will have access to the full AI conversation history for context.

These components will be accessible through a new, dedicated **"Support Center"** page within the client portal. All interactions will be governed by the existing user authentication and role-based access control (RBAC) systems.


## 3. Data Model

To support the new functionalities, several enhancements to the existing Supabase database schema are required. This involves creating new tables for the live chat system and ticket conversations, and extending the existing `support_tickets` table.

### 3.1. `support_tickets` Table (Extended)

The existing `support_tickets` table will be augmented with additional columns to support advanced features like ticket prioritization, agent assignment, and Service Level Agreement (SLA) tracking.

| Column Name      | Data Type                 | Description                                                                                             | Nullable |
| ---------------- | ------------------------- | ------------------------------------------------------------------------------------------------------- | -------- |
| `id`             | `UUID`                    | Primary key for the ticket.                                                                             | No       |
| `ticket_number`  | `SERIAL`                  | A unique, auto-incrementing integer for user-friendly referencing.                                      | No       |
| `user_id`        | `UUID`                    | Foreign key referencing `profiles.id` of the user who created the ticket.                               | No       |
| `company_id`     | `UUID`                    | Foreign key referencing `companies.id`.                                                                 | Yes      |
| `order_id`       | `UUID`                    | Foreign key referencing `orders.id` if the ticket is related to a specific order.                       | Yes      |
| `category`       | `VARCHAR(50)`             | The category of the support request (e.g., 'order_issue', 'technical_issue').                           | No       |
| `subject`        | `TEXT`                    | The subject line of the ticket, provided by the user.                                                   | No       |
| `status`         | `VARCHAR(20)`             | The current status of the ticket (e.g., 'open', 'in_progress', 'resolved', 'closed'). Default: 'open'. | No       |
| `priority`       | `VARCHAR(20)`             | The priority level of the ticket (e.g., 'low', 'medium', 'high', 'urgent'). Default: 'medium'.          | No       |
| `assigned_to`    | `UUID`                    | Foreign key referencing `profiles.id` of the CSR assigned to the ticket.                                | Yes      |
| `created_at`     | `TIMESTAMP WITH TIME ZONE`| Timestamp when the ticket was created.                                                                  | No       |
| `updated_at`     | `TIMESTAMP WITH TIME ZONE`| Timestamp when the ticket was last updated.                                                             | No       |
| `resolved_at`    | `TIMESTAMP WITH TIME ZONE`| Timestamp when the ticket was marked as resolved.                                                       | Yes      |
| `closed_at`      | `TIMESTAMP WITH TIME ZONE`| Timestamp when the ticket was closed.                                                                   | Yes      |

### 3.2. `ticket_messages` Table (New)

This new table will store the conversational history for each support ticket, allowing for a threaded view of the interaction between the user and the CSR.

| Column Name   | Data Type                 | Description                                                                    | Nullable |
| ------------- | ------------------------- | ------------------------------------------------------------------------------ | -------- |
| `id`          | `UUID`                    | Primary key for the message.                                                   | No       |
| `ticket_id`   | `UUID`                    | Foreign key referencing `support_tickets.id`.                                  | No       |
| `user_id`     | `UUID`                    | Foreign key referencing `profiles.id` of the message sender.                   | No       |
| `message`     | `TEXT`                    | The content of the message.                                                    | No       |
| `created_at`  | `TIMESTAMP WITH TIME ZONE`| Timestamp when the message was created.                                        | No       |

### 3.3. `ticket_attachments` Table (New)

This table will manage files attached to ticket messages.

| Column Name   | Data Type                 | Description                                                                    | Nullable |
| ------------- | ------------------------- | ------------------------------------------------------------------------------ | -------- |
| `id`          | `UUID`                    | Primary key for the attachment.                                                | No       |
| `message_id`  | `UUID`                    | Foreign key referencing `ticket_messages.id`.                                  | No       |
| `file_url`    | `TEXT`                    | The URL of the uploaded file in Supabase Storage.                              | No       |
| `file_name`   | `TEXT`                    | The original name of the uploaded file.                                        | No       |
| `file_type`   | `VARCHAR(100)`            | The MIME type of the file.                                                     | No       |
| `created_at`  | `TIMESTAMP WITH TIME ZONE`| Timestamp when the attachment was created.                                     | No       |

### 3.4. `live_chat_sessions` Table (New)

This table will track active and past live chat sessions between users and CSRs.

| Column Name           | Data Type                 | Description                                                                                               | Nullable |
| --------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------- | -------- |
| `id`                  | `UUID`                    | Primary key for the session.                                                                              | No       |
| `user_id`             | `UUID`                    | Foreign key referencing `profiles.id` of the user.                                                        | No       |
| `company_id`          | `UUID`                    | Foreign key referencing `companies.id`.                                                                   | Yes      |
| `csr_id`              | `UUID`                    | Foreign key referencing `profiles.id` of the assigned CSR.                                                | Yes      |
| `status`              | `VARCHAR(20)`             | The status of the chat (e.g., 'queued', 'active', 'ended', 'abandoned'). Default: 'queued'.             | No       |
| `ai_conversation_id`  | `UUID`                    | Foreign key referencing `ai_assistant_conversations.id` for context handoff.                              | Yes      |
| `created_at`          | `TIMESTAMP WITH TIME ZONE`| Timestamp when the chat session was initiated.                                                            | No       |
| `started_at`          | `TIMESTAMP WITH TIME ZONE`| Timestamp when a CSR joined the chat.                                                                     | Yes      |
| `ended_at`            | `TIMESTAMP WITH TIME ZONE`| Timestamp when the chat session ended.                                                                    | Yes      |

### 3.5. `live_chat_messages` Table (New)

This table will store the messages for each live chat session.

| Column Name   | Data Type                 | Description                                                                    | Nullable |
| ------------- | ------------------------- | ------------------------------------------------------------------------------ | -------- |
| `id`          | `UUID`                    | Primary key for the message.                                                   | No       |
| `session_id`  | `UUID`                    | Foreign key referencing `live_chat_sessions.id`.                               | No       |
| `sender_id`   | `UUID`                    | Foreign key referencing `profiles.id` of the message sender.                   | No       |
| `sender_role` | `VARCHAR(20)`             | The role of the sender ('user' or 'csr').                                      | No       |
| `message`     | `TEXT`                    | The content of the message.                                                    | No       |
| `created_at`  | `TIMESTAMP WITH TIME ZONE`| Timestamp when the message was created.                                        | No       |


## 4. Functional Requirements

This section details the functional requirements for each component of the AI Customer Service Center.

### 4.1. AI Assistant

The AI Assistant will be the first point of contact for users seeking support. It builds upon the existing, powerful `AIAssistantChatbot.tsx` component and its corresponding backend function.

#### 4.1.1. Core Functionality (Existing)

- **24/7 Availability:** The assistant will be available at all times through the floating chat widget.
- **Multilingual Support:** It will continue to support all 10 existing languages, automatically detecting and responding in the user's language.
- **Company Context Awareness:** The assistant will have access to the client's company data, including employees, documents, orders, and services, to provide personalized and context-aware responses.
- **Service & Pricing Information:** It can answer questions about all MyEman services, including descriptions, pricing, estimated timelines, and requirements, by drawing from the `services` and `service_categories` tables.
- **Order Status Inquiry:** Users can ask for the status of their recent orders. The assistant will fetch this information from the `orders` table.
- **Document Analysis:** The assistant will continue to provide proactive analysis of company and employee documents, flagging expired or soon-to-expire documents and data inconsistencies.
- **Document Upload:** Users can upload documents directly into the chat for analysis or to ask questions about them.

#### 4.1.2. New & Enhanced Functionality

- **Human Handoff Trigger:** A new mechanism will be implemented to allow users to request a transfer to a human agent. This will be a dedicated button within the chat interface labeled "Talk to a Human".
- **Sentiment Analysis:** The AI will be programmed to detect user frustration or negative sentiment. If a user expresses significant dissatisfaction, the assistant will proactively offer to transfer them to a human agent.
- **Knowledge Base Integration:** The assistant will be trained on a new knowledge base (FAQ section) to answer common questions more efficiently before resorting to a full data analysis.


### 4.2. Ticketing System

The ticketing system will be a complete overhaul of the current basic functionality, providing a structured and transparent way for clients to manage support requests.

#### 4.2.1. Ticket Creation

Users will be able to create tickets through multiple entry points:

- **Support Center Page:** A dedicated form will allow users to create a new ticket by selecting a category, defining a subject, and writing a detailed message.
- **From an Order:** A "Get Help" button on the order detail page will pre-fill the ticket form with the relevant order ID.
- **From the AI Assistant:** If a user's issue cannot be resolved by the AI, the assistant can offer to create a ticket on their behalf, using the conversation history as the initial message.

#### 4.2.2. Ticket Management (Client View)

A new "My Tickets" section within the Support Center will provide clients with a comprehensive view of their support history. This interface will include:

- **Ticket List:** A paginated and searchable list of all tickets submitted by the user or their company, displaying Ticket #, Subject, Status, Priority, and Last Updated date.
- **Filtering and Sorting:** Users can filter tickets by status (Open, In Progress, Resolved, Closed) and priority, and sort by creation or update date.
- **Ticket Detail View:** Clicking on a ticket will open a detailed view showing the full conversation thread between the user and the CSR, including all messages and attachments.
- **Replying to Tickets:** Users can add new messages and attachments to their open tickets.
- **Closing and Reopening Tickets:** Users will have the ability to mark a resolved ticket as closed or reopen a closed ticket if the issue persists.

#### 4.2.3. Ticket Management (Admin View)

A new dashboard will be created for CSRs and Admins to manage the entire ticketing lifecycle.

- **Ticket Queues:** Tickets will be organized into queues (e.g., Unassigned, My Tickets, High Priority).
- **Assignment:** Admins or team leads can assign tickets to specific CSRs.
- **Internal Notes:** CSRs can add private notes to a ticket that are not visible to the client.
- **Status and Priority Updates:** CSRs can change the status and priority of a ticket as it is being worked on.
- **SLA Monitoring:** The system will track the time to first response and time to resolution, flagging tickets that are approaching or have breached their SLA.
- **Canned Responses:** CSRs will have access to a library of pre-written responses for common issues to ensure consistency and speed.


### 4.3. Live Chat with Human Handoff

The live chat system will provide real-time support during business hours (9 AM - 6 PM, Sunday-Thursday) and will be seamlessly integrated with the AI Assistant.

#### 4.3.1. Handoff Process

The transition from AI to a human agent will be smooth and context-aware.

- **User-Initiated Handoff:** When a user clicks the "Talk to a Human" button in the AI chat, the system will check for agent availability.
- **AI-Initiated Handoff:** If the AI detects user frustration or determines it cannot solve the problem, it will proactively ask the user if they would like to speak with a human agent.
- **Queueing:** If all agents are busy, the user will be informed of their position in the queue and the estimated wait time. They will have the option to wait or create a support ticket instead.
- **Context Transfer:** Upon connection, the CSR will receive the entire transcript of the user's conversation with the AI Assistant, ensuring they have full context without requiring the user to repeat themselves.

#### 4.3.2. CSR Live Chat Dashboard

CSRs will manage incoming chats through a dedicated dashboard with the following features:

- **Chat Notifications:** Audible and visual alerts for new incoming chats.
- **Accept/Decline:** CSRs can accept new chats from the queue. If a chat is not accepted within a certain timeframe, it will be re-queued for another agent.
- **Concurrent Chats:** CSRs will be able to handle multiple chat sessions simultaneously, with each session in a separate tab or window within the dashboard.
- **Chat Interface:** A standard chat interface will allow for real-time messaging with the user. CSRs will also be able to send and receive file attachments.
- **Post-Chat Actions:** At the end of a chat, the CSR can link the conversation to an existing support ticket, create a new ticket from the chat, or simply close the session. The full chat transcript will be saved and associated with the user's profile.


### 4.4. Support Center Page

A new, dedicated page at the `/client/support` route will serve as the central hub for all customer service activities. This page will be added to the main client portal navigation sidebar.

The Support Center will feature a tabbed interface to provide easy access to all support components:

- **AI Assistant Tab:** This tab will feature the familiar AI chat interface, providing immediate access to the chatbot for quick questions and analysis.
- **My Tickets Tab:** This will house the new ticket management interface, allowing users to view, track, and respond to their support tickets.
- **Live Chat Tab:** During business hours, this tab will be active, allowing users to initiate a live chat session with a CSR. Outside of business hours, this tab will be disabled and will display the support hours.
- **FAQ / Knowledge Base Tab:** This section will present a searchable and categorized list of frequently asked questions and answers, allowing users to find solutions to common problems without needing to contact support.

### 4.5. Backend and Notifications

The backend, built on Supabase, will be expanded to support the new features, with a strong focus on automated email notifications to keep users and admins informed.

- **Ticket Update Notifications:** The `send-notification-email` function will be triggered whenever a support ticket is updated. Emails will be sent to the client when a CSR responds to their ticket or changes its status. CSRs will receive an email when a new ticket is assigned to them.
- **Live Chat Notifications:** When a user is in a queue for live chat, they will receive an in-app notification when an agent becomes available.
- **SLA Breach Alerts:** A scheduled Supabase function will run periodically to check for tickets that are approaching their SLA deadlines. If a ticket is at risk of breaching its SLA, an email notification will be sent to the assigned CSR and their manager.
- **Database Policies:** Row-Level Security (RLS) policies will be implemented for all new tables to ensure that users can only access their own data and that CSRs can only access the data required for their role.


## 5. Implementation Roadmap

The development of the AI Customer Service Center will be executed in a phased approach to ensure a smooth rollout and allow for iterative feedback and improvement.

### Phase 1: Ticketing System Enhancement (2 Weeks)

- **Backend:**
    - Extend the `support_tickets` table schema in Supabase.
    - Create the new `ticket_messages` and `ticket_attachments` tables.
    - Implement backend logic for creating, updating, and managing tickets.
    - Set up email notifications for ticket updates using the existing `send-notification-email` function.
- **Frontend:**
    - Build the client-side "My Tickets" page with list, detail, and reply functionality.
    - Develop the admin-side ticket management dashboard.
    - Integrate ticket creation from the "Contact Support" modal and order details page.

### Phase 2: Live Chat & Human Handoff (3 Weeks)

- **Backend:**
    - Create the `live_chat_sessions` and `live_chat_messages` tables.
    - Develop a new Supabase Edge Function to manage live chat sessions, including queueing and agent assignment.
    - Implement the logic for handing off a conversation from the AI to a human agent, including the transfer of conversation history.
- **Frontend:**
    - Build the CSR live chat dashboard for managing incoming chats.
    - Integrate the "Talk to a Human" functionality into the `AIAssistantChatbot` component.
    - Develop the user-facing live chat interface.

### Phase 3: Support Center Integration & Launch (1 Week)

- **Frontend:**
    - Create the new `/client/support` page with its tabbed interface.
    - Integrate the AI Assistant, Ticketing System, and Live Chat components into the Support Center.
    - Add the "Support Center" link to the main client portal navigation.
- **Deployment:**
    - Conduct final testing and quality assurance.
    - Deploy all new backend and frontend components to production.
    - Announce the new features to subscribed clients.

## 6. User Flow

This section outlines the primary user journeys through the new AI Customer Service Center.

### 6.1. User Needs Help with an Order

1.  The user navigates to the detail page for a specific order.
2.  They click the "Get Help with this Order" button.
3.  The ticketing modal opens, with the order ID pre-filled.
4.  The user fills in the subject and message and submits the form.
5.  A new ticket is created, and the user receives an email confirmation.
6.  A CSR is assigned the ticket and responds. The user receives an email notification of the new message.
7.  The user can view the response and continue the conversation in the "My Tickets" section of the Support Center.

### 6.2. User Has a General Question

1.  The user opens the AI Assistant chat widget.
2.  They type their question (e.g., "How much does a visa renewal cost?").
3.  The AI Assistant instantly provides the answer based on its knowledge of the service catalog.
4.  The user's query is resolved without needing human intervention.

### 6.3. AI Cannot Solve the User's Problem

1.  The user asks the AI Assistant a complex question that it cannot answer.
2.  The AI recognizes its limitation and offers to connect the user with a human agent.
3.  The user agrees and clicks "Talk to a Human".
4.  The system checks for agent availability and places the user in the queue.
5.  A CSR accepts the chat. The full AI conversation is displayed in the CSR's dashboard.
6.  The CSR greets the user and seamlessly continues the conversation, resolving the issue in real-time.
