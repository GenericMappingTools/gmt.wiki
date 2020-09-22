GMT binary packages are available from Extra Packages for Enterprise Linux (EPEL).
However, EPEL is far behind packaging a recent version.
We provide [the GMT official RPM repository](https://copr.fedorainfracloud.org/coprs/genericmappingtools/gmt)
to allow RHEL/CentOS users access the latest GMT releases in an easy way.

For RHEL/CentOS, run:

```
# install epel-release
sudo yum install epel-release

# Enable the RPM repository
## RHEL/CentOS 8 only
sudo yum config-manager --set-enabled PowerTools
sudo yum install yum-plugin-copr
sudo yum copr enable genericmappingtools/gmt

## RHEL/CentOS 7 only
sudo yum install yum-plugin-copr
sudo yum copr enable genericmappingtools/gmt

## RHEL/CentOS 6 only
sudo wget https://copr.fedorainfracloud.org/coprs/genericmappingtools/gmt/repo/epel-6/genericmappingtools-gmt-epel-6.repo -O /etc/yum.repos.d/genericmappingtools-gmt-epel-6.repo

# Install GMT
sudo yum install gmt

# Update to the latest version if available
sudo yum update gmt
```

You may also install other optional dependencies for more capabilities within GMT:

```
yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-`rpm -E %rhel`.noarch.rpm
yum install GraphicsMagick ffmpeg gdal
```

**Note**:
If you already installed the GMT packages provided by EPEL,
you have to uninstall them before installing the new GMT packages provided
by the official GMT repository. You can uninstall the older packages by:

    yum remove GMT dcw-gmt gshhg-gmt-nc4 gshhg-gmt-nc4-full gshhg-gmt-nc4-high