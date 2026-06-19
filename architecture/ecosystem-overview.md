# Ecosystem Overview

This ecosystem is designed as a modular personal AI automation stack.

## Core idea

A central agent receives tasks from messaging channels, decides which tools or integrations are needed, executes actions in a controlled environment, and returns concise results to the user.

## Main layers

1. **User interface layer**
   - Telegram
   - Discord
   - Optional web/dashboard interface

2. **Agent orchestration layer**
   - Main agent runtime
   - Skill/task routing
   - Tool execution
   - Scheduled jobs

3. **Integration layer**
   - LLM providers
   - Gmail/IMAP/SMTP
   - GitHub
   - Media generation APIs
   - Workflow automation systems

4. **Infrastructure layer**
   - Docker containers
   - Persistent volumes
   - Environment variables
   - Logs with redaction
   - Backup strategy

## Portfolio focus

This repository documents the architecture without exposing private production data.
