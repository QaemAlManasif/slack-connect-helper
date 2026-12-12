# Set up Slack Connect with the Slack Connect Helper

> The latest version of this guide is at **[qaemdev.com/guides/slack-connect-setup](https://qaemdev.com/guides/slack-connect-setup)**.

Slack Connect puts your unread channels and DMs, the messages that mention you, your status and quick messages on the XENEON EDGE. The widget gets its data through the Slack Connect Helper, a free app for Windows, which also holds your Slack sign-in. You install the helper, import the widget, then allow Slack Connect on Slack's own page in your browser.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE** with **iCUE 5.45 or newer**, on Windows.
> - **The Slack Connect Helper**, free. Step 1 installs it.
> - **A Slack account.** Your workspace's admins may need to approve the app first.

## Step 1: Install the Slack Connect Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Slack Connect Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/slack-connect-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Slack Connect Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Slack Connect before, your settings and sign-in carry over: they live in `%LOCALAPPDATA%\QaemHub\data\slack`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought Slack Connect on qaemdev.com, it's under [Account → Downloads](https://qaemdev.com/account/downloads). The [product page](https://qaemdev.com/products/slack-connect) links to both.
2. Double-click the file, and iCUE imports it.
3. If nothing happens, open iCUE, go to the **Widgets** section for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Drag **Slack Connect** onto a screen area of your EDGE. It lays itself out for any size, horizontal or vertical.

Its settings appear beside the layout in iCUE. Pick a **Widget type**: **Unreads**, **Mentions**, **Status**, **Quick send** or **Pinned channels**. Then pick a **Design**: **Inbox**, **Counter**, **Tiles** or **Rail**. Add the widget more than once to give each copy its own job.

## Step 4: Allow the widget

The first time the widget reaches the helper, a small window from the Slack Connect Helper asks whether **Slack Connect** may use it, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: every copy of Slack Connect shares the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the address of the Slack Connect Helper on your own PC.

## Step 5: Connect Slack

On the EDGE, tap **Connect Slack**.

1. Slack opens in your PC's browser.
2. Pick your workspace, sign in if it asks, and allow Slack Connect.
3. The tab says you're connected, and you can close it. The widget shows **Connected as** your name and loads your unreads.

If the browser tab didn't open, or you closed it, tap **Open on this PC**. The sign-in finishes on the same PC that runs the Slack Connect Helper.

> **Workspaces that restrict apps**
>
> Some workspaces only allow apps their admins have approved. If Slack says so, ask an admin to approve Slack Connect, then connect again.

## Make each copy yours

Tap the gear in the widget's header to open its **Settings**. The **Show** tab sets where unreads come from (channels and DMs, DMs only, channels only, or DMs and mentions only), your status presets, how long to pause notifications for, the person or channel for **Quick send** with a few quick messages, and up to eight **Pinned** channels or people.

**Behaviour** sets what a tap and a hold do, and whether a quick message asks before it goes. The **Slack** tab shows who you're signed in as, the channels you hid from the widget with **Show again**, and **Disconnect**.

## What it can access

Slack Connect asks only for user permissions, so it acts as you, never as a bot. It can:

- **Read** the channels, private channels, DMs and group DMs you're in, and their messages.
- **Search** your messages, to find what's new and what mentions you.
- **Read** people's names and profiles.
- **Change** your status, set you away or active, and pause your notifications.
- **Send** a message as you, when you send one from the widget.

The sign-in stays in the Slack Connect Helper, encrypted on your PC. The widget never sees it, and only widgets you allow can use it. The sign-in itself passes through qaemdev.com once, because Slack's sign-in needs a secret that can't ship inside an app. After that, the helper talks to Slack directly from your PC.

## Good to know

- **About once a minute.** Slack limits apps outside its own Marketplace, so Slack Connect checks Slack about once a minute. Counts can lag Slack by that much. The widget shows when it last checked, for example **Updated 20 s ago**.
- **Muted channels.** Slack doesn't tell apps which channels you muted. Hold a row and pick **Hide from this widget** to leave a noisy channel out. Hidden channels are listed in the **Slack** tab, with **Show again**.
- **Tap and hold.** A tap opens Slack at that conversation, in the Slack app or your browser. A hold lets you write a message or hide the channel.
- **Quick messages ask first.** A quick message asks before it goes, unless you turn that off in **Behaviour**.
- **Disconnect** in the widget's **Slack** tab forgets the sign-in on your PC.

## Troubleshooting

### The widget says Qaem Hub isn't running

The Slack Connect Helper isn't running. Open **Slack Connect Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### It says Turn on Slack Connect in Qaem Hub

The widget can't find the Slack Connect Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### It says Update Qaem Hub

Your Slack Connect Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/slack-connect-helper/releases/latest) and run it.

### It says Not allowed

The widget was denied in the helper's window, or nobody answered in time. If nobody answered, tap **Ask again**. If you denied it, open **Slack Connect Helper** from the Start menu and reset the allowed widgets, then allow it.

### The sign-in was declined, or timed out

Tap **Connect Slack** again and finish on Slack's page. If your workspace needs an admin's approval, the sign-in can't finish until they approve the app.

### It says Sign in to Slack again

Slack no longer accepts the sign-in, for example because the app was removed from your workspace. Tap **Connect again**.

### It says Slack didn't allow this sign-in to read everything

Your sign-in is missing a permission the widget needs. Connect Slack again and allow it.

### It says Slack asked to slow down

Slack's limits were reached. The widget says when it will try again and carries on by itself.

### It says Can't reach Slack

Your PC can't reach Slack right now. Check your connection, then tap **Try again**.

### A count doesn't match Slack

Counts can lag Slack by about a minute. Check the **Updated** time on the widget. A channel you muted in Slack still counts here: hide it from the widget instead.
