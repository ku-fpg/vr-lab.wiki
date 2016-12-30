From https://www.reddit.com/r/WebVR/comments/3mt8t2/using_webvr_with_the_gear_vr_headset/ by brianpeiris

I kludged this together from a Gear VR hack for Google Cardboard and a hint about low-persistence from /u/articulite. It's a laborious process, so obviously not suitable for users, but good to know if you happen to have a Gear VR.

## Install requirements and setup

- Install SideloadVR from the Play Store and follow its setup instructions.
- Install the Test App from the SideloadVR market
    - This is the least painful way to sign an APK with your Oculus ID signature and convince Gear VR that you're a developer. You can do this manually if you don't want to trust SideloadVR (but I don't think there's any cause for concern).
- Go to Settings -> Applications -> Application Manager
- Select "Gear VR Service" in from the list
- Select "Manage Storage"
- Touch "VR Service Version" six times
- A message should appear saying "You are a developer!"
- Install Package Disabler Pro from the Play Store. (There might be a free equivalent, I haven't looked).

## Enable low-persistence

- Go to Settings -> Applications -> Application Manager
- Select "Gear VR Service" in from the list
- Select "Manage Storage"
- Enable "Developer Mode". This immediately enables low persistence.
- (Enable the Gear VR Service icon in the launcher while we're at it. Makes it's easier to reach the settings later)

## Disable Oculus Home

- Launch the Package Disabler app and find the Gear VR Service (you can enter "vrsvc" into the search)
- Check the checkbox to disable the Gear VR Service. This prevents Oculus Home from launching when you insert the phone into the headset.

Now you should be able to use Firefox or Chrome in fullscreen while your phone is in the Gear VR headset. I recommend Chrome Dev for now, since it's less laggy and less buggy thanks to the Cardboard API (don't forget to enable WebVR in chrome://flags). Of course this doesn't give you Asynchronous Timewarp or ultra-low-latency sensor data but it's worth trying if you have a Gear VR.

Remember to re-enable the Gear VR Service in Package Disabler, so that you can continue using Oculus Home normally.