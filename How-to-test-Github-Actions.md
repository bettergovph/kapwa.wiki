### OSX
1. Install docker for OSX: https://docs.docker.com/docker-for-mac/install/
2. Open docker desktop, create an account and login if you have not already
3. Install act
```sh
brew install act
```

4. Run act against the target you're looking to test ie: `pull_request`:
```sh
act pull_request
```

### Windows
1. Install docker for windows: https://docs.docker.com/desktop/setup/install/windows-install/
2. Go through the set-up

```sh
wsl --update
```

3. Enable virtualization: https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/set-up-environment?tabs=dockerce#windows-10-and-windows-11

4. Install act: https://nektosact.com/installation/winget.html