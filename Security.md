> Those permissions are fine for installation. After installation make sure you set permissions on the config files ("config.php" and "admin/config.php") to 444 to make them read only. Permissions on other files/folders should be OK.
>
> Now that installation is complete, the "install" folder is no longer required. You should delete the “install” folder in the Remote Site section of Filezilla for security reasons. You now have the option to browse the frontend of your shop or choose to log into the administration side.

> If 755 doesn't work, then try 777. But that is only for the INSTALL. Once OpenCart is installed, you can change the config files to either 644 or 444. The other folders can be 755. That's typical permissions for folders on cPanel.

- [Basic Security Practices](http://docs.opencart.com/administration/security/)
- [Opencart 後端登入防護外掛](http://freedom.funny.net.tw/node/23) **Note: manual patch**