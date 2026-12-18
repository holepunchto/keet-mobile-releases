# Changelog

## 4.28.2 Changelog

### Fixes
- General bug fixes and stability improvements.

## 4.28.1 Changelog

### Fixes
- General bug fixes and stability improvements.

## 4.28.0 Changelog

### Features
- Added identicon avatars and tips to help people recognize profiles at a glance.
- View a user's public key directly from their profile to verify their identity.
- Access and manage your contacts more easily from a dedicated Contacts tab.
- Manage notifications for new DM and group invitations from Settings.
- Deleted messages now disappear from chats without leaving a placeholder.

### Improvements
- Updated the system media picker to access photos and videos without requiring full library permissions.
- Allow users to leave unresponsive rooms.
- Added guided tours for identicon avatars.
- Adjusted the sharp edge of outgoing message bubbles in DMs.
- Replaced the "Added" label with a Message button for existing contacts.
- Show only the first HTTP link preview in the message composer and chat bubbles.
- Aligned onboarding tips for broadcast rooms.
- Updated the light chat background to match the header and bottom bar.
- Aligned code block and inline code colors with the updated design.
- Updated light theme styling for the status bar, pinned header, and system events.
- Updated the "Added" state of the Add Contact button to gray text.
- Removed avatars and names from chat messages in DMs.
- Aligned group and DM invitation notifications with the updated design.

### Fixes
- Fixed flickering in the Discover Communities list.
- Fixed sharing image messages on Android.
- Fixed the emoji and GIF tab bar remaining visible beneath the chat input after closing the picker.
- Resolved test module errors after the lockfile update.
- Fixed iOS push notifications when a cached notification token is rejected.
- Prevented duplicate GIFs in Favorites.
- Fixed navigation to the lobby after ignoring a chat invitation.
- Fixed spacing and title issues in the Edit Profile Picture menu.
- Updated the Keet logo to use a filled eye.
- Enabled long-press on placeholder room entries to leave broken rooms.
- Fixed the room status bar animation when swiping back to the lobby on Android.
- Fixed configuration content overflowing its modal.
- Fixed overlapping identity hints.
- Aligned the group invitation joining flow with Desktop.
- Fixed private preview text for deleted, blocked, and self-reported messages.

## 4.27.2 Changelog

### Fixes
- General bug fixes and stability improvements.

## 4.27.1 Changelog

### Fixes
- Fixed an issue preventing users from leaving disabled rooms.
- Updated translations.

## 4.27.0 Changelog

### Features
- Can create group chat by add contact directly, can invite member to group by username
- Add light theme to Keet app

### Improvements
- Improve contacts in user profile
- Improve navigation to room
- Show contact aliases in lobby mention previews
- Improve tooltip popup UI
- Improve group invite UI for invite link previews
- Add invite preview to the new group invite link
- Improve GIF tiles
- To Play webm on iOS by default
- Clean up the message options menu and move file details to the media viewer
- Prefer last message mention name over member name in lobby previews
- Improve join in discover communities
- Update voice recorder UI
- Improve on the shared group QR image with a “Scan to join on Keet” caption
- Improve Group Settings UI
- Improve file upload timeout and clear uploads
- Improve to redirect to the new chat after accepting the invite

### Fixes
- Fix invite member when group has no invite
- Fix invite entry when no link and user cannot create one
- Fix short videos shouldn’t loop
- Fix open profile for left members
- Fix text input rendering flicker
- Fix Invite card bubble width
- Fix admin card in empty broadcast room
- Fix chat event badge position issue
- Fix a pasted image can’t be sent when file sharing is disabled
- Fix android text cut off while emoji is in text
- Leave blocked users out of group invitee search
- Fix in-app sound when message is received
- Clean notification sound noise
- Fix unread banner flashes on opening a room

## 4.26.3 Changelog

### Fixes
- General bug fixes and stability improvements.

## 4.26.2 Changelog

### Fixes
- General bug fixes and stability improvements.

## 4.26.1 Changelog

### Fixes
- General bug fixes and stability improvements.

## 4.26.0 Changelog

### Features
- New onboarding flow: single intro, user name suggestion & profile setup, welcome and start chat
- Are you speaking while you muted pop up hint

### Improvements
- Can share a contact from the user profile
- New boot splash animation
- Able to check app store updates in app and update directly
- Improve user flow for bluetooth toggle on/off
- Improve media viewer gallery
- Improve on-media video controls in the media viewer
- Improve open profile from contact card
- Hide rooms filter when the profile has no rooms
- Improve reactions with new emojis picker
- Update list display UI
- Improve play chat media while its message is on screen
- Show the empty room banner to every member

### Fixes
- Fix scroll filter pills horizontally on large font sizes
- Fix date chip flicker when reached top and update UI
- Fix Android 10 and below does not show unsupported when ble is not enabled
- Fix picker emojis inside cells on large font sizes
- Allow font scaling for contact icon
- Keep keyboard up when app cover shows on window blur
- Fix room title for mod+ media in broadcast room
- Update skeleton rows while the room list loads
- Update profile contact list based on active DM
- Fix uploading files not block sending messages
- Fix duplicate notifications issues
- Fix input line height to prevent text jumping
- Fix camera capture landscape layout
- Fix mention list pushes chat list up when shown
- Fix username input clipped on large font scale in profile setup
- Fix DM Request from profile search missing avatar image
- Fix rendering of removed members in chat and lobby
- Remove the double image and jump when the media viewer closes
- Fix Ui jumps when opening the reaction panel in the call
- Fix replied/replying message UI issues

## 4.25.1 Changelog

### Fixes
- Fixed an issue causing errors when mentioning users in group chats and affecting app performance.

## 4.25.0 Changelog

### Features
- Share contacts easily in chat.
- Add private notes to contacts.
- Automatic adjustment of group call video quality to maintain performance based on internet connections.
- Promote peers to administrators through the members permissions section.
- Add quick share shortcuts to easily send content to recent conversations.

### Improvements
- Highlight mentions/links in input-box.
- Play reconnecting sound in DM.
- Scan QR as primary action and share icon in nav bar on profile QR screen.
- HEIC and AVIF are now supported file types for media metadata removal.
- Show hint when metadata stripping fails before sending image.
- Improve blocked members UI.
- Add the All search filter to room search.

### Fixes
- Add voice message type for voice recordings.
- Fix reply quote shrink to the media bubble width.
- Fix the iOS 18 app lock so Keet never asks for Face ID twice.
- Stop reloading room media thumbnails on fast scroll.
- Show chat date below pinned header.
- Prevent double rotation in landscape mode.
- Update message notification text in settings.
- Show bluetooth permission on nearby instead of crashing.
- Fix photo picker columns.
- Show file options for a file sent with a link preview.
- Fix photo picker taps trigger voice recording.

## 4.24.1 Changelog

### Fixes
- General bug fixes and stability improvements

## 4.24.0 Changelog

### Features
- Set custom contact alias for your contacts
- Manage your blocked member list
- More options for notification and sounds
- Attach and remove link previews after sending

### Improvements
- Improve the current camera limit for call with an adaptive limit
- Improve the system default device in call pickers
- Improve confirmation modal when stripping metadata fails
- Show full dates for older messages
- Close message row menus when the chat is scrolled
- Improve “Notify me about” menu and blue ticks in menus
- Remove feedback and error reporting forms
- Improve reconnect sound for DM calls
- Improve call reactions in collapsed view
- Update timestamps when timezone changes

### Fixes
- Handle messages stuck in sending state
- Fix oversized dialog buttons
- Fix menu hover highlighting rows issue
- Hide blocked member avatar in chat
- Fix profile and room-invite QR codes margin
- Fix navigation when clicking members in chat/reports
- Fix removed member can’t be clicked issue
- Fix camera/mic permission issue
- Fix mentions render blurred in pinned messages
- Fix update app button unresponsive in MacOS
- Adjust overflowing with big words and buttons

## 4.23.1 Changelog

### Fixes
- Fixes translation messages crash.
- Self push notification issue.

## 4.23.0 Changelog

### Features
- Discover nearby users and chat offline via Bluetooth.
- React with emojis during calls.
- Share Keet APK offline directly to another device via Bluetooth (Android GH build only)

### Improvements
- Able to end DM call for all linked devices
- Improve contact Indicator for mentioned message
- Update message time stamp
- File option greyed out when mod+ disables file sharing
- Improve DM request room UI
- Show error and stop processing for invalid scanned QR codes
- Keep the mobile video ratio to its original
- Support cancelling a file send while in progress
- Improve 2 steps confirming when click on link with don’t show me again option
- Update unread seperator UI
- Add Chats, Peers, Communities filter tabs to search
- Allow more link previews per message
- Drop speaking indicator in DM calls
- UI update for call controls in landscape mode
- Enable landscape mode
- Update removed member UI 

### Fixes
- Show preview thumbnail for unplayable video formats on iOS
- Fix notification body for location-shared message
- Fix history not loading while the list is being dragged
- Update removed member UI 
- Keep screen awake while recording video
- Fix warning component text truncate
- Fix ID linking with QR is invalid
- Keep camera session across capture and retake
- Keep chat input above keyboard after forwarding media to the same room
- Disable sound when device is in silent mode

## 4.22.5 Changelog

### Fixes
- Fixes a series of stability issues.

## 4.22.4 Changelog

### Fixes
- Security improvements to file handling.

## 4.22.3 Changelog

### Fixes
- Fix legacy profile migrations getting stuck when required data must be fetched from a peer.

## 4.22.2 Changelog

### Fixes
- Fix legacy room views opening with incorrect shared storage across rooms.

## 4.22.0 Changelog

### Features
- Autobee engine update to bring faster room sync, better indexing & improve performance to all rooms dramatically.(Your first time entering the room will trigger an upgrade to the new Autobee engine. Please allow a brief moment for the update to finish before enjoying the enhanced performance.)
- Can snooze chat notification for room
- Support poll feature

