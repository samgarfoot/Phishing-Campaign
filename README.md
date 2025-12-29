# Phishing-Campaign

### Disclaimer

This phishing exercise was conducted solely on my own devices and accounts for educational and testing purposes. If you choose to replicate this project, ensure that you only target systems, accounts, or users for which you have explicit permission. Conducting phishing campaigns without authorisation can cause legal complications and you could be subjected to criminal charges.

## Objective

The primary aim of this project was to create a controlled demonstration that raises awareness of how easily attackers can exploit link-based phishing techniques to obtain social media credentials, leading to unauthorized access and control of user accounts.

### Skills Learned

- Awareness of common attacker goals in phishing campaigns (credential harvesting, redirection, tracking)
- Ethical simulation of adversary techniques in controlled environments
- Knowledge of how malicious links are disguised to appear legitimate
- Identifying weaknesses in user behavior that attackers exploit
- Translating attacker methods into defensive recommendations

### Tools Used

- [Kali Linux](https://www.kali.org/get-kali/#kali-platforms), the secure OS environment the simulation was ran on.
- [Zphisher](https://github.com/htr-tech/zphisher.git), the software that the phishing campaign was ran from.

## Steps

<img width="785" height="609" alt="ref1" src="https://github.com/user-attachments/assets/1426538a-6bf8-4b2b-8960-025a5ac3b434" />

### Reference 1
This image shows the Zphisher tool after it has been launched (to start, run "bash zphisher.sh"), displaying the main interface and available templates. The menu presents a range of social media platforms that attackers commonly impersonate. For this controlled demonstration, I selected Facebook to illustrate how familiar platforms are often targeted due to user trust and widespread usage.
##
<br>
<img width="663" height="552" alt="ref2" src="https://github.com/user-attachments/assets/b079b7ac-2e7f-4cdd-a9de-4a4b9be470d9" />

### Reference 2
After selecting the target platform, the tool presents multiple phishing page variants. Each option uses a different pretext designed to entice users into interacting with the page. This highlights how attackers tailor messaging to increase the likelihood of user engagement, depending on the platform and perceived motivation. For example on the Instagram campaign, it has an option for the victim to claim fake followers by inputting their details.
##
<br>
<img width="661" height="556" alt="ref3" src="https://github.com/user-attachments/assets/07b24877-c46a-48b9-bac8-2a5125c77921" />

### Reference 3
At this stage, the tool presents three delivery options. Below is a brief overview of each option and its purpose within the demonstration:

Localhost – This option allows the page to be tested locally before any external exposure. It is useful for reviewing how closely the page resembles the legitimate site and assessing the potential effectiveness of the lure. This option is limited to local testing and cannot be accessed over the internet.

Cloudflared – This option was used for this demonstration, as it generates a publicly accessible link that redirects to a live instance of the simulated login page. It demonstrates how attackers can easily expose phishing pages to external users.

LocalXpose – This option also provides an externally accessible link; however, it requires the creation of a LocalXpose account, and the generated link is only active for a limited time (approximately 15 minutes).
##
<br>
<img width="698" height="559" alt="ref4" src="https://github.com/user-attachments/assets/1d8ae094-9f0f-4662-b5ff-a28950069f3a" />

### Reference 4
The tool then prompts for optional network configuration settings, such as port customization. While this feature allows flexibility in how traffic is handled, default settings were used for this demonstration to keep the focus on user awareness rather than advanced configuration.
##
<br>
<img width="668" height="552" alt="ref5" src="https://github.com/user-attachments/assets/5cd2f291-e931-49a5-bd19-1021085c91fb" />

### Reference 5
Once configuration is complete, the tool generates a secure (HTTPS) link to the demonstration phishing page. While the link may appear suspicious to more security-aware users, this stage highlights how attackers often further disguise URLs to make them appear more legitimate. For ethical and educational reasons, no additional link manipulation was performed in this project.
##
<br>
<img width="660" height="1434" alt="IMG_8104" src="https://github.com/user-attachments/assets/516a64da-7fff-4ca7-9062-b0437b909ff1" />

### Reference 6
This screenshot was taken from the “victim” device, which in this case was my own IPhone. The page closely resembles a legitimate Facebook login screen, demonstrating how convincing phishing pages can be at first glance. Minor inconsistencies in the URL provide the only visible indicator that the page is not genuine, reinforcing the importance of careful inspection.
##
<br>

![IMG_8110](https://github.com/user-attachments/assets/5699d641-36ab-446a-9612-33787a29e1eb)

### Reference 7
Returning to the attacker’s interface, the tool registers interaction with the phishing link and displays connection metadata. Sensitive information, such as IP address details, has been redacted. This demonstrates how attackers can collect background information as soon as a link is accessed.
##
<br>
<img width="669" height="555" alt="Screenshot 2025-12-29 at 16 37 17" src="https://github.com/user-attachments/assets/7bb3f9c4-f0f9-4775-91ce-828fe1ce014e" />

### Reference 8
When credentials are entered into the fake login page, they are captured by the tool. This illustrates the core risk of phishing attacks: unauthorized access to accounts. If a victim does not have additional security measures in place such as multi-factor authentication (MFA) enabled, attackers may be able to fully compromise and take control of the account.
##
<br>
<img width="660" height="1434" alt="IMG_8106" src="https://github.com/user-attachments/assets/53583d44-261e-444e-871b-94166bf4683d" /> 
<br><br>
<img width="660" height="1434" alt="IMG_8107" src="https://github.com/user-attachments/assets/b9d59cc3-ca76-4ffa-885f-1daa2fa22307" />

### Reference 9 & 10
These final screenshots show the victim’s device being redirected to the legitimate Facebook login page after credentials are submitted. This technique is used to reduce suspicion, making the interaction appear as though the page simply refreshed or encountered a minor error. From the victim’s perspective, the event may go unnoticed, while the attacker has already obtained the credentials and potentially attempting to access their account.

