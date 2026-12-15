# Shopkeep's Delve

A first-person game where you fight through dungeons for loot and sell it in your own shop. This is an early test build.

## How to play

1. Open the **Releases** section of this page and download `ShopkeepsDelve-Windows-v0.1.zip`.
2. Unzip the whole folder somewhere that isn't inside "Program Files".
3. Double-click `SD.exe`.

You don't need Unreal Engine.

## What you need

- Windows 10 or 11 (64-bit)
- A graphics card that supports DirectX 12

## If it won't start

- **Windows shows a blue "Windows protected your PC" box:** this appears because the game isn't signed. Click **More info**, then **Run anyway**.
- **It says a DLL is missing (VCRUNTIME or MSVCP):** run `Engine\Extras\Redist\en-us\vc_redist.x64.exe` from the game folder once, then try again.

Saves are kept in `%LOCALAPPDATA%\SD\Saved\SaveGames`.