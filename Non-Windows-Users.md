# macOS and Linux

RMS builds for **macOS** and **Linux** are available and linked from the nicFW release posts.

Because the RMS is developed on Windows, packaging non-Windows releases with the correct file permissions and operating-system–specific flags is more complex. As a result, Linux and macOS releases are provided primarily as **`.zip` archives** containing the required binaries and libraries. After extracting these files, users must manually set the appropriate execution permissions.

This process is usually familiar to Linux users but can be less intuitive for macOS users. For this reason, macOS releases are also provided in a standard **App Bundle** format alongside the `.zip` files. However, Mac users must still deal with quarantining and third party app permissions. I do not have the resources to buy a Mac, let alone the ridiculously priced app signing certificates so Mac users are going to need to live with it.

---

## Regarding macOS specifically

At present, the **ARM64 (Apple Silicon)** builds of the RMS for macOS are **not functional**. Users should instead use the **x64** version, which works correctly under Rosetta. ARM64 builds continue to be compiled and released in the hope that the issue can be identified, either by an experienced user or through future fixes in **Avalonia**, the application framework used by the RMS.

For reasons that are still under investigation, macOS versions of the RMS currently operate **only at 38,400 baud**. Higher selectable baud rates are not functional on macOS at this time.

I can't afford to drop £1,000+ on a new ARM based Mac for just testing the RMS, because I CERTAINLY wouldn't use it for anything else. To be quite frank I HATE everything to do with Apple, the company, its products, everything. That's not hyperbole either, those are my genuine feelings. So I'm afraid any kind of macOS specific problems I'm unable to help with. 


