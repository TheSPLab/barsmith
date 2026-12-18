# Privacy Policy

**Last Updated: December 11, 2026**

## Overview

Barsmith ("the App") is a workout tracker for iPhone and Apple Watch. This Privacy Policy explains what information the App handles, where it is kept, and how you can delete it.

Workout logging and shorthand text entry run on your devices. The App has no account or sign-in. You can choose to export or share your data. If Claude is available in Log with text, you can also choose to send a description for a draft.

## What the App Stores

The App stores the following information, which you enter yourself:

- **Profile:** the name, age, height, body weight, training goal, and preferred weight unit (lbs or kg) you enter during setup or in Settings. Your body weight is also used on your device to estimate the load of body-weight exercises.
- **Workouts:** the workouts you log, including exercises, sets, weights, reps, timed sets, RPE, warm-up flags, notes, start and end times, and durations.
- **Text drafts:** workout descriptions, replies to clarification questions, and proposed sets you have not saved yet.
- **Templates and exercises:** workout templates and plans you add or create, custom exercises, and your equipment list.
- **Body weight entries:** body weight entries you add on the Progress screen, plus an entry the App records when you change your weight in your profile.
- **Preferences:** settings such as your weekly workout goal, training goal, weight unit, default rest time, rest time remembered per exercise, plate calculator settings, and whether you have finished onboarding.

## How and Where It Is Stored

- Workout, profile, template, exercise, and body weight data is saved on your iPhone using Apple's Core Data framework, inside the App's private storage.
- Preferences are saved on your iPhone using Apple's standard app preferences storage (UserDefaults).
- The App does not use iCloud or CloudKit sync.
- If you back up your iPhone with iCloud Backup or to a computer, Apple's device backup may include the App's data. Those backups are controlled by you and governed by Apple's terms, not by us.

## How the Data Is Used

The App uses your local data to log workouts, show history, charts and records, suggest weights and rest times, run the rest timer, and fill in templates.

## Optional Claude Features

Log with text supports on-device shorthand. On an installation configured for Claude, turning on the Claude option and pressing **Send to Claude** sends the workout description you typed to the configured capture service. The service forwards the text to Anthropic's Claude to create a draft of your sets. When you send a clarification reply, the request includes the original description and earlier replies. The App does not attach your profile, workout history, or other saved records to the request.

You can review and edit the draft before saving it to your workout. To stop sending text, turn off the Claude option and use shorthand. Avoid including personal information in the text you send. See [Anthropic's commercial API data retention information](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) for how Anthropic handles submissions.

**Build a workout** offers offline starter workouts. If you tap **Send to Claude for a draft**, the service sends your request and the available built-in exercise names to Anthropic. If you open the builder from Training review, the editable request contains the coach’s suggestion, which may mention your training results. Opening the builder sends nothing. Remove any details you do not want to share before submitting. The app does not attach saved workouts, meals or Apple Health records. Review the proposed targets before saving.

**Training review** calculates a summary on your phone. If you choose **Review before sending**, you can see the entire request. Only **Send to Claude** submits the summary and your question through the configured service to Anthropic. The summary includes session and working-set counts for two seven-day periods, recent working sets by primary muscle group and selected built-in exercise names with session bests. Custom movements contribute to totals without their names. The app does not attach notes, your profile, meal entries or Apple Health records. The response is displayed without changing your workout log.

The workout builder automatically saves the template name, request (including any coach suggestion), exercises and targets in a protected file on your iPhone. Reopening a draft does not send it. Save the template or choose **Discard draft** to remove the draft. Stopping a request cannot recall text already submitted.

## Nutrition

Meals, dates, daily targets, saved foods and associated barcodes are stored in a private file on your iPhone. When you select a label photo, the app reads the text and barcode on your device. It does not keep a copy of the photo or send it to a server. Swipe to delete a diary entry or saved meal separately.

## Apple Health

In Settings, you can request permission to view steps, active energy, sleep, heart rate and weight. Barsmith shows the summary on screen without saving it to your profile. A separate export asks permission to write the start and end times of eligible completed strength workouts to Apple Health. Changes or deletions in Barsmith do not update those copies. Manage authorizations and exported workouts in Health.

## iPhone and Apple Watch

If you use the Apple Watch app, your iPhone and Watch exchange information about the workout in progress using Apple's WatchConnectivity framework. This includes the workout name, start time and duration, the list of exercises with target and completed sets, the last weight used, the rest timer state, and your weight unit. Sets you log on the Watch (weight, reps, and the time logged) are sent to your iPhone and saved there. The Watch stores an unconfirmed set locally, including its warm-up state and identifier, so you can retry after reopening the app. The Watch app does not keep its own copy of your workout history. This information is exchanged only between your paired devices. We do not receive it.

## Notifications

If you allow notifications, the App schedules local notifications on your iPhone to tell you when a rest timer has finished. These notifications are created on your device. The App does not use push notifications and does not send any data to deliver them.

## Exporting and Sharing

The App lets you export or share these files:

- **CSV export:** in Settings, under Export Data, you can export your workout history, a weekly summary, or your body weight entries as a CSV file. The App writes the file to its temporary folder on your iPhone and opens the iOS share sheet. You decide where it goes (for example Mail, Messages, Files, or another app), and from then on it is handled by the app or person you shared it with.
- **Share cards:** you can share an image of a personal record or a weekly summary through the iOS share sheet. The image contains only what is shown on the card.

## What We Do Not Do

The App's code contains none of the following:

- No account or sign-in
- No analytics, tracking, or advertising tools, and no advertising identifier
- No crash reporting tools or other third-party SDKs
- No location access
- No sale of your data

## Information Apple May Provide

When Barsmith is distributed through Apple's App Store, Apple may provide us with crash reports and app usage statistics if you have chosen in your device settings to share analytics with app developers. Apple collects and provides this information under its own privacy terms, not through the App. You control this in iOS Settings, not in the App.

## Retention and Deletion

Saved workout and profile records stay on your devices until you delete them. We cannot recover your local records if they are lost. Deleting a draft or the App removes the local copy. Text already sent to Claude follows the applicable provider retention terms described above.

You can delete data in the App:

- **A workout:** swipe left on it in History and tap Delete, or open it and choose Delete Workout from the menu.
- **A workout in progress:** discard it from the active workout screen.
- **A template:** open it on the Templates tab and choose Delete Template from the menu.
- **A custom exercise:** open it on the Exercises tab and choose Delete Exercise from the menu. Your workout history keeps the sets you logged with it.
- **Profile details:** change them in Settings, under Edit Profile.
- **A body weight entry:** open Progress, tap Weigh-ins, choose an entry, and tap Delete Weigh-in.

To remove all local data and preferences, delete Barsmith from your iPhone and Apple Watch. Copies inside any device backups remain until those backups are deleted.

## Children's Privacy

Barsmith does not knowingly collect information from children under 13 years of age.

## Changes to This Policy

We may update this Privacy Policy from time to time. Any changes will be reflected on this page with an updated revision date.

## Contact

If you have any questions about this Privacy Policy, please open an issue at:

- [github.com/TheSPLab/barsmith/issues](https://github.com/TheSPLab/barsmith/issues)

GitHub issues are public, so please do not include personal information or workout data in your message.
