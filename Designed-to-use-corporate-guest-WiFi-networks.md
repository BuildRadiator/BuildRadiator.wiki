The buildradiator.org service is designed to hold build results in the public internet (securely[1]) and make them available to screens in a company's guest WiFi. Here is a simpified view of TCP/IP landscape and allows access routes (no line means a firewall of sorts).

Devices in the guest Wifi can't "see" the corporate CI infrastructure:

![](https://cloud.githubusercontent.com/assets/82182/26564004/891484d4-44a9-11e7-91a0-2c26b4cef1f8.png)

The idea is that hardware logged into the guest WiFi is not going to have a corporate user ID, nor have to follow corporate standards for screen-savers.  Guest Wifi nodes cannot typically see anything else from the corporate infrastructure. They can only see the public internet (ignore the potential of VPNs).

As the Continuous Integration infrastructure can also see the internet (although some companies will whitelist addresses there too), there is now the potential for buildradiator.org to hold the build results in summary form.

[1] Securely: read about that claim [here](Security).