### Improvements
- Update network status UI
- Add contact Indicator for member & mention list
- Enable media section and prompt delete warning
- Improve header contact indicator overflow
- Reorder chat event options
- Add new joined tag to public searched room
- Update anchor scroll processing
- Update privacy & terms link
- Add DM header with network status and contact indicator
- Update group settings user experience flow
- Add speaking indicators to calls
- Close Keyboard when calling
- Dismiss keyboard on lobby search results scroll

### Fixes
- Fix for intermittent push notification issue on mobile in new groups
- Fix anchor scroll stuck issue
- Fix join call button when joining a group call
- Update reactions UI
- Disable audio track in call preview to avoid video flicker
- Fix pinned message header text segments
- Fix text overflow when showing both Network and Contact indicators
- Fix mirror own video stream on rear camera
- Adjust qr scanner default zoom level, add pinch to zoom
- Hide media from blocked/reported member on media Preview
- Fix swipe direction in media & files section

## 4.21.0 Changelog

### Features
- Enjoy more reliable calls with improved connectivity
- Easier onboarding from Keet invites - smoother path to download Keet and join.

### Improvements
- Complete the upload indicator to 100% before hiding it
- Not show Contact Indicator on Broadcast room
- Update Contact Indicator for DM room
- Not show admin/mod name in broadcast room
- Improve network status UI

### Fixes
- Fix header contact indicator overflow with long display names
- Update Translation package for android
- Fix Image picker gesture
- Fix Anchor scroll stuck issue
- Fix Call button label UI when joining a group call
- Add call video limits
- Fix answer DM call not navigate to call screen issue
- Fix IOS cannot switch to phone audio when BT device is connected issue
- Fix DM call connected and navigation fixes
- Fix DM ring timeout no longer declines the call issue
- Fix call preview video flicker issue
- Fix call tiles ordering
- Fix DM video stays black after toggling video during ring issue
- Fix member name tile overflow and improve dm connection status
- Fix missing a DM call cannot start call again issue
- Fix DM dial tone silent after first call on iOS issue
- Fix message overflow width when reacted with messages issue

## 4.20.0 Changelog

### Features
- Show the contact indicator when a user is in contacts
- To manage downloaded translation languages in settings

### Improvements
- Improve to load unread messages animation smoothly
- Stop room list re-rendering on room enter/back
- Improve the flow for showing error for the wrong invite link
- Improve proximity sensor is not working on android
- Improve on room audio player and voice recorder
- Improve characters left hint on group name input
- Improve the toggle in settings
- Improve on complete the upload indicator before hiding it
- Show hyperdht version on software screen

### Fixes
- Fix broadcast room name instead of the sender name
- Show pinned screen bottom for not loaded messages
- Fix mention color for admin & mod
- Fix send DM request UI overflowing the nav and keyboard
- Fix entering animation of search results
- Fix loading dialog stuck issue
- Show translate option for text and file message
- Fix Room avatar square & avatar opacity in private mode
- Fix Media preview covering os nav bar and metadata unreadable
- Fix blocked user’s avatar too small issue
- Fix & improve DM typing indicator not shown sometimes and animation
- Update translate UI
- Show toast for download timed out
- Add bottom spacing to search language modal
- Stop typing indicator after message send
- Fix member name box overflow
- Fix Contrast is too low on the rotate image menu to rotate avatars

## 4.19.0 Changelog

### Features
- Can use biometric on launch to unlock Keet
- Show user typing status indicator in DM
- Allow Mod+ to dismiss reviewed reported content

### Improvements
- Message translation improvements and bug fixes
- Improve UI for media preview and bottom
- Improve UI for profile settings and user profile
- Improve UI for clear cache
- Improve UI for edit group
- Improve UI for media player, image preview
- Improve blocked member avatar
- Improve UI for invite QR
- Improve UI for for admin leave, DM and Room option modal
- Redesign start chat into a multi-step bottom sheet

### Fixes
- Fix in app call rings when device is on silent
- Fix black keyboard gap when swiping back from chat
- Fix inactive call toast auto closes and timer is extended
- Fix when accepting the audio call in DM camera should be off
- Fix increase pasted image spacing
- Fix Navigation warning
- Remove portrait of camera activity
- Network settings state refactor
- Fix new action to act based on chat state
- Fix Dm request flashlist scroll position
- Fix can’t hang up call
- Fix mention color theme for admin & mod
- Fix send DM request UI overflowing the nav and keyboard
- Remove entering animation of search results
- Show translate option for text and file message
- Fix DM typing indicator not shown sometimes, and improve animation

## 4.18.0 Changelog

### Features
- Support for direct message translation to and from English using QVAC AI
- Support snooze notifications in app, feature to be enabled after app update on July 7th
- Mod now can hide group invite in group,  feature to be enabled after app update on July 7th
- Rename linked device with new UI,  feature to be enabled after app update on July 7th 

### Improvements
- Improve DM video/audio call default settings
- Improve layout and styling for private mode
- Improve UI in manual setup. sync identity, quick setup
- Update unread banner
- Hide message content when reply & forward and system events in private mode
- Add recording indicator status for everyone
- Improve screenshare rotation
- Improve render first unread item and anchor position update
- Improve UX for inactive calls
- Show @mention and emoji autocomplete above the media picker
- Improve and update recent emoji’s

### Fixes
- Fix unable to join public room
- Fix profile invite link layout issue
- Fix UI styling for search results
- Restore long-press menu first tap on Android
- Fix download progress issue
- Reveal pinned and search message in private mode on tap
- Add avatar for public room search
- Fix device name not displayed when removed
- Fix timestamp alignment
- Fix clicking on the event shows the wrong profile
- Fix DM Call controls rotatopm on non screenshare
- Fix different back action
- Show file name in chat search results
- Fix last word not rendered in own messages on Android
- Stop showing error banner multiple times
- Fix Turning off the cam turns off loud speaker
- Fix Two devices starting a call at the same time blocks entering the call
- Fix In app call rings when device is on silent
- Fix Inactive call toast auto closes and timer is extended
- Fix when accepting the Audio call in DM camera should be off

## 4.17.1 Changelog

### Fixes

- Security updates and general fixes

## 4.17.0 Changelog

### Features
- Update new design and added new changes related to anchor
- Add unread filter tab to room list
- Search public rooms
- Private mode

### Improvements
- Support "mark as read" for rooms with unread counter
- Dm member reconnecting
- Update Translations
- Screenshare rotation
- Contact book edge cases
- Sync Manual Setup flow to Figma - navigation
- Switch selectors to anchor counts
- Update unread banner selector
- Layout and styling for Private reveal modal
- Hide message content when reply/forward and system events in Private mode
- Anchor updates with no count
- Update unrtead message text
- Backup file save locations
- Call video quality

### Fixes
- Passphrase overall UI fixes
- Pinned message anchor scroll
- DM request message whitespace trimmed
- Nav header overlaps with screenshare in DM
- Missing link preview when adding link after file attachment
- Missing link preview when sending link with media
- Align clipboard paste image sheet with Figma design
- Push translations
- Remove current room id check to close join group chat screen
- Foreground service timeout exception
- File passphrase recovery page layout issue
- Remove media preview background
- Resolve `contactInfo` from member-list and member state
- Sharing multiple photos with the same filename sends the same image
- Add missing icons
- Text input jump on long text edit
- Export ui logs trigger
- Disable paste natively
- Remove safe area, reset isPickerOpenRef in finally
- Add NSMotionUsageDescription for iOS camera motion access
- Unread counter bug when lss is skipped on non-live mode.
- Verify recovery selected index bug
- Paste long text
- Pin messages under header
- Dispatch download progress on completed
- Align photo picker permission states with Figma
- Unable to join public room
- Profile invite link layout issue
- Parse link invitation
- Restore long-press menu first tap on Android
- Use download progress from core
- Reveal pinned and search message in private mode on tap
- Add avatar for public room search
- vibrate on + media press
- stop previous video on swipe in media preview
- duplicated toast

## 4.16.2 Changelog

### Fixes

- Security updates and general fixes

## 4.16.1 Changelog

### Fixes

- Fixed search crash in rooms

## 4.16.0 Changelog

### Features
- New DM call UI and outgoing ring dial tone
- Add option to strip attachments metadata
- New paste images flow
- Contact book
- Recover profile via backup file

### Improvements
- Sync admin-manage-member screen UI
- Warn before leaving with pending uploads
- Name actual requirers in single-version validator output
- Add animated ellipses to DM call status
- Apply global hitslop for buttons
- Chat search result
- Batch sending UX/UI iteration
- Apply standard 4:3 ratio to small DM tile
- Drop video toggle debounce to 500ms
- Sync admin manage member screen UI
- Show full view self video ringing in DM
- Sync native call timer with actual call connected timestamp for DM
- Show member name when reconnecting

### Fixes
- Link preview cleanup for media messages
- Forward message overflow
- Skip failed link previews instead of aborting batch
- Private profile version selector
- Forwarding multiple images with same filename is broken
- Input unmount blank space
- Sync glide version
- Embedding link issue
- Show user friendly message for broken png
- Populate ios push notification content from worklet reply
- Update broken png wording
- Discard modal loop on swipe back
- DM controls sometimes not shown
- Decrease setting rows spacing
- Use store constants for join/leave call sound
- Account list item fix
- Unable to download media on android
- Enable media preview fullscreen
- Add info tooltip to remove metadata description
- Dispatch stopAnchor actions or scroll start & skip anchors
- Use one timer for all room items
- Handle no space left error when picking media
- Keyboard not closing with modal
- Show password match error while exporting passphrase
- Grant actions:write so nightly build can trigger build.yml
- Dedupe low storage warning
- Contact book issues
- Passphrase overall UI fixes
- Enable SHOW_EXPORT_PASSPHRASE flag
- Pinned message anchor scroll
- Nav header overlaps with screenshare in DM
- Missing link preview when adding link after file attachment
- Missing link preview when sending link with media
- Move iOS upload-artifact after Slack status
- Push translations
- Foreground service timeout exception
- File passphrase recovery page layout issue

## v4.15.0

### Features
- New media picker with inline camera capture and improved photo/file send flow
- Paste images and files directly into the chat input
- Mark rooms as unread
- Verified icon for rooms
- Partial wake-lock toggle to keep the app awake during long-running tasks

