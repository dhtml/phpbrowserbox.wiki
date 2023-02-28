## Install Visual Studio Redistributable

If you dont have the redistributable installed on a PC. PHP will keep throwing an internal error as seen below, and will cause a crash of PHPBrowserbox.

See the [Troubleshooting Guide](Troubleshooting)

```
php -v
PHP Warning: 'vcruntime140.dll' 14.0 is not compatible with this PHP build linked with 14.16 in Unknown on line 0
```

To ensure that the PHP dependency works well. You need to have VC_redist.x64.exe.

## Where to Find The Redistributable

1. You can find it on [Microsoft Website](https://visualstudio.microsoft.com/downloads/)
2. It is also packaged with PHPBrowserBox inside phpbrowserbox/app/dist. Install the one compatible with your PC. You can check the [Folder Structure](Folder-Structure) to see the location.
