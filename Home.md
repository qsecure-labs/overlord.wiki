<p align="center">
  <img src="https://github.com/qsecure-labs/overlord/blob/master/logo.png" width=30%>
</p>

Overlord provides a python-based console CLI which is used to build Red Teaming infrastructure in an automated way. The user has to provide inputs by using the tool’s modules (e.g. C2, Email Server, HTTP web delivery server, Phishing server, ansible etc.) and the full infra / modules and scripts will be generated automatically on a cloud provider of choice. Currently supports AWS and Digital Ocean. The tool is still under development and it was inspired and uses the Red-Baron Terraform implementation found on Github.

A demo infrastructure was set up in our blog post https://blog.qsecure.com.cy/posts/overlord/.

It was tested on Kali Linux and Ubuntu and Ubuntu WSL2 but it should work on all Linux x64 systems.

# Overview
* [Home](https://github.com/qsecure-labs/overlord/wiki)
# Installation and Configuration
* [Installation](https://github.com/qsecure-labs/overlord/wiki/Installation)
* [Documentation](https://github.com/qsecure-labs/overlord/wiki/Documentation)
   * [Advanced Configuration](https://github.com/qsecure-labs/overlord/wiki/Advanced-Configuration)
# Modules 
   * [c2](https://github.com/qsecure-labs/overlord/wiki/Command-&-Control-(C2))
   * [dns_records](https://github.com/qsecure-labs/overlord/wiki/DNS-records)
   * [gophish](https://github.com/qsecure-labs/overlord/wiki/gophish)
   * [letsencrypt](https://github.com/qsecure-labs/overlord/wiki/letsencrypt)
   * [mail](https://github.com/qsecure-labs/overlord/wiki/mail)
   * [redirector](https://github.com/qsecure-labs/overlord/wiki/redirector)
   * [webserver](https://github.com/qsecure-labs/overlord/wiki/webserver)
   * [goddady](https://github.com/qsecure-labs/overlord/wiki/godaddy)
   * [ansible](https://github.com/qsecure-labs/overlord/wiki/ansible)

# Disclaimer
Overlord comes without warranty and is meant to be used by penetration testers during approved red teaming assessments and/or social engineering assessments. Overlord's developers and QSecure decline all responsibility in case the tool is used for malicious purposes or in any illegal context.