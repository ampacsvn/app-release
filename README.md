# Project management 
Create, Check, Delete, and review the issues on 
https://github.com/orgs/ampacsvn/projects/13
## app-release(16/12/2026)

 
app release note:
1. apply new icons

[ParadiseV1.0.31](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_16_dec_1.0.31.apk.zip)


## app-release(17/11/2026)

 
app release note:
1. Add firmware images for Rose, NMDIL, and SDIL
1. Add new firmware support for L-WAND-B-CVS and L-BLLT-B-CVS
1. Fix an issue with device selection when opening the Live Control and Customize screens
1. Fix an issue with custom pattern playback on Android

[ParadiseV1.0.30](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_17_nov_1.0.30.apk.zip)


## app-release(3/11/2026)

This is an app release note:
1. Add a new command for playing custom patterns, available exclusively on SDIL devices with firmware 1.0.0.7
1. Implement charging lighting (#55)
1. Add inline lighting and vibration controls for multi-device mode (#66)

[ParadiseV1.0.29](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_3_nov_1.0.29.apk.zip)


## app-release()

 
This is an app release note:
1. Improved performance for live control and create pattern screens
1. Implement charge lighting UI to device detail (#55)
1. Implement preset lighting UI in music screen (#57)

[ParadiseV1.0.25](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_29_sep_1.0.25.apk.zip)

## app-release(22/09/2026)

Implemented: #60, #59, #58, #54, #53, #52, #51, #45, #48 

[ParadiseV1.0.24](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_22_sep_1.0.24.apk.zip)
 



## app-release(18/08/2026)

1. Update minimum supported iOS version to 15
1. Battery device:
- Improve real-time battery monitoring
- Show alert dialog when battery is low
1. Add biometric authentication (Face ID / Touch ID)



[ParadiseV1.0.20](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_18_aug_1.0.20.apk.zip)
 


# Release Note
## app-release(28/07/2026)

 
1. Implement real-time pattern control when creating patterns
2. Unify playback stop handling across control screens
3. Fix strength slider display in Patterns screen
4. Fix firmware image display when creating a room
5. Fix BLE device reconnection after app restart
6. Fix multi-device mode and LED behavior on the home screen


[ParadiseV1.0.17](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_28_jul_1.0.17.apk.zip)






## app-release(14/07/2026)

1. Home control multiple devices (only LED)
2. Environment switcher and app version display (click profile -> about -> click repeatedly)
3. Implement avatar editor

[ParadiseV1.0.15](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_14_jul_1.0.15.apk.zip)
 

## app-release(07/07/2026)

1. Environment Mode
    - Brightness is now automatically controlled by the audio and is no longer user-adjustable
    - Updated lighting profiles: Profile 1 is Rainbow, Profile 2 is Color Shift (transitions between two colors), and Custom Color is dedicated to a single solid color.  
1. Display app version in home screen
1. Delete user

[ParadiseV1.0.14](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_7_jul_1.0.14.apk.zip)
 

## app-release(23/06/2026)
 
This is an app release note:
1. Environment mode:
    - Fix play when turn on microphone.
    - Remove intensity slider.
    - Change custom color.
1. Live control:
    - Remove intensity silder.
    - Add led pattern and brightness
1. Added device only on successful pairing
1. Add pattern custom in device customize


[ParadiseV1.0.8](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_23_jun.apk.zip)

## app-release(11/06/2026)(NEW UI)
1. Implemented the new UI
1. Remove the navigation bar
1. [Testing Case List Sheet](./documents/Paradise.App.xlsx)

Bugs: 
- Please check the kanban board


[ParadiseV1.0.7](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_11_jun.apk.zip)


## app-release(19/05/2026)(OLD UI)
1. Search filters: Filter rooms by name or hashtag
1. Play pattern chart
1. Fix audio control room
1. Fix max length text field


[ParadiseV1.0.6](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_19_may.apk.zip)

Note: 
- still the old UI 


## app-release(12/05/2026)(OLD UI)
1. Implemented Firmware OTA
1. Pattern Playlist changes 
1. Fix Change LED Pattern
1. Fix UI Overlap with System Navigation Bar
1. Pattern Share and Rename

Note:
- Currently, OTA is enabled with the "is_test = true" for testing, so you will always see new firmware-update
- Please upgrade to firmware 1.0.0.3 to test the LED pattern change feature


[ParadiseV1.0.5](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_12_may.apk.zip)


## app-release(28/04/2026)
1. Share and scan qr private room
1. Fix play pattern with fw version 1.0.0.3
1. Delete pattern integration
1. Device setting implementation
    * Change intensity 
    * Chaneg color
    * Control pad
1. Remove add icon on the top

[ParadiseV1.0.4](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_28_apr.apk.zip)

---

## app-release(21/04/2026)
1. Implemented tickets from #1 to #10
1. Simplify the UI
1. Add the function to check the connectivity
1. Fix the bug of running with wrong device

[ParadiseV1.0.3](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_21_apr.apk.zip)

---
## app-release(14/04/2026)
1. Create pattern
1. Fix play pattern
1. Change language
1. UI settings

[ParadiseV1.0.2](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_14_apr.apk.zip)

9 of 10 issues on the backlog will be fixed and released next week

---
## app-release(7/04/2026)
1. Room control pad
1. Room audio chat
1. Room names and hashtags
1. Guest accounts

Some features may be released next week:
- Pattern creation
- Search filters: Filter rooms by name or hashtag
- UI settings

[ParadiseV1.0.1](https://raw.githubusercontent.com/ampacsvn/app-release/refs/heads/master/App/app_release_7_apr.apk.zip)
---
## app-release(31/03/2026)
1. Create account, forgot password, verify OTP
2. Google OAuth2
3. Share room (Basic)
     * Create room
     * Join room (QR code)
     * Control device from Member App to device
4. Choose Pattern(Vibration mode)
5. BLE pairing
6. Show the Firmware and APP version
7. Edit about me

ParadiseV1.0.0
