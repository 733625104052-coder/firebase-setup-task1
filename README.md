# Firebase Project Setup

This task shows how I set up a Firebase project on the free Spark plan and created a Firestore database.

## What I did

1. Opened the Firebase console and created a new project (`firebase-demo52`).
2. Checked that the project is on the Spark plan (free, $0/month).
3. Created a Firestore database in `asia-south1 (Mumbai)`.
4. Chose Production mode so that data is not open to everyone.
5. Added a `students` collection with a test document (`name`, `task`).
6. Saved the security rules in `firestore.rules`.

## How to see it working

Screenshots are in the `screenshots/` folder:

- Project overview and Spark plan: `screenshots/1-project.png`
- Database region: `screenshots/2-region.png`
- Security rules: `screenshot/3-rules.png)
- Data in Firestore: `screenshots/4-data.png`

![Project overview](screenshots/1-project.png)
![Region](screenshots/2-region.png)
![Rules](screenshots/3-rules.png)
![Data](screenshots/4-data.png)

## What I learned

- The Firestore region cannot be changed later, and it affects speed for users.
- Test mode leaves the data open for anyone, so Production mode is safer.
- The Spark plan is free and does not need a credit card.
- Secrets like API keys and service account files must never be committed to GitHub.

## Cost and cleanup

I used only the free Spark plan. No paid resources were created, so there was nothing that could be charged.

## Security

No passwords, API keys or secret files are in this repo.

## AI use

I used Claude (an AI assistant) to understand the steps and get help when I was stuck with errors. I did the setup, screenshots and upload myself.rebase-setup-task1
