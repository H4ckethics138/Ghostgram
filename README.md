# Ghostgram Telegram OSINT Tool

This tool connects to your Telegram account using the API ID and API hash and retrieves all messages of the target user from the groups you are in, saving them to a TXT file and additionally storing them in a database.

When logging in, you need to access your Telegram account via (https://my.telegram.org/auth) and generate an API ID and API hash.

Additionally, if the target group is publicly accessible, various details such as ID, username, name, number, etc., can be collected.

Useful Note: You can add the account linked to this tool to hundreds of groups and collect the target’s messages from all those groups.

<img width="1364" height="767" alt="image" src="https://github.com/user-attachments/assets/369b9f5c-8dd4-4235-afe1-0b05310c3985" />

# Features
- All groups the target user is in and all messages they have sent in those groups are collected.  
- Statistics on how many messages the target has sent in each group are gathered (this allows you to see which group they are most active in).  
- All members of the target group (in ID, name, username, and number format) are collected and saved to a TXT file.  
- All media from the target group is downloaded.

- # Installation
- ### Setup
1. Obtain API credentials from [my.telegram.org](https://my.telegram.org):
   - Login and navigate to "API development tools."
   - Create a new app and note the `API ID` and `API Hash`.
2. Clone this repository:
   ```bash
   git clone https://github.com/silverxpymaster/silvertgosint.git
   ```
3. Navigate into the project folder:
   ```bash
   cd silvertgosint
   ```
4. Download the required libraries
   ```bash
   pip install -r requirements.txt
   ```
4. Run the tool:
   ```bash
   python silvertgosint.py
   ```
## YouTube Tutorial
[![Video Title]()

Click photo and watch youtube tutorial :)

## Notes
- This tool requires authentication with Telegram using a phone number and an active session.
- The SQLite database stores collected messages for further analysis.

## Author
**Hackethics138**  
[YouTube Channel](https://www.youtube.com/@H4ckEthics138)  
[Telegram Channel](https://t.me/OfficialHackethics138)

---
**Disclaimer:** This tool is for educational and research purposes only. Use it responsibly and ensure compliance with Telegram's terms of service.