### Improvements
- Smoother input-extras animation and media picker gestures
- Refreshed room options, members, and group options screens
- Refreshed settings layout and reorganized background toggle placement
- Show reconnection state during calls
- Warn before leaving the app with pending uploads
- Warn when an avatar image exceeds the maximum size
- Faster lobby loading via preload

### Fixes
- Anchor counter no longer scales with the system font size
- Fixed text overlapping the timestamp on single-line messages
- Fixed in-app notification banner appearing after returning to foreground
- Fixed deep-link handling for calls, room invites, and cold-start launches
- Standardized emoji sizing and rendering across iOS and Android
- Dismiss the keyboard when a DM nudge or fullscreen call ring appears
- Fixed screenshare occasionally not appearing for the receiver
- Faster lobby search rendering
- Fixed reaction member list not loading on first open
- Corrected back-arrow direction on the QR scan screen
- Hide delivery indicator when status is unknown
- Fixed lingering URL preview in the chat input
- Fixed downloading files with percent-encoded characters in the name
- Fixed race when answering an incoming call ring
- Fixed mixed-direction text isolation in messages
- Fixed lobby timestamps not updating live
- Fixed iOS DM call not connecting when answered quickly from the lock screen
- Fixed missing waveforms on voice notes
- Adjusted spacing between the left icon and title in headers
- Fixed message metadata spacing
- Fixed Android background-task mount and related push reliability
- Fixed chat jitter when switching to the emoji picker on Android
- Save username button no longer hidden behind the keyboard
- Fixed reply icon turning black on long press
- Fixed call tiles not reflecting participant presence
- Fixed chat input focus state
- Fixed scrolling in the identity quick-setup screen
- Fixed timing of the quick-tips modal
- Hide background animation on iOS
- Cleaned up link-preview rendering for media messages
- Fixed private-profile version selector

## 4.14.1

### Fixes

- Fixed a room sync issue where older linked devices could cause some users to lose access to them.

## 4.14.0

### Features

- Audio message playback in the background.
- Pinned messages in DM rooms.
- Link sharing toggle in settings.
- Resume / end call modal.
- Click a member's name in the chat title to add a mention.
- Verified icon on rooms.

### Improvements

- Improved chat input mention handling.
- Low storage warning.
- Chat loading screen now shows a slow-loading message.
- Updated warning notification UI.
- "Show all" content opens on a dedicated page.
- Updated link previews to use extended preview data.
- Subscribe to per-room notifications.
- Long-press menu on lobby room search results.
- Member tags now appear in reported messages and members lists.
- Increased segment type limit to 50.
- Hint shown when precise or network location is disabled.
- Standardized emoji sizes and rendering across platforms.
- Lobby search migrated to a faster list implementation.

### Fixes

- Fixed iOS crash when a call was hung up just before being answered.
- Fixed iOS background CallKit crash from a dangling pointer.
- Fixed Android crash from expo-blur on some devices.
- Fixed Expo background-task lookup that prevented some background work from running.
- Fixed leave-call behavior when the WebRTC call was still being set up.
- Fixed call inactivity now shows the correct bottom sheet on the call screen.
- Fixed "Tap to call back" button being shown to the initiator.
- Fixed leftover keyboard when the other peer leaves a call.
- Fixed call deeplinks and room invitation URL handling.
- Fixed Android push not always opening the correct room.
- Fixed notification deeplinks not opening the target room.
- Fixed open-preview behavior so it only triggers for join-call pushes.
- Fixed camera briefly showing a mirrored stream when toggling.
- Fixed onCameraStateChange listener leak.
- Fixed audio message background playback on Android.
- Fixed replied audio message flickering on cache reload.
- Fixed video preview orientation.
- Fixed chat-box media preview showing double spinners.
- Fixed unique asset file naming.
- Fixed media preview generation in batch.
- Fixed media forwarding completing when closing after download.
- Fixed file forward malformed URI errors.
- Fixed forwardable room ID list.
- Fixed link preview reappearing after manual removal.
- Fixed link preview being cleared when adding a file.
- Fixed input link preview cut-off.
- Fixed chat input link preview styling.
- Fixed link preview UI inconsistencies.
- Fixed swipeable buttons overflowing text.
- Fixed swipe-to-reply re-mounting the keyboard.
- Fixed clearing chat input leaving empty space and the keyboard open.
- Fixed read-tick flickering in new rooms.
- Fixed unread counter getting stuck after tapping scroll-to-bottom.
- Fixed unread anchor circular background rendering.
- Fixed text overlapping timestamps on single-line messages.
- Fixed text layout in some chat messages.
- Fixed RTL layout discrepancies.
- Fixed favorite rooms filtering in search.
- Fixed favorite sheet item ordering.
- Fixed room favorite subscription.
- Fixed dark-mode override for room avatars.
- Fixed clear old files UI.
- Fixed reliable list in-view callbacks.
- Fixed Discover Communities and QR scanner availability when offline.
- Fixed QR overflow on the Share Profile screen.
- Fixed in-app notification queue behavior.
- Fixed toast getting stuck open indefinitely.
- Fixed dismiss keyboard when the DM nudge becomes visible.
- Fixed keyboard closing after typing one letter in the room description.
- Fixed wrong image being saved when swiping back in preview.
- Fixed closing chat search leaving a blank space.
- Fixed app-wide error boundary.
- Fixed malformed decodeURI input.
- Fixed flattened preview text.
- Fixed allow punctuation characters in room and profile names.
- Fixed room title payload.
- Fixed update of preview thumbnails.

## 4.13.1

### Fixes

- Fixed an issue with blind mirror.

## 4.13.0

### Features

- Forward messages with label.
- Location sharing.
- Admins can now move the room indexer to another device.
- Resume / end call modal.

### Improvements

- Search for mentions with spaces in the chat input.
- Room repair options shown for all users.
- Better call audio control.
- Updated chat settings UI.
- Updated Account / Settings UI.
- Updated link preview UI.
- Identity backup setup and quick-setup flows.
- Room invite flow with loaders and disabled buttons.
- iOS now toggles video off in the background to prevent frozen frames.
- Refactored the bottom tab bar on the lobby screen.
- Timezone handling now supports DST.
- Improved startup diagnostics to better surface boot errors.

### Fixes

- Call fixes:
  - Fixed call auto-ending when answered multiple times from the iOS lock screen.
  - Disabled calls in old rooms.
  - Fixed Android continuing to ring for group calls.
  - Fixed video feed getting stuck when spamming the camera selfie button.
  - Fixed speaker override when a headset is connected during video toggle.
  - Fixed background suspend behavior when a call starts.
  - Fixed crash when declining a call.
  - Fixed active-calls subscription issues.
  - Fixed Join Call button showing stale member avatars.
  - Fixed room list call icon not appearing for active calls.
  - Fixed iOS crash when a call is hung up just before being answered.
- Fixed send button greyed out after uploading files.
- Fixed manual clearing of link preview state.
- Fixed deleting mentions in the chat input.
- Fixed crash when long-pressing custom emoji reactions.
- Fixed webm file type support on iOS.
- Fixed forward preview functionality.
- Fixed messages from blocked members appearing in replies.
- Fixed blank screen on chat input attachment preview when swiping.
- Fixed inability to reply to all event messages in chat.
- Fixed room title payload.
- Allow punctuation characters in room and profile names.

## 4.12.7

### Features

Group chats are now upgraded to enable:
- Upgraded call experience
- Favourite chats and filter them in your chat list
- Forwarded messages with labels
- Share your location

## 4.12.5

### Improvements

- Improved performance and stability in large group calls.
- Expanded support for punctuation in room and profile names.

### Fixes

- Fixed incorrect notification shown after ending a call.
- Fixed issues switching audio output during video calls on iOS.
- Fixed crash when declining incoming calls.
- Fixed crash when a call ends just before being answered on iOS.
- Fixed crash when closing the app during an active call.
- Fixed camera issues on some Android MIUI devices during large calls.
- Fixed ringtone playing briefly after a call is answered.
- Fixed incorrect handling of punctuation characters in names.

## 4.12.4

### Improvements

- Improved startup diagnostics to better surface boot errors.

### Fixes

- Fixed an issue where some room messages did not trigger push notifications.
- Fixed a case where rooms could enter a corrupted state and fail to load correctly.
- Fixed a crash when long pressing certain emoji reactions.
- Fixed an issue where timezone changes were not reflected in the app.
- Fixed an issue where a second incoming call would not ring on iOS.
- Fixed several iOS crashes affecting foreground and background app states.

## 4.12.3

### Fixes

- Fixed an issue that could cause the app to get stuck on launch.
- Fixed an issue where some DM chats didn't sync correctly.

## 4.12.2

### Fixes

- Fixed a startup issue that could prevent the app from opening properly.

## 4.12.1

### Features

- Added a ‘End call for all’ option for group calls only.

### Improvements

- Improved call stability and consistency in UI and state by using the new call engine.

### Fixes

- Fixed multiple media forwarding issues.
- Fixed Join Call button presence not showing correctly.
- Tuned font scaling for better readability across devices.

## 4.12.0

### (Added support for upcoming) features

- Location sharing with maps integration.
- Forward messages with forwarded label.
- Organize room list with favourites filter.
- Improved call state handling with the new call engine.

### Improvements

- Enhanced emoji search with empty result placeholder and no limit.
- Gesture support and chronological ordering for media preview.
- Display timestamp for DM requests.
- Member report counter.
- Updated public room suggestions.
- Improved timezone detection.
- Keep draft messages when editing.
- Updated link preview UI.
- UI alignment updates to match the latest designs.
- Call audio improvements.
- Mobile call screen now includes a "Back to chat" button.
- Member search UI improvements.
- File upload improvements.
- Network degradation indicator improvements.
- Reaction performance improvements.
- Removed broadcast from mobile.

### Fixes

