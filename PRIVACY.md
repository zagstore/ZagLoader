# Zag Loader privacy

## Apple ID signing

Zag Loader communicates with Apple services for authentication and provisioning. Passwords and verification codes are entered through secure prompts. Saved developer sessions and signing credentials are stored locally: in the Keychain on Mac, and in your Windows account protected by Windows Data Protection on Windows. The integrated Anisette implementation does not require a public Anisette server. When you choose a supported Signing Setup handoff, the relevant setup is transferred to your selected iPhone or iPad. Apple account verification, signing limits and device requirements still apply.

## Optional usage statistics

**Mac.** On first launch, Zag Loader asks whether to share usage statistics. Nothing is shared unless you agree. You can change the setting through **Analytics Privacy…** in the application's menu.

**Windows.** In Zag Loader 1.2.1, usage statistics are on by default. There is no prompt on first launch. To turn them off, open **Settings** and clear **Share anonymous usage statistics?**. This stops future reports and deletes the queued ones. If sharing is on, the first report is sent about 30 seconds after launch.

Usage reports contain:

- a generated pseudonymous client identifier;
- the type of event (first launch, installation, IPA download or IPA installation) and an operation identifier;
- the Loader version and build, and the platform (macOS version and Mac architecture, or Windows version);
- the Store version and signing method, where they apply.

Reports are sent to Zag Store's analytics endpoint over HTTPS. They never contain Apple IDs, passwords, verification codes, hardware device identifiers or pairing files.

Turning sharing off stops future reports and removes any queued ones. Events that were already sent are not deleted. Website download counts and ordinary website requests are separate from this setting.

## More information

The [1.2.1 macOS source](https://github.com/zagstore/ZagStore/tree/f620ec3dfadf16688d05b136b3ba269d67cfe915) and [1.2.1 Windows source](https://github.com/zagstore/ZagStore/tree/e32abfcb7458aed033d9b3f2ddd243a5f652da8f) include the desktop implementation. See the [Zag Store website](https://zagstore.app/) for the wider ecosystem and [SECURITY.md](SECURITY.md) for private vulnerability reporting.
