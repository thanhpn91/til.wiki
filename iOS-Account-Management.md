### What is Provisioning Profile?  <br />

The provisioning profile is connection between devices and the app that allows app to install on listed devices. Provisioning profile includes signing certificates, device identifiers and a bundle ID. You have to download a provisioning profile first to allowing an app to install on devices.

### Each Development Provisioning Profile will contains:  <br />


![](https://github.com/thanhpn91/til/blob/master/Resources/pp.png)


- Certificates: represents the digital certificates you use to sign your iOS app for development and distribution.

- Device lists: a list of devices that app can run on

- AppID: a two-part string used to identify one or more apps from a single development team. 

### List of provisioning profile  <br />

![](https://github.com/thanhpn91/til/blob/master/Resources/create_pp.png)

Differences between Individual vs Enterprise Account?

References: 
https://developer.apple.com/documentation/appstoreconnectapi/profiles
https://abhimuralidharan.medium.com/what-is-a-provisioning-profile-in-ios-77987a7c54c2