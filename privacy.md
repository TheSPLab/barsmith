# Privacy Policy

**Last Updated: November 22, 2026**

## Overview

Barsmith ("the App") is a workout tracker for iPhone and Apple Watch. This Privacy Policy explains what information the App handles, where it is kept, and how you can delete it.

The short version: everything you enter stays on your own devices unless you choose to export or share it. The App has no account, no sign-in, and no servers. The App never sends the data you enter in it to us (the developer).

## What the App Stores

The App stores the following information, which you enter yourself:

- **Profile:** the name, age, height, body weight, training goal, and preferred weight unit (lbs or kg) you enter during setup or in Settings. Your body weight is also used on your device to estimate the load of body-weight exercises.
- **Workouts:** the workouts you log, including exercises, sets, weights, reps, timed sets, RPE, warm-up flags, notes, start and end times, and durations.
- **Templates and exercises:** workout templates and plans you add or create, custom exercises, and your equipment list.
- **Body weight entries:** body weight entries you add on the Progress screen, plus an entry the App records when you change your weight in your profile.
- **Preferences:** settings such as your weekly workout goal, training goal, weight unit, default rest time, rest time remembered per exercise, plate calculator settings, and whether you have finished onboarding. The App also keeps a copy of the name you enter during setup in this preferences storage.

## How and Where It Is Stored

- Workout, profile, template, exercise, and body weight data is saved on your iPhone using Apple's Core Data framework, inside the App's private storage.
- Preferences are saved on your iPhone using Apple's standard app preferences storage (UserDefaults). This includes the copy of the name you entered during setup. The App does not currently read that copy, and changing your name later in Edit Profile does not update or remove it. It is removed when you delete the App.
- The App does not use iCloud or CloudKit sync. Your data is not copied to any server by the App.
- If you back up your iPhone with iCloud Backup or to a computer, Apple's device backup may include the App's data. Those backups are controlled by you and governed by Apple's terms, not by us.

## How the Data Is Used

Your data is used only on your devices, to provide the App's features: logging workouts, showing history, progress charts, personal records and statistics, suggesting weights and rest times, running the rest timer, and filling in templates. It is not used for advertising, profiling, or any other purpose.

## iPhone and Apple Watch

If you use the Apple Watch app, your iPhone and Watch exchange information about the workout in progress using Apple's WatchConnectivity framework. This includes the workout name, start time and duration, the list of exercises with target and completed sets, the last weight used, the rest timer state, and your weight unit. Sets you log on the Watch (weight, reps, and the time logged) are sent to your iPhone and saved there. The Watch app does not keep its own copy of your workout history. This information is exchanged only between your paired devices. We do not receive it.

## Notifications

If you allow notifications, the App schedules local notifications on your iPhone to tell you when a rest timer has finished. These notifications are created on your device. The App does not use push notifications and does not send any data to deliver them.

## Exporting and Sharing

The App only sends data off your device when you choose to:

- **CSV export:** in Settings, under Export Data, you can export your workout history, a weekly summary, or your body weight entries as a CSV file. The App writes the file to its temporary folder on your iPhone and opens the iOS share sheet. You decide where it goes (for example Mail, Messages, Files, or another app), and from then on it is handled by the app or person you shared it with.
- **Share cards:** you can share an image of a personal record or a weekly summary through the iOS share sheet. The image contains only what is shown on the card.

## What We Do Not Do

The App's code contains none of the following:

- No account or sign-in
- No collection of data by us, and no servers operated by us
- No analytics, tracking, or advertising tools, and no advertising identifier
- No crash reporting tools or other third-party SDKs
- No location access
- No Apple Health (HealthKit) access
- No sale or sharing of your data with third parties

## Information Apple May Provide

When Barsmith is distributed through Apple's App Store, Apple may provide us with crash reports and app usage statistics if you have chosen in your device settings to share analytics with app developers. Apple collects and provides this information under its own privacy terms, not through the App. You control this in iOS Settings, not in the App.

## Retention and Deletion

Your data stays on your devices until you delete it. Because the App never sends the data you enter in it to us, there is nothing for us to delete on our side, and we cannot recover your data if it is lost.

You can delete data in the App:

- **A workout:** swipe left on it in History and tap Delete, or open it and choose Delete Workout from the menu.
- **A workout in progress:** discard it from the active workout screen.
- **A template:** open it on the Templates tab and choose Delete Template from the menu.
- **A custom exercise:** open it on the Exercises tab and choose Delete Exercise from the menu. Your workout history keeps the sets you logged with it.
- **Profile details:** change them in Settings, under Edit Profile. This does not change the copy of your setup name kept in preferences storage (see How and Where It Is Stored); deleting the App removes it.

The App does not currently offer a single "delete all data" option, and individual body weight entries cannot currently be deleted. To remove all of the App's data, including body weight entries and preferences, delete Barsmith from your iPhone, and from your Apple Watch if installed. This removes the App's data from those devices. Copies inside any device backups you made remain until those backups are deleted.

## Children's Privacy

Barsmith does not knowingly collect any information from children under 13 years of age. The App does not send any information to us from anyone, including children; see Information Apple May Provide for the information Apple may share.

## Changes to This Policy

We may update this Privacy Policy from time to time. Any changes will be reflected on this page with an updated revision date.

## Contact

If you have any questions about this Privacy Policy, please open an issue at:

- [github.com/TheSPLab/barsmith/issues](https://github.com/TheSPLab/barsmith/issues)

GitHub issues are public, so please do not include personal information or workout data in your message.
