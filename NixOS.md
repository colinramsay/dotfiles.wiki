sudo `which nixos-generate-config` --root /mnt

boot.loader.grub.enable = true;
boot.loader.grub.device = "nodev";

sudo PATH="$PATH" NIX_PATH="$NIX_PATH" `which nixos-install` --root /mnt

- install home manager