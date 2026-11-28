# Privacy Policy

**Effective date:** 28 November 2026  
**Last updated:** 28 November 2026

NextMail Personal is an Android email client for Nextcloud Mail. This Privacy Policy explains how the app handles information when you install and use it.

## 1. Who is responsible for your information

The developer and data controller for NextMail Personal is:

Name/company: ppdardev  
Email: ppdardev@gmail.com

This Privacy Policy applies only to the NextMail Personal mobile application. Your Nextcloud server and email provider may have their own privacy policies.

## 2. Scope

NextMail Personal does not create a separate email account or account profile for you. You connect the app to a Nextcloud server that you already use.

The app communicates with the Nextcloud server you configure in order to list, read, send, reply to, forward, delete, and move email messages.

## 3. Information the app handles

### Account and server information

To connect to your mailbox, the app stores locally on your device:

- The Nextcloud server URL you enter
- Your login name
- Your app password or access credential

These credentials are used only to authenticate with the Nextcloud server you configured.

### Email content and metadata

To provide basic email functionality, the app processes information from your mailbox, such as:

- Folder names and unread counts
- Message subjects, senders, recipients, dates, and read/unread state
- Message bodies, including plain text and HTML content
- Attachments you open, download, save, or pin
- Inline images and embedded content
- Favorites/pinned messages and their cached content
- Search and recipient information you enter while composing messages

This information comes from your configured Nextcloud server and remains tied to that account.

### Local information

To improve the responsiveness of the app NextMail Personal will cache information locally on your mobile device, including:

- message summaries and message bodies
- unread message content
- Pinned/favorite messages
- Friends contact email addresses

### Device and network information

The app requires network access to communicate with your configured Nextcloud server. Your device's IP address is visible to that server as part of normal network communication.

The app does not collect advertising IDs, device identifiers, contacts, location data, or behavioral analytics for the developer.

## 4. How the information is used

NextMail Personal uses the information described above only to provide the app’s features, including:

- Signing in to your Nextcloud account
- Showing folders and message lists
- Opening and displaying messages
- Composing, sending, replying to, and forwarding messages
- Marking messages as read or unread
- Deleting, moving, pinning, and unpinning messages
- Downloading, saving, and displaying attachments

## 5. What the app does not do

The app itself does not:

- Show ads
- Sell your data
- Run advertising SDKs
- Run analytics SDKs
- Run crash-reporting SDKs that transmit message content
- Require you to create a NextMail Personal account
- Upload your mailbox data to a developer-operated server
- Use your email content for training, profiling, or marketing

## 6. Who may receive information

### Your configured Nextcloud server

The app sends authentication credentials and mail actions to the Nextcloud server you configure.

### Email recipients and their providers

When you send, reply to, or forward an email, the message content and recipient information are delivered through your Nextcloud server and to the recipients you choose.

### Third-party content inside emails

HTML emails may contain links, images, or other remote resources. Links are disabled until you enable them in the message viewer. If remote images or resources are loaded, the party hosting those resources may be able to see that your device requested them, including your IP address.

### Distribution platforms

If you download the app from GitHub or Google Play, those platforms may collect information about the download or installation under their own privacy policies. NextMail Personal does not send your mailbox content to GitHub or Google Play.

### Bundled libraries

The app uses bundled Android libraries and frameworks such as Jetpack Compose, AndroidX, OkHttp, Room, WorkManager, and Android Security Crypto. These libraries operate locally within the app and are not separate recipients of your mailbox data.

## 7. Storage and retention

Account credentials are stored locally using Android encrypted preferences where available. Other app data is stored in app-private storage or cache directories.

The app is configured to disallow standard Android app backup of its data.

Information remains on your device until you:

- Remove the account from the app
- Clear the app’s data
- Uninstall the app
- The app’s own cache expiry removes cached content

Pinned/favorite content and attachments are retained until you unpin/remove them, remove the account, clear app data, or uninstall the app.

Because emails are stored on your configured Nextcloud server, deletion or retention of messages on the server is controlled by you and your Nextcloud administrator or provider.

## 8. Security

The app uses encrypted local storage for credentials where supported by the device. Communication with your mailbox depends on the Nextcloud server URL you configure and the security settings of that server.

Cached message bodies and attachments are stored in app-private storage but are not separately end-to-end encrypted by NextMail Personal. You should protect your device with a secure lock screen and keep your device software updated.

## 9. Permissions used

NextMail Personal requests the following Android permissions:

- **INTERNET** — to communicate with your configured Nextcloud server and load email content
- **ACCESS_NETWORK_STATE** — to check network availability
- **FOREGROUND_SERVICE** — to support background work on older Android versions where required
- **WRITE_EXTERNAL_STORAGE** — only on older Android versions, to save attachments to the Download folder on your phone

The app does not request contacts, location, camera, microphone, or phone permissions.

## 10. Your choices

You can:

- Connect only over HTTPS; the app disables cleartext HTTP traffic
- Remove your account from the app
- Clear the app data through Android settings
- Uninstall the app
- Keep links disabled in email messages when you do not want links to be clickable
- Control access to your mailbox through your Nextcloud server settings

If you delete a message, cache entry, pinned item, or account from the app, that action may also affect the corresponding data on your configured Nextcloud server.

## 11. Children

NextMail Personal is not directed to children under 13, or under 16 in jurisdictions where that higher age applies. The app is intended for users who are authorized to access their own email accounts.

## 12. Changes to this policy

This Privacy Policy may be updated as the app changes. The current version will always be available in the NextMail Personal public repository.

Material changes will be reflected by updating the “Last updated” date above.

## 13. Contact

If you have questions about this Privacy Policy or how NextMail Personal handles information, contact:

**ppdardev**  
**Email:** ppdardev@gmail.com
