# macOS

Download the binary, then tell the OS that it's safe to run:

```sh
# Download the binary release.
mkdir ~/.bebop
cd ~/.bebop
wget https://github.com/RainwayApp/bebop/.../osx-x64.zip  # TODO

# Unzip it.
unzip osx-x64.zip
rm osx-x64.zip
file bebopc   # Should say "bebopc: Mach-O 64-bit executable x86_64"

# Tell the OS that it's safe to run.
chmod +x bebopc
xattr -d com.apple.quarantine bebopc 2>/dev/null || true
./bebopc --version   # Should say e.g. "bebopc 0.2.5-alpha"

# Add this location to the path.
export PATH=$PATH:$(pwd)
```