- DM requests now show correctly in search results.
- Fixed Removed member message grouping.
- Fixed media preview ordering issues.
- Fixed code block + emoji layout issues.
- Prevent showing admin/mod names for removed users.
- Fixed broadcast room thumbnail (square thumbnail in top bar).
- Fixed emoji picker tab bar position shifting.
- Fixed keyboard overlapping the input when switching from emoji picker.
- Fixed warning in pinned message header selector.
- Fixed chat input disabled state for admins.
- Fixed error handling when removed members try to join via invite.
- Fixed long-press error on images.
- Fixed lobby showing behind user profile when opened from search.
- Fixed emoji search by name.
- Fixed reply message container width.
- Fixed support for latest Unicode emojis.
- Fixed Android group call notification duplicates/handling.
- Fixed null audio output edge cases in calls.
- Editing a message no longer deletes pending uploads.
- Fixed waveform cache import issue.
- Fixed keyboard shortcuts on Android.
- Fixed reported activity crash related to file usage.

## 4.11.2

### Fixes
- Fixed invite links
- Internal updates

## 4.11.1

### Improvements
- Emoji search now shows full results.
- Improved performance on low-end devices to reduce ANRs.

### Fixes
- Fixed crash on GrapheneOS/Android when quickly opening output settings during a call.
- Fixed issue where speaker could revert to earpiece when another participant joined a call.
- Fixed call ring issue when app is in foreground.
- Fixed error when viewing reported activities.
- Fixed keyboard overlapping the room creation screen on some MIUI devices.

## 4.11.0

### Feature
- User Reporting: Added functionality to report users in group.
- Moderation Dashboard: Group admins can now view and manage reported members and content via a new dashboard.
- Remove Members: Group admins can now remove members directly.
- Network Status: Added a visual indicator to alert users when the network connection is degraded.
- Media Cache: Added a display for the size of the media cache in settings.
- Pinned Messages: Added support for media attachments in the Pinned Message header.
- Gestures: Added a toggle to enable/disable swipe gestures for Lobby and Chat navigation.
- Lobby: Added a long-press menu sheet for items in the Lobby.

### Improvement
- Media Preview: Enhanced preview functionality with better gesture support and safe area handling.
- Grouped Media: Grouped media files are now viewed vertically for a better browsing experience.
- Link Previews: Updated the UI to match new design standards, limiting to one item and combining previews with media bubbles.
- Call Screen: Added a "Back to Chat" icon on the mobile call screen for easier navigation.
- Notifications: Added a new "Nuclear" notification sound option and hid notifications when Privacy Mode is enabled.
- Room Suggestions: Improved the logic for public room suggestions.
- DM Requests: timestamps are now visible on Direct Message requests.
- Validation: Adjusted user name validation logic.
- Down sizing the android apk from 483 MB to 237 MB
- Update Localization

### Fix
- Chat: Fixed issues with long-pressing images, text cut-off in code blocks, keyboard overloading the input field when switch from emoji, and reply message container width.
- Mentions: Fixed a bug where profile names with newlines broke the mentions UI.
- Pinned Messages: Fixed the "Unread" tick status for pinned messages and resolved tooltip visibility issues.
- Lobby: Fixed message text cut-off, icon alignment, and an issue where the lobby was visible when clicking a user from search results.
- Room: Fixed crashes related to file usage in reported activity and resolved flickering when viewing the "All Members" list.
- Emoji: Fixed support for the latest Unicode emojis and emoji search by name.
- Timezone: Fixed timezone detection when time doesn't offsets.
- Android: Fixed group call notifications on Android devices.

## v4.10.3

### Fix

- Fixed issue with emoji

## v4.10.2

### Feature

- Group moderator can check user report members & messages

## v4.10.1

### Improvement

- New notification sound added
- Updated spainish translations

## v4.10.0

### Feature

- Added a new screen with detailed network connection information and controls.

### Improvement

- Sending 2–3 photos or videos now groups them neatly into a single message bubble.
- Room options improvements.
- Native swipe gestures for the lobby and chat screens for a more fluid experience.
- Smoother scrolling in the lobby and group chats.
- Discover suggested communities directly from the main Lobby.
- Updated in-app banners.
- Redesigned offline indicator for better visibility.
- Refreshed group header bar layout.
- Refreshed incompatible group chat banner.
- Improved layout for long text messages mixed with other content.
- The app now reloads automatically when your device timezone changes.
- Declined calls are now correctly recorded as 'Missed Call' events.
- Improved handling of notifications for messages containing only a URL.
- Adjusted scrolling momentum for a more natural feel.
- Easier to find and review pending direct message requests.

### Fix

- Fixed issues when searching for emojis by typing.
- Emoji keyboard height now matches the typing keyboard correctly.
- Fixed draft text being lost when switching to reply mode.
- Fixed username input border not highlighting when selected.
- Link previews now generate correctly when links are pasted.
- Fixed an issue where certain oddly proportioned images couldn't open fullscreen.
- Improved reliability of image preview generation.
- Fixed incorrect loading indicators for small file transfers.
- Fixed a touch interaction issue that could trigger warnings.
- Fixed 'Save' button jumping while editing group details.
- Fixed double loading animation when joining a room via shared link.

## v4.9.3

### Fix

- Fixed a startup issue that could cause the app to hang.

## v4.9.2

- Internal system upgrade.

## v4.9.1

### Fix

- Recovery phrase warning resolved
- Image preview fullscreen issue fixed

## v4.9.0

### Feature

- Your text and your image are now in a single post.
- Send multiple images or videos and they'll stay in one tidy group.
- Grouped messages now show a compact preview in the lobby with quick - reply actions.
- Delete, forward, or share an entire group of messages at once.

### Improvement

- Customizable confirm dialog button styles and updated DM request screen theming.
- Design updates for reply to message UI, edit message button, and delete button layout.
- Improved chat room stability and performance.
- Long press menu is now available for links.
- Unified invitation QR UI.
- Updated incompatible rooms banner and improved tip icon alignment.
- Improved swipeable lobby item behavior on newer Android and iOS versions.
- Ring UI adjustments for tablets and large screens.
- Ringtone can now be muted using the device volume buttons.
- Improved call handling after hang-up and resume.
- Added support for selecting offloaded iCloud photos on iOS.
- Improved audio pitch handling at different playback speeds.
- Updated small room title layout and font sizing.
- Updated QR code logo design.
- Emoji support added for display names.
- Additional validation rules for names.
- Improved offline network state handling.
- Updated DM request wording.

### Fix

- Fixed image zoom and scroll handling.
- Fixed link orientation issues.
- Fixed filename display layout.
- Fixed anchor rendering issues.
- Improved offline state handling.
- Fixed tip icon alignment.
- Fixed image flickering issues.
- Fixed lobby swipe bugs.
- Fixed DM call ringing issues.
- Fixed mute behavior during calls.
- Fixed thumbnail timing for corrupted videos.
- Applied compression before thumbnail generation.


## v4.8.1

### Improvement

- Added BMP image preview support on iOS.
- Enhanced full screen back gesture on iOS.

### Fix

- Fixed lag when swiping between components in the lobby.
- Fixed call hang-up issue.

## v4.8.0

### Feature

- Sent indicators now display in the lobby. 
- Search and forward messages with extended results.
- Capture a photo and set it as an avatar for group chats.
- Display names now support emojis.
- New guidelines for Keet's community group chats.
- Group chat invites are now branded and include group chat's avatar in the QR
- Calls now ring inside the app for a smoother experience.

### Improvement

- Renamed 'Room' to 'Group' chat across the app for consistency.
- Refined Android call screen for DMs.
- Simplified onboarding flow.
- Updated tooltips design.
- Improved message editing design.
- Input box now clears automatically when replying.
- Improved calls behaviour with blocked users.
- Screen stays awake during audio playback.
- Larger preview for medium files.
- Character limit hints for group chats' descriptions.
- Square avatars in broadcast feeds' notifications.
- Prevent emojis past character limit.
- Improved Android compatibility with 16 KB page sizes.

### Fixe

- Fixed crash when sending messages with extremely long URLs.
- Fixed iOS scrolling gestures causing layout issues.
- Fixed cursor placement glitches on iOS.
- Fixed Android audio pitch inconsistency when playing at different speeds.
- Fixed messages appearing blank in certain cases.
- Fixed missing link preview descriptions.
- Fixed reply highlight animation glitches.
- Fixed escaped characters in sender names.
- Fixed member name flickering.
- Fixed invisible buttons on dark avatars' edit screen.
- Fixed truncated Admin/Moderator labels for long names.
- Fixed removed usernames not showing correctly in lobby preview.
- Fixed chat input focus visuals.
- Fixed layout spacing in New Group Chat bottom sheet.


## v4.7.5

### Fix

- Fix bug when editing message

## v4.7.4

### Fix
- Fix to repair room

## v4.7.3

### Feature
- Read receipt in DM

### Fix
- Fix Link preview description

## v4.7.2

### Fix
- Fix push notification and Calls not functional on Android

## v4.7.1

### Fix
- Read receipts toggle doesn't throw an error
- Handle random background crashes

## v4.7.0

### Feature

- New sounds for notifications and calls
- Sent indicators in group chats
- Sent and read indicators in DM chats
- See the full list of users who reacted with emoji
- Audio output selector 
- AirPlay support for iOS 

### Improvement

- Forward message flow 
- Emoji size consistency 
- View name, size, and type of attached files.
- Improved behavior when playing notifications.
- Unified share QR style 
- Updated sticky date header for better readability.
- Improved lobby and room UI alignment 
- Added user avatar to bottom navigation.
- Clearer onboarding and setup text.
- Normalised users' display names 
- Character limit feedback in chat input
- General stability and performance improvements in React Native.
- Long messages now truncate gracefully with highlighted previews.
- Improved thumbnail generation for MP4 attachments.
- Unified styling for multiple self-mentions.
- Added link preview support for x.com URLs.
- Optimized large file preview generation to prevent crashes.

### Fix

