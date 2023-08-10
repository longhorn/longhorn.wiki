# Logging 

## Reduce the number of logs
- Prevent repeated logs happening in the resync reconciling loop or monitors
- When doing an operation, log before with `.Info("Ving + ...")` and no need to log after the operation is successful since if there is any error, it will be returned and reported in the caller function.
- If an error will be returned/bubbled up, no need to log the error but just enrich the error message with an error wrapper and return it for the upper function to handle and log the error.

## Wording
- For log messages, need to try starting with a capitalized Verb word with different tenses `(V+ing, V+ed)`.
    - If there is an error, needs to wrap in the logger instead of string interpolation in the message directly.
- For errors to return, need to try starting with a lowercase Verb word with different tenses `(V+ing, V+ed)`.

## Level convention
Longhorn by default use `Info` for the logging level, since we rely on users' support bundles to help debug the issue. We tend to minimize the number of `Debug` messages since they will not be shown in the support bundles by default.

- **Info**: Used to track the change of states or the start of operations. These messages can help us to observe behaviors or debug issues.
- **Warn**: Used for errors or abnormal behaviors which have been handled and won't affect and break this reconcile loop.
- **Error**: Used for errors not being handled and will break this reconcile loop. Should be only used in the top caller function that catches the error.
