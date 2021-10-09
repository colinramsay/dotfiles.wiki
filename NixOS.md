sudo `which nixos-generate-config` --root /mnt

boot.loader.grub.enable = true;
boot.loader.grub.device = "nodev";

sudo PATH="$PATH" NIX_PATH="$NIX_PATH" `which nixos-install` --root /mnt

- install home manager
- sudo nix-channel --add https://github.com/nix-community/home-manager/archive/release-21.05.tar.gz home-manager
- use sudo so that configuration.nix can pick up the channel

