# AthMeet

A social app for athletes, built as my BSc Computer Science thesis at Eötvös Loránd University (2021).

AthMeet works like a small social network (posts, comments, likes, follows, private chat) with one feature built for athletes: **Athlete Finder**, which matches you with people who play the same sport at the same level of experience.

## Features

- **Feed:** create posts with images, like, comment and reply to comments
- **Profiles:** edit your profile, set your main sport and level, follow other athletes
- **Athlete Finder:** filter other users by main sport and level of experience
- **Private messages:** one-to-one chat rooms, and sharing a post into a chat
- **Accounts:** sign-up and sign-in with email verification

## Tech stack

| Layer | Technology |
| --- | --- |
| Mobile app | React Native (Expo SDK 41), TypeScript, React Navigation |
| API | GraphQL on AWS AppSync, generated with AWS Amplify |
| Auth | Amazon Cognito |
| Storage | Amazon S3 for images, DynamoDB for data |

The data model has eight types: `User`, `Post`, `Comment`, `Like`, `Follow`, `ChatRoom`, `ChatRoomUser` and `Message`. See [`src/amplify/backend/api/dev/schema.graphql`](src/amplify/backend/api/dev/schema.graphql).

## Repository layout

- [`Docs/`](Docs) contains the full thesis document: requirements, design, implementation and testing
- [`src/`](src) contains the Expo project
  - `screens/` holds the 15 screens (home feed, Athlete Finder, chat, profile and more)
  - `components/` holds the reusable UI components
  - `amplify/` holds the backend definition

## Running it

```bash
cd src
npm install
npm start
```

The app expects an Amplify backend. Run `amplify init` and `amplify push` in `src/` to create your own from the included definition. The original backend is no longer running.

## Status

This is a finished thesis project from 2021 and is not maintained. The dependencies are from that time.
