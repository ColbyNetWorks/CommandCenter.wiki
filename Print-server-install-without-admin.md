To install printers from a print server without prompting for local admin rights, you need to configure your environment to trust the print server and manage printer driver installation permissions properly. Here’s a step-by-step approach to fix this:
⸻
1. Set the Print Server as Trusted
After Windows updates like KB5005033, Windows enforces stricter policies around printer drivers. You need to explicitly trust the print server.
Group Policy Setting: Point and Print Restrictions
1. Open Group Policy Management Console (GPMC).
2. Navigate to:
Computer Configuration > Administrative Templates > Printers > Point and Print Restrictions

3. Enable the policy and configure as follows:
• When installing drivers for a new connection: Do not show warning or elevation prompt.
• When updating drivers for an existing connection: Do not show warning or elevation prompt.
• Enter your print server FQDN in the trusted servers list (e.g., \\printserver.domain.local).
• Optionally set:
Security Prompts: Do not show warning or elevation prompt

⸻
2. Disable “Package Point and Print - Approved Servers” (Optional)
If you’re still running into issues and you trust your environment, disable or configure this:
Computer Configuration > Administrative Templates > Printers > Package Point and Print - Approved Servers
• Disable it if you’re okay with allowing any server.
• Or enable it and list your print server(s) explicitly.
⸻
3. Ensure Drivers are Packaged
Use packaged drivers on your print server. Non-packaged drivers are more likely to trigger admin prompts.
You can check this in the Print Management console:
• On your print server, open Print Management > Drivers
• If the “Packaged” column says “False,” try to use a packaged version or update the driver.
⸻
4. Use GPO to Deploy the Printer
Deploy the printer via GPO to users or computers:
• Go to:
User Configuration > Preferences > Control Panel Settings > Printers

• Add a new Shared Printer.
• Use the UNC path: \\printserver\printername
• Set to “Update” or “Create”.
• No admin rights should be needed if trusted server + driver are properly