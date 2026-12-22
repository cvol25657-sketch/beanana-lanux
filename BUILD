name: Build Beanana Lanux ISO
on:
  push:
  workflow_dispatch:

jobs:
  iso:
    runs-on: ubuntu-latest
    timeout-minutes: 180
    steps:
      - name: Free disk space
        run: sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache/CodeQL

      - uses: cachix/install-nix-action@v31

      - name: Create Beanana Lanux
        run: |
          mkdir distro
          cat > distro/logo.svg <<'EOF'
          <svg xmlns="http://www.w3.org/2000/svg" width="512" height="512" viewBox="0 0 512 512">
            <g transform="rotate(30 256 256)">
              <ellipse cx="256" cy="256" rx="160" ry="220" fill="#6f4222"/>
              <path d="M256 50 C160 160 352 340 256 462" fill="none" stroke="#2b170b" stroke-width="30" stroke-linecap="round"/>
            </g>
          </svg>
          EOF
          cat > distro/wallpaper.svg <<'EOF'
          <svg xmlns="http://www.w3.org/2000/svg" width="1920" height="1080" viewBox="0 0 1920 1080">
            <rect width="1920" height="1080" fill="#f3e3c3"/>
            <g transform="rotate(30 960 470)">
              <ellipse cx="960" cy="470" rx="160" ry="220" fill="#6f4222"/>
              <path d="M960 264 C864 374 1056 554 960 676" fill="none" stroke="#2b170b" stroke-width="30" stroke-linecap="round"/>
            </g>
            <text x="960" y="820" font-family="sans-serif" font-size="80" text-anchor="middle" fill="#2b170b">Beanana Lanux</text>
          </svg>
          EOF
          cat > distro/flake.nix <<'EOF'
          {
            inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.11";
            outputs = { self, nixpkgs }: {
              nixosConfigurations.beanana = nixpkgs.lib.nixosSystem {
                system = "x86_64-linux";
                modules = [
                  "${nixpkgs}/nixos/modules/installer/cd-dvd/installation-cd-graphical-calamares-plasma6.nix"
                  ({ pkgs, lib, ... }:
                    let
                      setWallpaper = pkgs.writeShellScript "beanana-wallpaper" ''
                        sleep 8
                        ${pkgs.kdePackages.plasma-workspace}/bin/plasma-apply-wallpaperimage ${./wallpaper.svg}
                      '';
                      logo = pkgs.runCommand "beanana-logo" { } ''
                        install -Dm644 ${./logo.svg} $out/share/icons/hicolor/scalable/apps/beanana.svg
                      '';
                    in {
                      system.nixos.distroName = "Beanana Lanux";
                      networking.hostName = "beanana";
                      image.baseName = lib.mkForce "beanana-lanux";
                      isoImage.volumeID = lib.mkForce "BEANANA";
                      environment.systemPackages = [ logo ];
                      environment.etc."xdg/autostart/beanana-wallpaper.desktop".text = ''
                        [Desktop Entry]
                        Type=Application
                        Name=Beanana wallpaper
                        Exec=${setWallpaper}
                      '';
                    })
                ];
              };
            };
          }
          EOF

      - name: Build ISO
        run: nix build path:./distro#nixosConfigurations.beanana.config.system.build.isoImage -L

      - uses: actions/upload-artifact@v4
        with:
          name: beanana-lanux-iso
          path: result/iso/*.iso
          compression-level: 0
          if-no-files-found: error
