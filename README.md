# Shopkeep's Delve

A first-person game where you fight through dungeons for loot and sell it in your own shop. This is an early test build.

## How to play

1. Open the **Releases** section of this page and download `ShopkeepsDelve-Windows-v0.4.2.zip`.
2. Unzip the whole folder somewhere that isn't inside "Program Files".
3. Double-click `SD.exe`.

You don't need Unreal Engine.

## Playing with friends

Up to 4 people can play together, and everyone needs the same version.

1. One person picks **Play with Friends**, then **Host**, and sends the invite to the others. If Windows asks, allow the game on private networks.
2. The others pick **Play with Friends**, paste the invite and click **Join**. Then everyone loads their own save.
3. Meet in town or on the same dungeon floor.

The invite is a number like `123456-123456-123456`. It works on the same home network or a shared VPN. For friends in other houses, the host has to:

- set their router to pass TCP port 7777 to their computer
- search the web for "what is my IP", copy the address, and press **Use copied address** on the Friends page. That makes a second invite for those friends

The number keeps the host's address out of sight, but a friend's computer still connects straight to it, so only give invites to people you trust.

## What you need

- Windows 10 or 11 (64-bit)
- A graphics card that supports DirectX 12

## If it won't start

- **Windows shows a blue "Windows protected your PC" box:** this appears because the game isn't signed. Click **More info**, then **Run anyway**.
- **It says a DLL is missing (VCRUNTIME or MSVCP):** run `Engine\Extras\Redist\en-us\vc_redist.x64.exe` from the game folder once, then try again.

Saves are kept in `%LOCALAPPDATA%\SD\Saved\SaveGames`.