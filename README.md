# Cisco 7900 & 8800 Series Phones on FreePBX

A step-by-step guide to registering Cisco 7900 and 8800 series IP phones (and Cisco ATAs) with [FreePBX](https://www.freepbx.org/).

![Fleet of 7900 series phones](images/fleet.png)
![Fleet of 8800 series phones](images/fleet8800.png)

> [!NOTE]
> Tested on the **7942, 7970, 7975, 7821 and 8851**.

---

## Contents

**Basic setup**
1. [Reset your phone](#1-reset-your-phone)
2. [Set up a TFTP server for the firmware upgrade](#2-set-up-a-tftp-server-for-the-firmware-upgrade)
3. [Upgrade the phone firmware](#3-upgrade-the-phone-firmware)
4. [Set up a TFTP server on FreePBX](#4-set-up-a-tftp-server-on-freepbx)
5. [Provision the phone](#5-provision-the-phone)

**Troubleshooting & tuning**

6. [Enable TCP transport](#6-enable-tcp-transport-if-the-phone-does-not-register)
7. [Allow SIP guests](#7-allow-sip-guests-if-the-phone-does-not-register)
8. [Enable the G.722 codec (HD voice)](#8-enable-the-g722-codec-hd-voice)

**Extras**

9. [Custom backgrounds](#9-custom-backgrounds)
10. [Custom ringtones](#10-custom-ringtones)
11. [Cisco 8800 series phones](#11-cisco-8800-series-phones)
12. [Phonebook](#12-phonebook)
13. [Cisco ATA190 and other ATAs](#13-cisco-ata190-and-other-ata-adapters)

---

## Before You Start: Get the SIP Firmware

Cisco has removed the 7900 series firmware downloads. Search online for files named like this:

```
cmterm-7945_7965-sip.9-4-2-1SR3-1.zip
```

Here's [a site that hosts them](https://www.firewall.cx/downloads/cisco-ip-phones-voip-devices-firmware-software.html?limit=20&limitstart=20).

---

## 1. Reset Your Phone

1. Unplug the power — either the PoE (48 V DC) Ethernet cable or the power adapter.
2. Plug it back in while holding the `#` key. Keep holding until the line buttons flash.
3. While they flash, press `123456789*0#`.

## 2. Set Up a TFTP Server for the Firmware Upgrade

1. Install [Tftpd64](https://pjo2.github.io/tftpd64/) on a Windows machine.
2. Configure your Ethernet adapter like this:

   ![IPv4 settings](images/ipv4settings.png)

3. Open Tftpd64 and adjust its settings like this:

   ![Tftpd64 settings](images/tftpd64settings.png)

4. Set **Current Directory** to the folder containing the firmware files:

   ![Firmware folder contents](images/folder_contents.png)

## 3. Upgrade the Phone Firmware

1. Connect the phone to a PoE switch (or a non-PoE switch with a power injector).

   > [!WARNING]
   > Don't connect the phone directly to the PC — 7900 series phones have known issues with auto MDI-X.

2. Power on the phone. It will show the **Upgrading** screen.
3. Wait for it to get an IP address and start downloading files from the TFTP server. You can watch progress in Tftpd64.
4. When the download finishes, the phone reboots automatically.

## 4. Set Up a TFTP Server on FreePBX

> [!TIP]
> On **7800/8800 series** phones, and **7900 series** phones on firmware **9-4-X or newer**, you can host the files on an **HTTP server on port 6970** instead of TFTP. Just enter the HTTP server's address in the phone's TFTP settings.

1. Install the TFTP server (Debian 12):

   ```sh
   sudo apt install tftpd-hpa
   ```

   > `tftpd-hpa` is often already installed with FreePBX.

2. Configure it by editing `/etc/default/tftpd-hpa`:

   ![TFTP configuration](images/tftpsettings.png)

3. Restart the TFTP server:

   ```sh
   sudo systemctl restart tftpd-hpa.service
   ```

## 5. Provision the Phone

1. Upload the config file (`SEP[MAC_ADDRESS].cnf.xml`) to the TFTP directory — usually `/tftpboot` or `/srv/tftp`.

   Some phones are picky about config files, so if one doesn't work, try the other:

   | Config | Download |
   |--------|----------|
   | 2012 version | [SEP(mac_address)_2012.cnf.xml](files/SEP(mac_address)_2012.cnf.xml) |
   | 2014 version | [SEP(mac_address)_2014.cnf.xml](files/SEP(mac_address)_2014.cnf.xml) |

2. Upload [dialplan.xml](files/dialplan.xml) to the same directory.
3. On the phone:
   1. Press the **Checkmark** button → **Network Configuration** → **IPv4 Configuration** → **Alternate TFTP**.
   2. Press `**#` to unlock the settings.
   3. Select **Yes** to enable Alternate TFTP.
   4. Scroll to **TFTP Server 1** and enter the IP of your TFTP/HTTP server.
4. Restart the phone. It should provision automatically.

> [!IMPORTANT]
> Whenever you change `SEP[MAC_ADDRESS].cnf.xml` (e.g. adding lines), **reboot the phone**. Otherwise it keeps using the old config.

---

## 6. Enable TCP Transport (If the Phone Does Not Register)

1. In the FreePBX admin panel, go to **Settings** → **Asterisk SIP Settings** → **SIP Settings [chan_pjsip]**.
2. Set the transport options like this:

   ![Transport settings](images/transport.png)

3. Click **Submit**, then **Apply Config**.
4. Restart FreePBX and the phone.

## 7. Allow SIP Guests (If the Phone Does Not Register)

Some users (including me) have had phones that still wouldn't register. If that happens:

1. Log in to FreePBX.
2. Go to **Settings** → **Asterisk SIP Settings**.
3. Set **Allow SIP Guests** to **Yes**.

   ![Allow SIP Guests](images/allow_sip.png)

## 8. Enable the G.722 Codec (HD Voice)

The provided configs support HD voice (G.722). To use it:

1. Log in to FreePBX.
2. Go to **Settings** → **Asterisk SIP Settings**.
3. Scroll down to **Codecs**.
4. Enable **g722** and move it to the top of the list.
5. Click **Submit**, then **Apply Config**.
6. For good measure, restart the FreePBX server and the phones.

---

## 9. Custom Backgrounds

You can add custom backgrounds by creating a `Desktops` folder in the TFTP directory (the same place as `SEP[MAC_ADDRESS].cnf.xml` and `dialplan.xml`).

| Phone model | Full image | Thumbnail (25%) | Colour depth | Folder |
|---|---|---|---|---|
| **7941 / 7961 / 7942 / 7962** | 320×196 | 80×53 | 4-bit | `/Desktops/320x196x4` |
| **7945 / 7965** | 320×212 | 80×53 | 16-bit | `/Desktops/320x212x16` |
| **7970 / 7971** | 320×212 | 80×53 | 12-bit | `/Desktops/320x212x12` |
| **7975** | 320×216 | 80×53 | 16-bit | `/Desktops/320x216x16` |
| **8821** | 240×320 | 117×117 | 24-bit | `/Desktops/240x320x24` |
| **8841 / 8845 / 8851 / 8861 / 8865** | 800×480 | 139×109 | 24-bit | `/Desktops/800x480x24` |
| **8941 / 8945** | 640×480 | 123×111 | 24-bit | `/Desktops/640x480x24` |
| **8961 / 9951 / 9971** | 640×480 | 123×111 | 24-bit | `/Desktops/640x480x24` |

Images must be **PNG**.

1. Create the folder for your model, for example:

   ```
   /tftpboot/Desktops/320x196x4/     # 7942
   /tftpboot/Desktops/320x216x16/    # 7975
   ```

2. Put your images in that folder. They must match your model's resolution and colour depth from the table — e.g. for a 7942: 320×196, 4-bit colour or monochrome.
3. Add a `List.xml` file in the same folder listing the available backgrounds:

   ```xml
   <CiscoIPPhoneImageList>
     <ImageItem Image="TFTP:Desktops/320x196x4/ubuntu-tn.png"
                URL="TFTP:Desktops/320x196x4/ubuntu.png"/>
     <ImageItem Image="TFTP:Desktops/320x196x4/tux-tn.png"
                URL="TFTP:Desktops/320x196x4/tux.png"/>
   </CiscoIPPhoneImageList>
   ```

4. Restart the phone, then pick the new background in its settings.

---

## 10. Custom Ringtones

I've included a set of custom ringtones in the [files](files/) folder. Put the ringtone files and the matching list file in the **TFTP root**:

| Series | List file | Supported formats |
|---|---|---|
| **7900** | [ringlist.xml](files/ringlist.xml) | `.raw` |
| **8800** | [Ringlist-wb.xml](files/Ringlist-wb.xml) | `.raw` and `.rwb` (wideband) |

> [!NOTE]
> `.rwb` wideband ringtones are **8800 series only** — they won't work on 7900 series phones.

### Make your own

**Standard ringtone (`.raw`) — 7900 and 8800 series**

1. Get [Audacity](https://www.audacityteam.org/).
2. Import your audio and trim it to about 30 seconds.
3. Click **File** → **Export Audio…** and use these settings:

   ![Export settings for 7900](images/export-7900.png)

4. Put the file in the TFTP root.
5. Add an entry to [ringlist.xml](files/ringlist.xml) and/or [Ringlist-wb.xml](files/Ringlist-wb.xml):

   ```xml
   <Ring>
     <DisplayName>Ringtone</DisplayName>
     <FileName>ringtone.raw</FileName>
   </Ring>
   ```

**Wideband ringtone (`.rwb`) — 8800 series only**

1. Get [Audacity](https://www.audacityteam.org/).
2. Import your audio and trim it to about 30 seconds.
3. Click **File** → **Export Audio…** and use these settings:

   ![Export settings for 8800](images/export-8800.png)

4. Change the file extension from `.raw` to `.rwb`.
5. Put the file in the TFTP root.
6. Add an entry to [Ringlist-wb.xml](files/Ringlist-wb.xml):

   ```xml
   <Ring>
     <DisplayName>Ringtone</DisplayName>
     <FileName>ringtone.rwb</FileName>
   </Ring>
   ```

---

## 11. Cisco 8800 Series Phones

Setup is mostly the same as the 7900 series, with one extra step. Put these two files in the TFTP root:

- [ITLFile.tlv](files/ITLFile.tlv) — courtesy of [Ryan Kim](https://github.com/csptechnologies)
- [softkeys.xml](files/softkeys.xml)

Having trouble with an 8800? Open a [GitHub issue](https://github.com/buba0/Cisco-7900-and-8800-series-freepbx-setup/issues).

---

## 12. Phonebook

While tinkering, I accidentally built a simple phonebook. It's in the [phonebook](phonebook/) folder: a set of PHP files that read contacts from a database and return them in Cisco phone format. The main entry point is `index.php`.

1. Copy the files to `/var/www/html/webapp`.
2. Create the database and table:

   ```sql
   CREATE DATABASE phonebook;
   USE phonebook;
   CREATE TABLE employees (
     id    INT AUTO_INCREMENT PRIMARY KEY,
     name  VARCHAR(100) NOT NULL,
     phone VARCHAR(20)  NOT NULL
   );
   ```

3. Create a user that can access it:

   ```sql
   CREATE USER 'user'@'%' IDENTIFIED BY 'password';
   GRANT ALL PRIVILEGES ON phonebook.* TO 'user'@'%';
   ```

4. Put those database credentials in [config.php](phonebook/config.php).

   > [!IMPORTANT]
   > The service won't work until you update the credentials in `config.php`.

5. In the [phone config](files/SEP(mac_address)_2014.cnf.xml), find:

   ```xml
   <servicesURL></servicesURL>
   ```

   and change it to:

   ```xml
   <servicesURL>http://freepbx_ip_address/webapp/index.php</servicesURL>
   ```

6. Press the **globe** button on the phone — the service will list your contacts.

**Managing contacts:** go to `http://freepbx_ip_address/webapp/contacts.php`.

**Paging:** in [index.php](phonebook/index.php), `$limit = X` sets how many contacts appear per page. If you have more contacts than that, **Next** and **Previous** softkeys appear.

---

## 13. Cisco ATA190 and Other ATA Adapters

The ATA190 uses a config file almost identical to the IP phones', but with different file names:

| Line | File name |
|---|---|
| Line 1 | `ATA[MAC_ADDRESS].cnf.xml` |
| Line 2 | `ATA[last 10 characters of MAC]01.cnf.xml` |

**Example:** for MAC address `DE:AD:BE:EF:CA:FE`, the ATA looks for:

- `ATADEADBEEFCAFE.cnf.xml`
- `ATAADBEEFCAFE01.cnf.xml`

See the [example ATA config](files/ATA(mac_address).cnf.xml).

The only real difference is a ringtone section inside `<vendorConfig>`, which sets the ring frequency and voltage:

```xml
<ringtonespecs>
  <ringtoneSpec index="1">0</ringtoneSpec>
  <ringtoneSpec index="2">20</ringtoneSpec>
  <ringtoneSpec index="3">85</ringtoneSpec>
</ringtonespecs>
```

> [!WARNING]
> These are the default values. This section **must** be in the config file, or the ATA won't start.

---

## Contact

Questions? Email [jakub.bednarczyk@mail.buba.net.pl](mailto:jakub.bednarczyk@mail.buba.net.pl) or open a [GitHub issue](https://github.com/buba0/Cisco-7900-and-8800-series-freepbx-setup/issues).

&copy; 2025 [buba.net.pl](https://buba.net.pl)

## Star History

<a href="https://www.star-history.com/#buba0/Cisco-7900-series-freepbx-setup&type=date&legend=bottom-right">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=buba0/Cisco-7900-series-freepbx-setup&type=date&theme=dark&legend=bottom-right" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=buba0/Cisco-7900-series-freepbx-setup&type=date&legend=bottom-right" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=buba0/Cisco-7900-series-freepbx-setup&type=date&legend=bottom-right" />
 </picture>
</a>