- Fixed music playback interruption when entering rooms with audio files.
- Fixed username validation and error messages.
- Fixed tooltip scaling for larger system fonts.
- Fixed misplaced custom emoji in lobby.
- Fixed unwanted audio output switch during calls.
- Fixed layout clipping of pinned messages.
- Added proper error handling when file selection fails.
- Fixed voice note playback after cache clear.
- Fixed keyboard flicker during typing.
- Fixed right-to-left layout padding issue.
- Fixed paste button overlapping recovery words.
- Fixed file downloads after clearing cache.
- Fixed portrait video orientation issues.
- Fixed broken mentions on GrapheneOS.
- Fixed muted users appearing in pinned messages.
- Corrected image rotation for HEIC files.
- Removed unwanted white background on notification avatars.
- Prevented text clipping in pinned message displays.


## v4.6.1

### Fix

- Mentions now display correctly in message previews after restarting the app.
- Pinch to zoom now works properly during screenshare, both in normal and fullscreen modes.

## v4.6.0

### Feature

- Unread message counts now stay in sync across all linked devices.
- Search for messages directly within any chat room.
- Easily navigate through conversations with visible day markers while scrolling.
- Long-press the app icon to scan or share your Keet QR instantly.
- Display your actual headset or audio device name in call settings.
- Emoji suggestions when typing ':' in the chat input to get instant emoji recommendations.
- New "About Us" section — Learn more about Keet and Holepunch directly from the app.

### Improvement

- Room QR codes now include the room's avatar for easy identification.
- Join the community room matching your selected language when prompted to discover Keet communities.
- Clearer actions and smoother transitions in DM rooms UX.
- Cleaner and more consistent search bar visual style.
- File upload progress improvements.
- Shows packages per row for better readability.
- Room info redesign.
- Improved file preview generation.
- More responsive and visually consistent emoji picker.
- Improved unread message indicator
- Cleaner room invitation messages
- Refreshed app store details.

### Fix

- Fixes DM loading and display issues
- Fixed audio device switching when enabling video in calls.
- Fixed jumping reaction bar when reacting to messages.
- Fixed reported message display and related linting issues.
- Fixed QR code scanning on iOS when linking devices.
- Fixed disabled button rendering issues.
- Fixed admin badge alignment when renaming rooms.
- Fixed device link QR detection.
- Fixed deleted device display handling.
- Fixed image picker behavior and thumbnail cache.
- Fixed reaction bar jumps and keyboard persistence after opening room links.
- Fixed emoji list being half hidden in the picker.
- Fixed member visibility and type parsing issues.
- Fixed avatar edit panel not sliding up properly.
- Fixed .HEIC and .HEIF file handling on Android.
- Fixed room title copy (copies title instead of key).
- Fixed lobby search loading and repeated QR scan errors.
- Fixed inactivity notification crash on iOS when in background.
- Fixed startup crash on x86_64 devices.
- Fixed file upload status and preview generation.
- Fixed deleted message handling when removing files.
- Fixed edit message file removal behavior.
- Fixed byte size limits in link previews.
- Fixed room info logic and layout issues.
- Fixed scroll position for loaded messages.
- Fixed scroll behavior during fast deceleration.
- Fixed missing attached file dimensions.
- Fixed broken app term links and minor cleanup.


## v4.5.1

### Fix

- Fixed unreads not displaying correctly after upgrade.
- Messages with link previews now send reliably without triggering errors or stuck rooms.
- Fixed call disconnection error on iOS.
- Fixed crash when inactivity notification is sent while the app is in the background on iOS.
- Fixed QR scan error messages.
- Fixed DM auto leave behavior.

## v4.5.0

### Feature

- Remove linked devices from your profile.
- Push notifications now include the rooms' avatar for easier recognition.
- Moderation upgrades for better room management.
- Room admins and moderators can now delete files directly from the room options.

### Improvement

- Updated username validation message to specify Latin letters.
- Large file collections now load in pages for smoother scrolling.
- Swipe gestures and loading placeholders improve the room list experience.
- Unified push notification texts and emojis for consistency.
- Improved emoji handling, input stability, and blur intensity control.
- Refreshed call button design.
- Faster media previews.
- Unified handling of camera, microphone, and photo permissions.
- Removed internal usage of Markdown.

### Fix

- Muted users can no longer start calls or create QR codes.
- Elimination of brief black flashes in media previews.
- Fixed unexpected DM call pop ups when notifications are off.
- Resolved file deletion edge cases and ensured proper cleanup of file types.
- Fixed emoji copying and markdown rendering issues.
- Resolved overlapping tooltips, layout glitches, and scroll issues in chat.
- Various minor crash and edge case fixes, including QR errors and link previews.
- Fixed crash on language selection screens.
- Updated build scripts for Xcode 26 compatibility.


## v4.4.4

### improvement

- Replaced FAQ link with the new Keet Support page.
- Updated blur effect for reported message

### Fix

- Temporarily hidden the hide media & file section in the Room

## v4.4.3

### Fix

- Swipe through image cause app hang/crash
- Room options cause android app crash
- DM request opens blank room with roomType error

## v4.4.2

### Fix

- Fixed scanning a DM QR not working.
- Fixed push notifications and DM call ringing not working when the app was in the background for less than 30 seconds.
- Fixed a duplicated ‘Show all’ button appearing on long messages.

## v4.4.0

### Feature
- Room administrators and moderators can now manage join and leave events in the chant.

### Improvement
- Enhanced chat performance and reliability
- Improved lobby scrolling and rendering performance
- Improved lobby list and removed placeholder.
- Support for excluding file ID in replies with link previews.
- Added a "Show All Text" button for long messages.
- Set Android launch mode to single instance for smoother handling.
- Pressing a link preview now takes you directly to the URL.
- Extended image preview support.
- Synced DM room activities texts with desktop.
- Improve DM unread counts user experience.
- Swiping back clears search instead of minimizing the app.
- Improved layout consistency by switching to a container component.
- Enhanced emoji picker.
- Added toast notification when a file is cleared.
- Ability to mute members directly from chat.
- Clearer message when ID recovery fails.
- Show bare-media version in the software info screen.
- Simplified chat anchor logic.
- Added layout animation to the room list for a smoother experience.
- Link previews are hidden when reported.
- Removed 10 files upload limit.
- Medium preview avatar now shown in room options.
- Unified chat parser with desktop.
- Refactored keyboard views into a single component.

### Fix
- Long inline code no longer breaks the chat UI.
- Adjusted line color for better visibility.
- URLs in messages open correctly.
- Disabled screenshots and replays for privacy.
- Improved handling of wakeup timers.
- Long press on a mention no longer breaks functionality.
- Fixed input freeze after media preview requiring a double tap.
- Emoji sheet no longer causes freeze in empty rooms.
- Can scroll correctly in a new chat.
- Long inline code no longer breaks the lobby view.
- Fixed double anchor and scroll issues in chat.
- Media sharing from Safari now works.
- Mentions picker works correctly when input is focused.
- Sending animated images is now supported.
- Video previews display correctly.
- Rooms without a title now show properly.
- Fixed keyboard focus state issues.
- Can now send saved images from the Media Viewer.
- Files with spaces in names are handled correctly.
- Long messages from desktop now display "see more" instead of being cut off.
- Improved autoscroll performance in lobby.
- Fixed avatar preview issues with Pear links.
- TIFF image handling works correctly.
- Usernames are displayed correctly in the lobby.
- Inline code styling fixed on mobile.
- Added extra animation when switching between keyboard and emoji keyboard.
- Emojis cut correctly across multiple lines.
- Pasting an image in chat works.
- Links in messages now work for all users.
- Android notification grouping fixed.
- Join/leave events are hidden by default.
- Reply icon is correctly aligned when swiping to reply to your own message.
- Push notification paths are normalized.
- Fixed jump issues when navigating to new messages.
- Bottom sheet padding updates correctly instead of shifting.
- First DM request now arrives correctly.
- Chat input no longer gets stuck and scrolls to bottom with long messages.
- Fixed short message previews.
- Rendered list holds its position correctly.
- Fixed file processing issues.
- Lobby keyboard now works and renders anchor correctly.
- Large file uploads now work reliably.
- Anchor position follows keyboard correctly.
- Timestamps for received messages display correctly.
- Keyboard closes when leaving the lobby.
- Joining a call via QR image now appears in front of the scanner.
- Editing messages with link previews works.
- Autoscroll anchor works correctly for new local messages.


## v4.3.2

### Fix

- Fixed rooms failing to load caused by a message deletion edge case.

## v4.3.1

### Fix

- Fixed rooms sometimes getting stuck in a restoring state on Android.
- Fixed the message list briefly scrolling the wrong way after you send a message.
- Prevented error loops: if logging an error fails, it no longer throws or crashes the app.
- Made push notifications more reliable on Android by coordinating the push handler with a lockfile.
- Fixed crash when opening some rooms by updating a core dependency.

## v4.3.0

### Feature

- Support leaving DM rooms.

### Improvement

- Shortened sync time via background content fetch.
- Simplified anchor logic and unified keyboard component. 
- Emoji sizing now respects device fontScale. 
- Hide link preview when it has been reported. 
- Improved anchor handling (active keyboard, batch scroll).
- Improved large file upload handling; addressed speed and download issues. 
- Swiping back now clears the search bar/results instead of minimizing the app. 
- Removed the 10 MB upload limit and improved progress/failure handling. 
- Added layout animation to the room list. 

### Fix

- Fixed reply-to messages with link previews showing images instead of text. 
- Fixed blank lobby keyboard / anchor rendering outside the view. 
- Rendered list now retains its position after updates.
- Anchor position now follows the active keyboard correctly.
- Fixed timestamp location for received messages (UI and landscape video). 
- Autoscroll anchor now works on new local messages.
- Fixed last-character emoji rendering bug.
- Corrected landscape video scaling.
- Keyboard now stays open when navigating from the lobby. 
- Fixed avatar reordering on scroll and avatar selection flow.
- Fixed file processing bug. 
- Joining a call now respects mic preference and permission flow. 
- Fixed bottom-sheet join skipping mic preference. 
- QR image join now appears above the scanner.


## v4.2.1

### Fix

- Background core errors are now logged instead of showing error banners.
- Fixed crash when joining certain community rooms.
- Fixed Italian translation during manual onboarding.

