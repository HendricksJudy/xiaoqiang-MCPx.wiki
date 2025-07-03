Welcome to the xiaoqiang-MCPx wiki!
xiaoqiang‑MCPx Wiki
Overview
xiaoqiang‑MCPx is a lightweight implementation of an MCP (Model Context Protocol) server. It exposes cancer‑related knowledge tools and provides an asynchronous JSON‑RPC 2.0 interface.
The server includes built‑in authentication, session validation, and rate limiting.

Key features from the project:

Knowledge base queries and medical resource lookups

Medical report analysis and clinical trial search

Travel planning, insurance policy queries, and drug info

Simple in‑memory caching and structured metrics logging

Configurable capabilities via server/get_capabilities

Relevant code excerpts appear in the repository’s server module.

Running the Server
Ensure Python 3.9+ is installed. Start the server with:

python -m src.server.mcp_server
Requests follow the JSON‑RPC 2.0 format. For example, you can list all tools using:

{"jsonrpc": "2.0", "id": "1", "method": "tools/list", "params": {}}
Environment variables are used for token and session checks:

MCP_TOKEN – required for authentication

MCP_SESSION_ID – optional session validation

If either check fails, an error is returned as defined in the security modules.

Tools Summary
Each tool lives in src/tools/ and is decorated with caching and error‑handling helpers. Tools currently include:

KnowledgeBase – provides cancer information

MedicalResources – lists hospitals and locations

ReportAnalysis – basic medical report analyzer

ClinicalTrials – lookup for clinical trial information

TravelPlanner – routes for medical travel

InsurancePolicy – regional insurance policy queries

DrugInfo – simple drug information database

These tools can be called using the tools/call method of the server.

Metrics and Logging
Metrics are recorded for every tool call and logged with structlog. They track counts, successes, and response times. Logs can be consumed for monitoring or debugging.

Compliance
The project follows the Model Context Protocol guidelines:

Communication over JSON‑RPC 2.0

Capabilities exposed through server/get_capabilities

Tools and resources modularized

Input/output models validated via pydantic

Security measures to prevent abuse

Details are outlined in docs/MCP_COMPLIANCE.md

Running Tests
The repository includes pytest cases for all main components. To run tests:

pytest
The tests cover tool functionality, capability retrieval, token validation, rate limiting, and error handling.