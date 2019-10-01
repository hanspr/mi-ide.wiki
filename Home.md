# Welcome to mi-ide reference manual

There are two sources of information in this Wiki to help you with mi-ide.

* Links to videos with tutorials
* Reference to more detailed and specific information.

## Table of contents

- [Introduction video](https://youtu.be/grHzfIvC6_I) (22 minutes)
- [Options](options)
- [Default keys](defaultkeys)
- [Cloud Copy/Paste](#cloud-copy-paste)

If you are looking for customizations and plugin development information, refer to [mi-ide Resources Wiki pages](https://github.com/hanspr/mi-sources/wiki)

## Cloud Copy Paste

If you find this project useful and decide to support it, you will receive in exchange a lifetime Cloud Key to activate Cloud Services.

|Kind      | Amount  | Button |
|----------|--------:|--------|
|Just Support, not interested in a Cloud Key | 5 USD | [![mi-ide-20](https://img.shields.io/badge/Just%20Support-PayPal-green)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=YDQ2HBASRXTCE)|
|Support & Cloud Key | 20 USD | [![mi-ide-20](https://img.shields.io/badge/Support%20%26%20Cloud%20Key-PayPal-green)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=K43LR98FUSSNG)|
|Cloud Key & More Support | 50 USD | [![mi-ide-20](https://img.shields.io/badge/Cloud%20Key%20%26%20More-PayPal-green)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=SAPEG25ZKA67N)|
|**Please wait after de payment to be redirected and receive your key** ||||

If you have an active Cloud Key, you can have Copy Paste, between servers directly into the editor with the use of the keys: Alt-c, Alt-x, Alt-v

- **Internal Copy Paste between your editors running in different servers**, no more : shift click dragging
    - Avoid the problem of copying extra characters, numbers from the ruler
    - Copying partial text on very long lines. Or having to split them with new lines to be able to copy the hole line in one select.
    - Multiple selects if the area to copy is across many rows
    - Rebuild and reformat everything on the destination
- **Transfer any code file** that is opened in the current Window to different server running mi-ide
    - If you need a quick way to transfer code from one point to another just click to upload, click on the other server to download.
- **Save and retrieve your settings** from any server. To sync all your : settings, plugins, hacks, colors, bindings, etc.
- All your information is **completely confidential and secure**.
    - Check the code at : ["github.com/hanspr/clipboard"](github.com/hanspr/clipboard)
    - It is very easy to read and follow
- **How does it work?**
    - All connections are over https
    - You set up 3 values in the editor
        - The key assigned to you
        - A password that you select
        - A passphrase that you select
    - The key and password gives you access to your clipboard, settings, and files.
        - The key and password are transmitted to the server on every transaction to validate the access to your account
    - The passphrase:
        - Is never sent to the server
    - On Copy, Upload File or Settings
        - mi-ide encrypts your clip, file or settings using your passphrase
        - The application, sends your key and password only
        - Transfers the data to the server
        - The server stores your encrypted : clipboard, file or settings
    - On Paste, File Download or Settings
        - The application, sends your key and password only
        - It receives the data : clipboard, file or settings
        - Decrypts the data using your passphrase
            - Inserts the clipboard in your current buffer, or
            - Opens the file in a new tab, or
            - Installs your settings
- **Any new features that could come in the future**
-  **Request** to implement new ideas based on this Cloud model that could be beneficial for every one.
- **Limitations**
  - The service requires the Internet to provide this service
    - If a firewall in your network blocks: access to the Internet, port 443 or the subdomain api.mi-ide.com, the functionality will be lost.
  - Keys are not sharable, no hard checks implemented now, hope never have to.
  - Lifetime access is a huge compromise, it is on my will to do so, please use the service responsibly: No robots, do not use for other purposes than the helping your self coding.
  - If any abuse is detected the service for that **key** will be suspended
  - If you have a business and you want to have the server in your internal network [contact me](https://github.com/hanspr).