## v4.2.0

### Feature

- Edit or update your username directly from your profile.
- File upload progress indicators.
- Faster image previews via compute-worker integration.
- View original images and load large previews in chat.
- Room mute settings now sync across devices.

### Improvement

- Removed Rive for custom emojis and certain layout animations to improve stability.
- Selected images/videos appear instantly in the chat composer.
- Anchor pauses when you scroll manually in chat.
- Improved user experience for large messages in chat.
- Smoother scrolling in the room list.

### Fix

- Bottom sheet now closes before picking an avatar.
- Fixed WebP rendering issues on Android.
- Stabilized the scroll to bottom behavior.
- Restored link color in chat messages.
- Fixed truncated links.
- Fixed avatars appearing as squares.
- Fixed emoji overflow.
- Fixed unresponsive scrolling in username search.
- Corrected avatar border color in the room list.
- Fixed push notifications showing a null title.
- Camera and microphone permissions are now requested when needed.
- Fixed bottom sheet not opening fully after joining via QR.
- Fixed room icon background color.
- Updated push notification action UI.
- Fixed emoji keyboard being dismissed after sending an emoji.
- Fixed avatars not saving.
- Fixed reconstruction of shorthand emojis.
- Fixed media sharing via system share/intents
- Removed duplicate 'copy' option in the message menu.
- Fixed sequential DM request handling.
- Fixed chats occasionally getting stuck.
- Fixed errors when sending very long messages.
- Fixed message preview inconsistencies in the lobby.
- Fixed role permission visibility.
- Fixed code block layout issues.
- Fixed notification sound handling.
- Fixed crashes in the media picker, camera, and file picker.
- Fixed voice note playback speed button.


## v4.1.1

### Fix

- Resolved occasional errors when creating a username.
- Fixed an issue where setting or editing a username could get stuck until another user triggered a change.
- Fixed the inability to edit usernames in production.
- Eliminated large blank spaces appearing in chat and profile screens.
- Messages no longer shift below the keyboard while typing.
- Message previews in the lobby now display consistently.
- Stats bar no longer overlaps the chat box.
- Scanning a QR code for an existing DM now correctly opens the chat instead of re‑sending a request.

## v4.1.0

### Feature

- Faster app start up time.
- Search users through global search field and connect with them via DM.
- Connect with users via DM by sharing your new profile QR code. 
- Re‑enter your profile secret seed phrase under settings for improved account recovery.

### Improvement

- Show live byte progress while downloading files.
- Prevent the phone from sleeping during long file downloads.
- Added a runtime section to the Software Versions screen.
- Refreshed share profile screen UI.
- Improved in app tooltip components and updated overall tooltip styling.
- Added a loading state for pending username edits.
- Added medium resolution avatars to profiles.
- Removed scroll bars from screen views.
- Improved in app notification handling.
- Chat badge counter now appears immediately on room entry.
- Upgraded to Expo 53 and React Native 0.79.
- Migration banner now shows remaining room count.
- Emoji keyboard mounts on demand.
- Updated wording for "Started a call" events.
- Removed the file delete icon under media & files section.
- Updated Reactotron custom command parameters.

### Fix

- Files with 0 bytes now display correctly.
- Edit tag no longer shows on deleted messages.
- Long emoji strings in after replying to action are now truncated -gracefully.
- Disabled reactions on reported messages.
- Multi line messages no longer overlap metadata.
- Correct input focus border color.
- Caller name now appears in Android notifications.
- Finish button remains disabled until account recovery is complete.
- Lobby state now updates correctly; core starts earlier to avoid delays.
- Fixed squeezed avatars in the lobby.
- Added max length validation to the room name field.
- Correct button logic in DM View.
- Normalised background style for bottom sheet buttons.
- Toasts no longer overlap emoji animations on long text.
- Fixed iOS multi line input focus issue.
- Upload stats now display during file uploads.
- Removed initial linear animation in the username search bar.
- Bottom sheet for message deletion is now smooth.
- Sending a voice note on iOS no longer triggers errors.
- Custom Keet emoji notifications now render on Android 4.0.
- Fixed emoji overflow.
- Unblocked scroll when the keyboard opens on iOS.
- Added safe area insets on the Set Username screen.
- Fixed window metrics type issue.
- Correct initial safe area on iPad.
- Resolved chat screen overflow on small displays.
- Pinned header no longer overlaps content.
- Correct member name in lobby last message preview.
- Restored voice note waveforms.
- Removed DM banner; hidden call button logic adjusted.
- Resetting a Room ID now works reliably.
- Reported messages can be unpinned again.
- Fixed banner text and corresponding tests.
- Fixed user avatars now appear in @ mentions.
- Offline indicator now shows while verifying usernames.
- Fixed toast messages for leave room events.
- Message send performance improved by show/hide instead of re render.
- Animated height fixes for bottom sheets.
- Fixed Android navigation flicker.
- Fixed keyboard overlapping action buttons.
- Sending a new voice note no longer blanks earlier notes.
- Can now join incoming call even without mic permission.
- Call started icon now matches desktop.
- Onboarding screens handle orientation changes correctly.
- Correct flavour suffix in Android builds.
- Fixed ripple effect on Android navigation bar buttons.
- Reduced unnecessary FlatList re renders in chat.
- File preview components now receive the correct fileEntry.
- Fixed video attachments.
- Fixed occasional crash on the files screen.
- Continue button stays disabled if device name is empty.
- Fixed profile name colour in chat.


## v4.0.5

### Fix

- Fixed a crash that could occur when the app was in the background.
- Fixed room mirroring completing successfully and room joining.
- Fixed an issue where the profile setup screen reappeared after migration.
- Messages sent from a suspended device now reliably appear on Desktop without needing to relaunch the app.
- Fixed issues preventing users from leaving broadcast rooms.
- Fixed message rendering in chats reliably.
- Fixed a bug where search results in the room list appeared in reverse order.

## v4.0.4

### Fix

- Avatars no longer disappear or revert to initials after a call.
- Rooms you join now sync correctly to all linked devices after leaving and re entering.
- The user profile view now swaps the DM request button for Chat and Call once your request is sent and accepted.
- Improved room pairing reliability and removed deadlocks that could stall room connections.

## v4.0.3

### Fix

- Removed the ‘Waiting for other user to accept’ banner for DM request senders.
- Fixed peer count briefly showing two different numbers when entering a room.
- Restored mentions in lobby message previews.

## v4.0.2

### Fix

- Fixed searching room list slows down performance
- Fixed wrong image preview
- Fixed migration banner to show progress remaining

## v4.0.1

### Fix

- Fixed broken legacy v3 room Plan B; now loads without errors or stalls.
- Fixed performance wakeup loop that was spiking CPU and battery after launch.
- Fixed migration banner, notice now disappears automatically when the upgrade is done.

## v4.0.0

### Feature

- Keet 4.0.0 introduces a new engine which improves performance, app scalability and sets the ground for a new set of features development.

### Improvement

- Faster room loading with optimised icons and image-preview caching.
- Media previews respect maximum image size to save bandwidth.
- Added a system-update banner to keep you informed of important upgrades.
- Cleaner room creation flow and refined DM request handling.
- Down arrow and room avatar colours match desktop application.
- Bottom tab bar is now hidden until onboarding is complete.
- Clearer username error messages and progress indicators on slow networks.
- Better feedback form now includes your username automatically
- Call experience tweaks: hangs up cleanly; DM ring logic improved; Android auto-end in background.
- Introduced hang-up icon for when call ends in rooms.
- Device naming screen now auto focuses the input field.
- Updated confirm device screen.
- Software version list now shows Hyperdiscovery and lists WebRTC as keet-webrtc.
- Refreshed onboarding pages and UI text updates.
- Improved audio record UX and many 

### Fix

- Fixed avatar rendering issues.
- Removed grey bars at the top of several pages.
- Stopped the tooltip from appearing when the username is already set.
- Aligned the error-log message-field layout.
- Resolved cursor and emoji picker jumps when switching between emoji and keyboard input.
- Corrected chat text input width.
- Restored fullscreen video previews.
- Fixed image loading status indicators.
- Adjusted code block spacing for messages sent from mobile.
- Prevented locked recordings from following you when leaving a room.
- Fixed a crash when opening a room on Android.
- Stopped unnecessary FlatList re-renders.
- Center aligned preview images.
- Resolved chat UI breakage after double tapping the emoji picker icon.
- Corrected contentFit on image messages.
- Ensured pinned messages remain visible during a call.
- Fixed speaker tooltip content overflow.
- Calls: fixed orientation breaks, crash when app is killed, call-ring answer now opens the screen.
- Resolved unrecoverable error when sharing a file from Google Files.
- Eliminated flicker when searching usernames.
- Disabled button presses while a tooltip is visible.
- Fixed Discover Communities being cut off on small devices.
- Disabled bottom tab presses when no identity is set.
- Corrected tooltip orientation on tablets.


## v3.25.5

### Fix

- Fixed batch error logs triggered during room syncing

## v3.25.4

### Fix

- Fixed crash on app launch for Android devices

## v3.25.3

### Fix

- Fixes scrolling causing crashes on iOS and Android

## v3.25.1

### Fix

- Fixed an issue preventing DM room members from manually upgrading the room version
- Resolved swarming connection issues by updating internal networking dependencies

## v3.25.0

### Feature

- Users can now create their unique usernames 
- Introduced option to name your devices
- Join rooms by scanning a QR code from the lobby
- Option to delete your account 
- Call preview before joining
- Call timeout alerts
- Full-screen incoming call on Android
- Listen to audio files at 1.5x speed

### Improvement

