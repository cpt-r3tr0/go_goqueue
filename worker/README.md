# worker

This folder holds background job execution code.

## Purpose
- Pull jobs from the queue and process them asynchronously.

## Should contain
- Worker pool logic.
- Job handlers.
- Retry, shutdown, and panic recovery behavior.
