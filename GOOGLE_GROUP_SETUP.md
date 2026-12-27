# How to Set Up a Google Group for Google Play Closed Testing

Using a public Google Group lets external Android testers opt in to your closed testing track immediately without manually editing CSV email lists inside Play Console.

Full web guide: [variablex.app/guides/google-group-setup-closed-testing](https://variablex.app/guides/google-group-setup-closed-testing)

## Step 1: Create the Google Group

1. Open [groups.google.com](https://groups.google.com/) using any personal Gmail account (Google Workspace is not required).
2. Click **Create group**.
3. Pick a clean group email such as `yourapp-beta@googlegroups.com`.
4. Set privacy permissions as follows:

| Setting | Recommended Value | Why |
| --- | --- | --- |
| Who can search for group | Anyone on the web | Testers can find the group link cleanly |
| Who can join group | Anyone on the web | Instant opt-in without manual approval bottlenecks |
| Who can view conversations | Group members or Managers only | Keeps the group tidy |
| Who can post | Group managers only | Prevents spam posts from members |
| Who can view members | Group managers only | Protects tester email privacy |

5. Create the group and copy the group URL (`https://groups.google.com/g/yourapp-beta`).

## Step 2: Link the Group in Google Play Console

1. Open **Google Play Console > Testing > Closed testing > Manage track**.
2. Go to the **Testers** tab and choose **Google Groups**.
3. Enter `yourapp-beta@googlegroups.com` and click **Save changes**.
4. Open **Publishing overview** and click **Send changes for review**.
5. Copy your **Join on the web** link (`https://play.google.com/apps/testing/com.your.package`) from the bottom of the Testers tab.

## Troubleshooting: "App not available"

If a tester joins the group and still sees `"App not available"` on Google Play, check these three items:

1. **Account mismatch:** The tester joined the Google Group with Gmail Account A, but their browser or Play Store opened the opt-in link using Gmail Account B.
2. **Country targeting:** The tester’s country is unchecked under **Closed testing > Countries / regions**.
3. **Unpublished track change:** You clicked Save changes on the Testers tab, but did not click **Send changes for review** in **Publishing overview**.
