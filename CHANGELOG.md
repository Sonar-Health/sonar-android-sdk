# Changelog

## 0.1.9

- Incremental sync combines small changes across data types into fewer uploads. Sync positions advance only after the upload succeeds.
- Changing the API host for the same app preserves the session and sync position.

## 0.1.8

- A user who signs back in on a phone where another account signed in meanwhile picks the connection
  back up, and the sync goes on where it stopped instead of importing the whole history again. Each
  installation keeps the sync position of its last five signed-out users.

## 0.1.7

- The first Android release: Health Connect and Samsung Health, at the same version as the iOS SDK.
