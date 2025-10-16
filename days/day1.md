# Day 1 - Welcome to Base

Install Foundry
latest version (october 2025): 1.3.0

```shell
curl -L https://foundry.paradigm.xyz | bash

foundryup
```

Create the first project

```shell
➜  forge init first-base-project
Initializing /Users/user/projects/base/BaseBatches-October25/days/day1/first-base-project...
Installing forge-std in /Users/user/projects/base/BaseBatches-October25/days/day1/first-base-project/lib/forge-std (url: Some("https://github.com/foundry-rs/forge-std"), tag: None)
Cloning into '/Users/user/projects/base/BaseBatches-October25/days/day1/first-base-project/lib/forge-std'...
remote: Enumerating objects: 2301, done.
remote: Counting objects: 100% (1142/1142), done.
remote: Compressing objects: 100% (194/194), done.
remote: Total 2301 (delta 1049), reused 950 (delta 948), pack-reused 1159 (from 3)
Receiving objects: 100% (2301/2301), 753.33 KiB | 3.55 MiB/s, done.
Resolving deltas: 100% (1535/1535), done.
    Installed forge-std tag=v1.11.0@8e40513d678f392f398620b3ef2b418648b33e89
    Initialized forge project
```

Deploy

```shell
➜ forge create src/Greeting.sol:Greeting --rpc-url=$BASE_S_RPC --private-key=$PK --broadcast --constructor-args="antonio"
[⠒] Compiling...
[⠔] Compiling 1 files with Solc 0.8.30
[⠒] Solc 0.8.30 finished in 356.85ms
Compiler run successful!
Deployer: 0x66790dbCAa417dC4244b3108036DCB6D98b805b0
Deployed to: 0x3f9553D3BE4e634cEDAeEC7e8E127cE6cc185887
Transaction hash: 0x7838a50508a80094f9660487c60743251a322f1b0b5029ca3e1e73fbd0a5e054
```

[Base Sepolia contract](https://sepolia.basescan.org/address/0x3f9553D3BE4e634cEDAeEC7e8E127cE6cc185887#code)
