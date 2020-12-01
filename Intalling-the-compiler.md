# macOS

Follow these instructions in a terminal:

```sh
# Download the binary release.
mkdir ~/.bebop
cd ~/.bebop
wget https://github.com/RainwayApp/bebop/.../osx-x64.zip  # TODO

# Unzip it.
unzip osx-x64.zip
rm osx-x64.zip

# Should say "bebopc: Mach-O 64-bit executable x86_64"
file bebopc

# Tell the OS that it's safe to run.
chmod +x bebopc
xattr -d com.apple.quarantine bebopc 2>/dev/null || true

# Should say e.g. "bebopc 0.2.5-alpha"
./bebopc --version

# Add this location to the path.
export PATH=$PATH:$(pwd)
```

Now you can run `bebopc` from anywhere to invoke the compiler.

These instructions will still work on Apple Silicon using [Rosetta](https://developer.apple.com/documentation/apple_silicon/about_the_rosetta_translation_environment).