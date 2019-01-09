# Checkout the right branch:
## stretch_wlanthermo for default image:
`git clone -b stretch_wlanthermo https://github.com/WLANThermo/pi-gen.git`

## stretch_wlanthermo_dev for development version:
`git clone -b stretch_wlanthermo_dev https://github.com/WLANThermo/pi-gen.git`

## stretch_wlanthermo_local for local provided package file:
`git clone -b stretch_wlanthermo_local https://github.com/WLANThermo/pi-gen.git`

# Copy package (only for stretch_wlanthermo_local)
Copy package file wlanthermo-*.deb to stage3/02-install-package/files/

# Create config file
Change image name and apt cache as needed
```
IMG_NAME=wlanthermo
APT_PROXY=http://192.168.10.2:3142
```
# Start image build
`./build-docker`


## Building a custom image

finished image is in `deploy/image_XXXX-XX-XX-wlanthermo.xz.xz`