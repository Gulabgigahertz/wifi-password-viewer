# wifi-password-viewer
Lightweight Python CLI utility for Windows that lists saved Wi-Fi profiles via netsh and displays full profile settings and clear-text security keys for a selected network. Built using only the Python standard library with zero external dependencies, intended for educational use, network troubleshooting, and authorized profile inspection.

**How the Script Works (Step-by-Step Process)**

1. **Query Windows WLAN Profiles:** Runs the built-in Windows command `netsh wlan show profiles` silently via Python's `subprocess` module to fetch every saved wireless network stored on the PC.


2. **Filter & Extract Network Names:** Splits the raw command output line-by-line, looks for lines containing `"All User Profile"`, and strips out the actual Wi-Fi names (SSIDs) into a clean list.


3. **Display a Numbered Menu:** Loops through the list and prints each saved Wi-Fi network with an index number (`[1]`, `[2]`, etc.) so you don't have to type long or complex network names manually.


4. **Take & Validate User Input:** Waits for you to enter a number, checks that it is a valid integer within the list's range, and maps it to the corresponding Wi-Fi name.


5. **Fetch Profile & Security Details:** Executes `netsh wlan show profile "<wifi_name>" key=clear`. The `key=clear` flag instructs Windows to display the stored password in plain text rather than hiding it.


6. **Print Full Output:** Outputs the entire profile configuration—including authentication type, cipher, connection mode, and the password under **Key Content**—directly to the terminal.



---

**What It Can Do (Capabilities)**

* **Recover Forgotten Passwords:** Retrieves plain-text Wi-Fi passwords for any network your Windows machine has previously connected to and saved.


* **Audit Network Security Settings:** Shows whether saved networks use WPA2-Personal, WPA3, WEP, or Open security, along with encryption types (like CCMP/AES).
* **Inspect Connection Rules:** Displays whether a network is set to connect automatically, broadcast even if hidden, or use randomized MAC addresses.
* **Run Offline with Zero Setup:** Uses only Python's built-in `subprocess` and `sys` libraries, meaning it works immediately without installing external packages or needing an internet connection.



---

**What It Cannot Do (Limitations)**

* **Hack or Crack Nearby Wi-Fi:** It cannot discover passwords for networks you haven't connected to before; it only reads profiles already saved locally in Windows.
* **Run on Linux, macOS, or Android:** It relies strictly on Windows' `netsh` command-line tool.


* **Bypass Enterprise/802.1X Logins:** For college, corporate, or institutional networks that use username + password authentication (PEAP/EAP), `key=clear` will not reveal personal login credentials.
* **Read Restricted Profiles Without Admin Rights:** Some system-level or shared profiles require running Command Prompt/PowerShell as Administrator to reveal the `Key Content` field.
