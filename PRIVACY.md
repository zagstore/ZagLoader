# Zag Loader privacy

## Apple ID signing

Zag Loader communicates with Apple services for authentication and provisioning. Passwords and verification codes are entered through secure prompts. Saved developer sessions and signing credentials are stored locally: in the Keychain on Mac, and in your Windows account protected by Windows Data Protection on Windows. The integrated Anisette implementation does not require a public Anisette server. When you choose a supported Signing Setup handoff, the relevant setup is transferred to your selected iPhone or iPad. Apple account verification, signing limits and device requirements still apply.

## Optional usage statistics

**Mac.** On first launch, Zag Loader asks whether to share usage statistics. Nothing is shared unless you agree. You can change the setting through **Analytics Privacy…** in the application's menu.

**Windows.** On first launch, Zag Loader asks the same question, with **Share Statistics** and **Don't Share** as equal choices. Nothing is recorded, queued or sent until you choose **Share Statistics**. If you close the question without choosing, you're asked again next time. You can change your choice at any time in **Settings** under **Share anonymous usage statistics?**.

Usage reports contain:

- a generated pseudonymous client identifier;
- the type of event (first launch, installation, IPA download or IPA installation) and an operation identifier;
- the Loader version and build, and the platform (macOS version and Mac architecture, or Windows version);
- the Store version and signing method, where they apply.

Reports are sent to Zag Store's analytics endpoint over HTTPS. They never contain Apple IDs, passwords, verification codes, hardware device identifiers or pairing files.

Turning sharing off stops future reports and removes any queued ones. Events that were already sent are not deleted. Checking for updates works the same whatever you choose.

## Download and update counts

The Zag Loader website counts downloads of each package (for example the Intel or Apple Silicon DMG, or the Windows installer or portable ZIP) and each version. It also counts how often an automatic update archive is downloaded, by package and version. These counts are kept on the server, are not linked to a client identifier and do not depend on the usage-statistics setting. Update download counts store only the date, package and version, not your IP address.

## More information

The [1.2.1 macOS source](https://github.com/zagstore/ZagStore/tree/d4e76a77820c1398f5b5b8c0ee3383190f5848b6) and [1.2.1 Windows source](https://github.com/zagstore/ZagStore/tree/ccff0391ccde611f2bda008e1ea004a713a5c49b) include the desktop implementation. See the [Zag Store website](https://zagstore.app/) for the wider ecosystem and [SECURITY.md](SECURITY.md) for private vulnerability reporting.
