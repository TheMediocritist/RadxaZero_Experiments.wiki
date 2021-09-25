@spikerguy says:

https://gitlab.manjaro.org/manjaro-arm/packages/community/ap6256-firmware
`ap6256` firmware pkg is already present just need to add device specific file

```
sudo pacman -S ap6256-firmware

sudo cp /usr/lib/firmware/nvram_ap6256.txt /usr/lib/firmware/brcm/brcmfmac43456-sdio.radxa,zero.txt

sudo reboot now
```

This should give you wifi