– Improved call join/leave flow and UI consistency
– Screen sharing now displays at the same size on iOS and Android
– App checks if a room supports calls before navigating to call settings
– Handled call ring and hangup events for DMs
- Prevented Android modal views from overlapping buttons
- Tapping outside the emoji keyboard now dismisses it
– Mention colours updated for better visibility
– Improved reply icon animation
- Synced chat text input state with UI updates
- Long-pressing preview images now shows chat options
- Status bar color now changes dynamically
– Increased emoji screen size and functionality
- Custom device names now appear when linking a new device
- Improved badge count behavior on iOS and Android
- Broadcast rooms now show only the title, hiding sender name
- Smoother swipe animation in the lobby
- Notification badge and mute icon layout improvements in the lobby
- Emoji picker screen made larger and more functional
- Custom device names now appear when linking a new device
- Disabled top right buttons for users who haven't completed onboarding
- Increased touchable area for top-right icons in the lobby
- Improved bottom sheet animations

### Fix

- Fixed swipe regression in the lobby
- Fixed deep links failing to join rooms
- Fixed emoji picker and text input cursor jumping when switching keyboards
- Fixed chat input icons being unintentionally disabled
- Fixed lobby buttons staying in a disabled color state
- Fixed no activity call button remaining after call ended
- Handled Autobase writable errors in chat
- Fixed incorrect mention colors
- Converted room tips to full-screen views
- Fixed avatar issue on invitation previews
- Fixed incorrect handling of filenames with URL extensions
- Removed unwanted decoding of filenames
- Fixed username tooltip position in the lobby
- Fixed emoji keyboard not closing properly
- Fixed logging after app suspension
- Fixed Android notification subscription on devices below Tiramisu
- Fixed issue with pasting join links silently failing
- Handled call resume/suspend when triggered from lock screen
- Fixed Arabic layout rendering bugs
- Prevented double calls to scroll-to-message
- Fixed UI jumping when returning from Room Members to Admin screen
- Fixed chat input not clearing after sending messages
- Audio recording now stops on long-press release
- Fixed scroll-to-message reliability
- Tooltip on room action buttons now displays correctly
- Fixed pinned message header and code block display issues
- Fixed voice recording lock icon overlapping chat input
- Fixed mentions not returning results
- Fixed gesture interaction issues
- Prevented duplicate room openings on repeated taps
- Enabled autocorrect in chat input
- Fixed alignment issues for older messages


## v3.24.2

### Fix

- Fixed crashes
- Fixed suspension deadlock
- Fixed link preview

## v3.24.1

### Fix

- Fixed UI freeze when creating or joining the first room after a clean install
- Fixed an issue where typing in the chat could cause random backspaces on Android
- Fixed issue when calls are taking from lockscreen

## v3.24.0

### Feature

- Incoming calls now ring in DM rooms, with improved call notification handling
- Swipe left to reply
- Added support to send multiple emojis, including a new bare emoji
- Migrated to the new React Native Architecture for improved performance

### Improvement

- Improved group chat creation flow
- Improved chat performance
- Pinned messages now have paging, updated visuals, and better timestamp handling
- Replying to deleted or reported messages is now disabled
- Scroll improvements and reduced lag while navigating messages
- Enhanced chat events transition effects
- Improved emoji rendering, code block layout and input parsing behaviour
- Updated chat input layout and behaviour
- Improved positioning of custom emoji in room titles
- Smarter layout and transitions for media, file previews and clearing cache
- Improved lobby search, file progress clearing, avatar behaviour and keyboard interaction
- Adjusts height correctly when creating broadcast rooms
- Improved handling of notification grouping, sound and fallback behaviour
- Improved layout and localisation for Arabic and RTL languages
- Reduced CPU usage

### Fix

- Fixed join link pasting failing silently
- Fixed room title/description trimming in lobby
- Fixed under count jumping in lobby
- Fixed text cutoff in lobby
- Fixed emoji size too small in some cases in chat
- Fixed text not clearing after sending in chat
- Fixed input paddings in chat
- Fixed flashing send icon in chat
- Fixed room opens multiple times when tapped repeatedly
- Fixed mention doesn’t return result
- Fixed voice note recording delete button breaking the chat input
- Fixed clearing the app share context on screen focus
- Fixed fast scroll causing crashes
- Fixed swiping in lobby issues
- Fixed edited timestamp alignment and and size
- Fixed codeblock alignment
- Fixed case insensitive link parsing
- Fixed reported message showing as a normal message
- Fixed videos with no preview and file cache issues
- Fixed Arabic layout bugs
- Fixed device link error
- Fixed layout animation crash
- Fixed invite QR code


## v3.23.2

### Fix

- Fixes call sound issue at the start of a call

## v3.23.1

### Fix

- Upgrade rive to v9 due to crash issue
- Fix crash on launch for android 10 and below

## v3.23.0

### Feature

- Display unread message count
- Implement scroll to pinned messages
- Transitioned to bare-kit architecture
- New app background optimized for performance

### Improvement

- Set max width for chat event file container
- Handled webp and GIF for preview
- Sync own text background color with desktop
- Update show all button design
- Updated code block rendering style
- Wide image with long file name not fill the available width
- Load images in consistent way
- Disable keyboard autocomplete in search
- DM request to show source before accept
- Swipe from left on RTL layout
- Android badge count
- Update onboarding and profile setup flow
- Add show more/less stats button
- Reduced confirmation step clicks
- BottomSheet enhancement
- Add rules to Android manifest for < android 12
- Update Recover Account logic
- Update translation

### Fix

- Fix flicker in splash screen
- Tooltip positioning on fresh install
- Mic turns on automatically when you click the “ongoing call” notification
- Manage animate emoji
- Anchor flashing number on autoscroll
- Prevent reactions flicker in pinned message
- Mention highlight based on the role
- Attempt to align emoji same line
- Update way to handle long press
- On scroll to reply/pinned message is covered by pinned banner
- Inline pin message overlap
- Force RTL layout on RTL language to avoid timestamp overlap
- Codeblock alignment withing the text component
- Timestamp string overlapping message
- Inline timestamp is vertically centered in message bubble
- Scroll to bottom after send message
- Prevent blank space & unread banner for messages from blocked user
- Adjust show all button padding
- Show send icon in revert direction in Arabic
- Correctly position timestamp spacer to avoid overlap
- Close report message bottomsheet before showing next sheet
- Pasting image rotates it 90 degrees in RTL langauge
- Parsing shared video dimensions
- Update & align status icons
- Network status flickering
- Message item pressable re-rendering
- Profile picture slide up gets stuck
- Message preview wrong alignment on RTL layout
- Adjust content height when keyboard is open when creating broadcast room
- Dismiss room creation page after creating a broadcast room
- Clicking a room multiple times opens the room multiple times
- DM avatar faded
- Crash when clicking + to join a room
- Update splashscreen background color
- Network status alignment
- Fix Restart app crash
- Create and join modal input border
- Onboarding tool tips are out of alignment
- Fix Edit Profile Bottom sheet stuck
- Fix statusbar warnings on ios


## v3.22.1

- Fixed crash on Startup.

## v3.22.0

### Improvements

- Accessibility fixes for small screen devices
- Rewrite bottom sheets
- Rewrite onboarding Tooltips
- Prevent soft reload app when Android config change
- Update legal TOS
- Replace unknown with icon in push notification
- Update loader and chat bubble color
- Timestamp placement improvement
- Sync reported message UI with desktop
- Hide the Reply message on Pinned message
- handle unsupported files & apply consistent media fileSize
- Update preview attachment logic
- Added swiping to dismiss “Call started!” modal

### Fixes

- Push notification issue in core
- DM default avatar not consistent issue
- Onboarding screen fixes
- Set avatar color based on member name
- Android crashes while deleting notification channel
- Search input jumpiness on RTL layout
- Fix layout of Version Screen
- Fix search and pairing UI inconsistency
- Persist member search state after navigate
- Notification page title
- Settings list items text not responsive at large font sizes
- Item text not responsive in Lobby
- Reset navigation when leave the room
- Limit Member list to 5 in compact mode
- When edit room to have no name kills room
- Pin message on long press not showing
- Fix link preview for name decoding
- Timestamp overlaps some messages
- Show timestamp inline with reactions
- Update input font size
- Chat screen overflows
- Switch to simple strategy for input text wrapping
- Increase line number for link preview title
- Hide reply to on deleted item
- Restrict center aligned event width
- Handle deleted on long press
- Reported message timestamp overlap issue
- Fix broken profile name layout on pinned message
- Update parsing links using marked js lexer
- URL Preview overflowing container
- System events space issue
- Voice message accessibility
- File message inconsistency
- Loading SVG text overflows container
- Fix image placeholder layout to prevent content overflow
- Voice notes on mobile played at different speed


## v3.21.1

- Fixed issue where chat gets stuck

## v3.21.0

### Feature

