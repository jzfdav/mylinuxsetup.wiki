# Install nodejs
```
sudo dnf install nodejs -y
```

# Install yarn
```
curl --silent --location https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
sudo rpm --import https://dl.yarnpkg.com/rpm/pubkey.gpg
```

# Change to project directory and start using yarn
```
yarn start
```