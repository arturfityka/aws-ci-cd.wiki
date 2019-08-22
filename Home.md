## AWS CLI

1. **Instal AWS CLI.** Open up terminal and enter `sudo snap install aws-cli --classic`.
2. **Create access key.** Open a menu under your login on the top bar. Go to _My Security Credentials_. Click _Create access key_ button. Save _Access key ID_ and _Secret access key_ for the next step.
3. **Configure AWS CLI.** Enter `aws configure` in terminal. Fill the values. The first two you've just got. Enter `eu-central-1` as `Default region name` and `json` as `Default output format`.
4. **Validate configuration.** Enter `aws s3 ls`. You cannot retrieve `InvalidAccessKeyId

## .NET Core SDK
1. Download and install the newest version of .NET Core SDK from: https://dotnet.microsoft.com/download
2. Make sure if .NET Core SDK was installed correctly by running command: dotnet --version

## AWS Lambda .NET
1. After installing .NET Core SDK, run command: dotnet tool install -g Amazon.Lambda.Tools
2. Make sure if AWS Lambda .NET tool was installed correctly by running command: dotnet-lambda

## Node.js
1. **Install curl.** Enter in terminal: `sudo apt install curl`.
2. **Enable the NodeSource repository.** Enter in terminal: `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
3. **Instal Node.js.** Enter in terminal: `sudo apt install nodejs`.
4. **Verify installation.** Enter in terminal: `node --version`. The output should equals to `v10.16.3`.