- Update core with [rocksdb](https://github.com/holepunchto/librocksdb)

### Improvements

- limit Member list to 5 in Room profile screen

### Fixes

- Fixed potential crash due to media preview
- Fixed text overflows for svg, link preview events
- Fixed to not trigger long press deleted message
- Fixed reset navigation when leave the room
- [Android] fixed paste action in Chat input field
- [IOS] Update minimum requirement to IOS 16

## v3.20.0

### Improvements
- Support copy and paste images into chat input
- Keep screen on when a call is in progress
- Improve RTL language support across Android
- Can access filter bar even offline
- Improved chat joining room animation
- Sync no message scenario with desktop
- Improved Multiple message previews
- Add extra bottom offset to interactive keyboard
- Media preview transition improvement

### Fixes

- Fix feedback form crash on submit
- Fix double timestamp on pinned messages screen
- Fix pinned messages background is not blurred
- Hide the reply message on pinned message
- Fix MKV video handling issue
- Fix In-view sync issue in chat
- Update timestamp on focus in the lobby
- Fix chat reaction click not responsive
- Fix attached media lost when typing
- Avoid running intervals when the app is inactive
- Fix DM profile call button logic
- Fix spamming create button creates multiple rooms
- Fix android lobby jumps
- Fix android textinput scroll indicator
- Avoid crash when opening a room with an attached SVG image on iOS <= 17
- Fix stats bar not expandable
- Fix member name color in replies
- Disable keyboard swipe gesture for Android
- Add aiff as unsupported audio type for android
- Correctly show office related file icons, report icons, and unplayable video files icon
- Avoid use of thumb to seek audio voice note
- Drop android devices support for armeabi-v7a architecture


## v3.19.1

### Fixes

- Fix Unable to add reactions to (last) message (keet-store)
- Fix lobby flicker while has plenty rooms
- Fix chat reaction click not responsive
- Fix compress image warning

## v3.19.0

### Features

- Reply to media

### Improvements

- Add call timeout alert
- Improve chat list rendering
- Improved keyboard interactive in chat
- Support non-English alphabet character initials
- Preserve all new lines
- Update audio message UI
- Update reply UI
- Persist pinned message header when keyboard is shown
- Improved dead zone after adding media to Chatbox

### Fixes

- Fix Sent messages occasionally silently fail to send
- Fix infinite loading spinner when enter app from background
- Make tooltips dismissible & increase close timeout
- Fix avoid scroll to end when edit message
- Fix ios share files
- Fix URL parsing and handling in chat input
- Fix Cant long press copy a url
- Fix MemberTag condition logic and styling
- Prevent duplicate reaction bar for voice notes
- Fix long-press reaction not working
- Fix reactions cause media to move left
- Fix return to call button flicker
- Fix Identity Intro page can’t scroll on small devices issue
- Fix unindexed room warning icon color
- Show ‘someone’ when username not found for notification
- Navigate to room options after downgrade self to peer
- Centered lobby action button text


## v3.18.1

### Improvements

- Improved chat scrolling performance
- Preserve all new lines in Chat

### Fix

- avoid network handler to run while app is in background
- fix room info media file entry mismatch

## v3.18.0

### Features

- Express profile setup for existing users

### Improvements

- Play gif in chat
- Add autofocus and zoom to the camera component
- Update new user room tip UI
- Updated room background
- Update unsent draft icon color in lobby
- Update room options UI
- Update design of audio files
- Increase chat preview spacing
- Update avatar size and message preview spacing
- Update reply message component
- Update file stats display
- Update min requirement to Android 9 (sdk 28)
- Update translations

### Fixes

- Refactor chat events
- Fix chat form crash on submit
- Fix android image thumbnail resolution is lower than iOS
- Fix leave room hangs on black screen
- Fix video doesn’t stop playing when going back
- Fix voice only when there’s text
- Fix room detail information UI
- Fix getting in-app toast for blocked user
- Fix media preview disappearing on restart
- Fix filename toLowerCase issue
- Fix enable loud-speaker when turning on cam
- Handle no camera permission on take photo
- Wait for keyboard to dismiss before open tooltip in room
- Fix can’t long press copy a url


## v3.17.0

### Features

- Express profile setup
- Add SVG, HEIC image file support in chat
- Add Audio tab in Media & File

### Improvements

- Scroll to latest message with animation
- Correct condition check when showing unread banner
- Improved link preview image and text display
- Preserve new line in Chat
- Generate Android Audio Waveform properly
- clicking on in app toast will open to that room
- Update Onboarding flow
- Update Setup Name page UI
- Update Device Link flow UI
- Update Recover Account flow UI
- Show offline stat in lobby and room title
- iOS background refresh
- Handle invalid mute/unmute operations
- Show boot date time to stats
- Upgrade to React Native 0.76

### Fixes

- Enable loud-speaker when turn on cam
- Other app music doesn’t pause when joining a call on iOS
- Fix mentions autocomplete
- Revamp the preview file upload logic
- Fix Messages hang outside the right of the screen
- Avoid file opener when saving files
- Big files download status wrong in android
- Display full image at MediaPreview
- Clear file behaviour
- Fix media files
- Fix missing audio/video duration and byteLength
- Fix unable to upload SVG file
- Fix unable to save SVG on iOS
- Can create admin invites with no expiry
- Refactor push subscribe flow
- Refactor UserProfileScreen
- Fix exiting full screen when video ends crashes app
- Scale font properly across all member avatars (已編輯)


## v3.16.1

- Resolved Android crash under certain conditions during app initialization.
- Addressed core stability to resolve frequent crashes in various scenarios.
- Fixed an issue where all messages appeared blurred in the preview after reporting a single message.
- Fixed a crash that occurred during backgrounded calls when receiving push notifications.

## v3.16.0

### Features
- Member mute/unmute functionality
- Implement ignore DMs and context update.

### Improvements
- New icons to differentiate group chat, DM, and broadcast rooms
- Improved chat input and button sizes
- Updated DM request notification UI
- Enhanced chat event components refactoring
- Improved link preview processing
- Enabled chat deceleration rate and windowSize by default
- Implemented new UI for reporting inappropriate messages
- Media auto-play when clicking on video
- App will linger longer in the background based on OS feedback

### Fixes
- Fixed first message in broadcast room not displayed
- Corrected chat header loading issue
- Fixed font scaling across member avatars
- Fixed account avatar to show member display name
- Resolved issue with unread messages banner
- Fixed messages hanging outside screen
- Corrected iOS notification titles for direct messages
- Fixed toggling speaker in calls crashing the app
- Resolved recovery phrase display issues
- Fixed preview handling for images and files
- Corrected URL preview styles
- Fixed offline red dot indicator
- Addressed chat input and preview issues
- Fixed member name rendering with trailing backslash
- Resolved spinning wheel in member list search
- Fixed tiny GIFs breaking UI

## v3.15.3

### Fixes
- Fix send email address but got mixed words
- Fix show file icon of attached doc
- Fix dmg file treated as image
- Removed maxHeight restriction to the file


## v3.15.2

### Fixes
- Fix unable to view latest message in small rooms
- Fix miss dimensions when upload image previews (ex: github link previews)
- Show URL previews sent from desktop
- Correctly process and render member names with trailing backslash in Chat

## v3.15.1

### Improvements
- Align with desktop, show white background button when function disabled

### Fixes
- Fix crash when received over 200 notifications
- Fix tiny gifs break the UI when loading
- Fix DM keyboard freeze & float create room button
- Fix call loading infinitely when enter from dialog
- Fix Spinning wheel when getting no results in member list search
- Fix max-height of invitation/link preview
- Fix preview for the unsecure url request
- Fix Custom emoji out of position on lobby preview and toast and single emoji not scaled up
- Fix message preview + toast displayed in lobby for blocked messages

## v3.15.0

### Features
- Links can generate preview
- Room admin can remove member from a room  (for new rooms only until full rollout)

### Improvements
- Room invite can have image preview
- Update various designs including DM, Pinned message, call top, unindexed room warning
- Update device name editing
- Update mention link handling
- Update mention username when changed by user
- Optimize system events

### Fixes
- Fix inline code viewport spillover
- Fix various emoji display issues (multiline, single emoji scaling)
- Fix markdown link formatting
- Fix Chat message editing
- Fix message auto scroll and anchor issues
- Fix image picker error on Android
- Fix error when long press voice note
- Fix lobby mentions style
- Fix leaving and re-entering call, mic is auto-toggled
- Fix to prevent link clicks in lobby and pin preview
- Fix open image is unresponsive in chat
- Fix started a call shown as a message and not an event

## v3.14.2

### Fix:
- Markdown not being sent
- single apostrophe sent as escaped character
- & ampersand parsed/expanded in lobby search & can't be deleted
- emoji gets corrupted or displaced in sentence when sent with line space
- extra emojis added to mentions
- Prev message (emoji corrupt) gets removed from chat


## v3.14.1

### Improvements
- Core update to enable DM for all rooms

### Fixes:
- Fix sharing file menu still shown in the lobby after app go background
- Fix UI breaking with media & emojis

## v3.14.0

### Features:
- Direct Message (Limited to newly created room until all rooms upgrade next week)
- Blind media mirroring for all rooms

### Improvements
- Faster speed between clicking push notification to app opening
- Role Management: Admin/mod of the room can change user role directly in room setting

### Fixes:
- Fix unable to toggle mute/unmute
- Fix able to hear send/receive msg sounds when phone is on silent
- Fix sending message to a room while in a call turns on loudspeaker
- Fix inaccurate anchor count with each visit to the lobby
- Fix sound for send message
- Fix calls are joined with mic muted
- Fix limited access to profile picture throws unknown error
- Fix videos sent from mobile don’t have previews on desktop
- Fix recorded videos are in landscape chat bubbles
- Fix feedback form crashes on submit
- Fix filtering out current room activity toasts
- Fix message preview text size varies for chat events


## v3.13.1

### Improvements:
- Roll out block user

### Fixes:

- Fix recorded videos are in landscape chat bubble
- Fix unknown error when allowing limited access to profile picture
- Fix Videos sent from mobile don't have previews on desktop

## v3.13.0

### Improvements:
- Broadcast feed disclaimer page
- Seed phrase confirm page tooltip and styling
- Media preview video handling

### Fixes:
- Fix feedback form crash on submit
- Fix download error on limited-access file
- Fixed unindexed warning hiding behind chat
- Fix profile pics not saved
- Fix call speaker selector flickering
- Fix error when changing avatar


## v3.12.1
- Fix room scroll
- Fix reactions

## v3.12

### Feature
- Error Log with reporting

### Improvements
- Improve room loading speed
- Reduce memory consumption on chat screen
- Decrease lag when inputing text
- Revamp Audio Waveform
- Use regex to validate prefix for emoji autocomplete
- Update invite message text

### Fixes
- Fix various call issues
- Fix to reduce room screen legacy code & reduce re-renders
- Fix Profile tab shows network indicator during app startup
- Fix sound uneven loudness on receiving and sending messages
- Fix add url sanitize function to room search
- Fix to remove add reaction button from pinned messages
- Fix to invalidate chat cache at different time
- Fix to disable reply text for chat events
- Fix pin icon moving around when adding reactions
- Fix messages in chat with decreased opacity
- Fix file delete error
- Fix to not download initial video fragment if preview is not defined
- Fix Profile tab shows red dot for a while during app startup
- Fix red flicker on profile images
- Fix don’t show error for expired links
- Fix to reduce re-renders on Members List
- Fix to update the chatInput fix position on navBar navigation
- Fix to not show error when user cancel image selection

#### Android specific
- Fix android crash on pick multiple files
