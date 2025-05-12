# Apple Silicon install instructions:

## 🛠️ Local Dev Setup (Apple Silicon / macOS ARM)

To get `uv sync` working correctly on Apple Silicon Macs (M1/M2/M3), especially when using Python 3.13 and packages like `pendulum`, `xmlsec`, and `google-re2`, you'll need to install a few native libraries and toolchains.

### 📦 Prerequisites

Install the following with Homebrew:

```bash
brew install openssl libpq postgresql \
             libxmlsec1 libxml2 libxslt \
             abseil pybind11 re2
```

These are needed to compile `xmlsec` and `google-re2` packages natively.


---

### 🦀 Install Rust Toolchain

Rust is required for building `pendulum`. Install it with:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
rustup target add aarch64-apple-darwin
```


---

### 🧪 Setup Environment Variables

Add these environment variables before running `uv sync` to ensure correct paths are used:

```bash
export LDFLAGS="-L/opt/homebrew/opt/libxmlsec1/lib -L/opt/homebrew/opt/libxml2/lib -L/opt/homebrew/opt/libxslt/lib -L/opt/homebrew/lib"
export CPPFLAGS="-I/opt/homebrew/opt/libxmlsec1/include -I/opt/homebrew/opt/libxml2/include -I/opt/homebrew/opt/libxslt/include -I/opt/homebrew/include"
export PKG_CONFIG_PATH="/opt/homebrew/lib/pkgconfig:/opt/homebrew/opt/libxmlsec1/lib/pkgconfig:/opt/homebrew/opt/libxml2/lib/pkgconfig:/opt/homebrew/opt/libxslt/lib/pkgconfig"
export CXXFLAGS="-std=c++17"
export UV_EXTRA_CFLAGS="$CPPFLAGS $CXXFLAGS"
```

You can optionally drop these into your `.zshrc` or `.bashrc` to avoid retyping.


---

### 🚀 Run `uv sync`

Now you're ready:

```bash
uv sync
```

This will build and install all dependencies, including native ones like `xmlsec`, `google-re2`, and `pendulum`.


---

Let me know if you want a `.envrc` file or shell script version of this!