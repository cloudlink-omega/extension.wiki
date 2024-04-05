# Extension

![banner](https://github.com/cloudlink-omega/extension/assets/12957745/8863ca27-903c-46fa-b424-3eb2e59c3e79)

These blocks are used for interacting with the CLΩ service.

## Loading the CLΩ Extension
1. Download the latest copy of the extension [here](https://github.com/cloudlink-omega/extension/blob/main/dist/index.global.formatted.js).
2. Open [Turbowarp Editor.](https://turbowarp.org/editor) (**Turbowarp Desktop is currently NOT supported**)
3. Open the Extensions menu:

![extensions menu icon](https://github.com/cloudlink-omega/extension/assets/12957745/bb38b358-5464-483d-862a-25b4233a231e)

4. Click on Custom Extension:

![custom extension button](https://github.com/cloudlink-omega/extension/assets/12957745/3f4f7926-d8c4-4df3-83ed-4f7ea9ed62e0)

...and select the extension file(s). **Make sure that the extension(s) is/are NOT sandboxed.**

![select extension menu](https://github.com/cloudlink-omega/extension/assets/12957745/45e53aed-114f-427b-912b-004b954a5d83)

5. Click load. You're done!

# Register an account
To register an account, use this block:

![register account block](https://github.com/cloudlink-omega/extension/assets/12957745/57703d6e-35a4-4ce7-80de-1e7b0b52be19)

...and fill in the parameters accordingly. 

* The username must be at least 3 characters long, and no longer than 20.
* The password must be at least 8 characters long, and no longer than 128.
* A valid email address must be provided.

**Run the block, and check the inspect console for results.**

The output of this reporter will turn `true` upon success.

![register account success reporter](https://github.com/cloudlink-omega/extension/assets/12957745/f0678bea-24f0-4000-a454-7322ed040ed5)

# Login / Getting a session token
To login to your account / get a session token for use with the CL5 extension, use this block:

![login account block](https://github.com/cloudlink-omega/extension/assets/12957745/14df8dba-c4fc-41a2-b50c-e4f0fe67cbc8)

...and fill in the parameters accordingly. 

* The password must be at least 8 characters long, and no longer than 128.
* A valid email address must be provided.

**Run the block, and check the inspect console for results.**

The output of this reporter will turn `true` upon success.

![login account success reporter](https://github.com/cloudlink-omega/extension/assets/12957745/dcf95e13-cede-463f-956c-155910ed426c)

If `true`, the output of this reporter will also change, which can be used with the CL5 extension's `Authenticate with token` block.

![block_4_5_2024-5_32_17 PM](https://github.com/cloudlink-omega/extension/assets/12957745/d364463a-850e-42bc-8366-e2c2398ba012)


# Getting a Signaling Server URL
The CLΩ Extension includes a URL generator for connecting to a game. Utilizing a provided UGI (Unique Game Identifier), you can use this block with the CL5 extension's `Connect to Signaling Server` block.

To change UGI:

![change ugi](https://github.com/cloudlink-omega/extension/assets/12957745/32d1c7aa-4510-49d5-93f9-c7b617c5da20)

To get a URL:

![get ugi block](https://github.com/cloudlink-omega/extension/assets/12957745/33c75976-b3ae-4f86-bec8-fb66ff9a3ff3)
