# Gazou-nix

A NixOS derivation for [Gazou](https://github.com/kamui-fin/gazou), a Japanese and Chinese OCR application.

## Usage

Add to your NixOS configuration or use with `nix-build`:

```nix
{ pkgs, ... }:

let
  gazou = pkgs.callPackage ./gazou.nix {};
in
{
  environment.systemPackages = [ gazou ];
}
```

## Dependencies

The derivation automatically handles these dependencies:
- Qt5
- Tesseract
- Leptonica
- libpng

## License

MIT
