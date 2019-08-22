## AWS CLI

1. **Instal AWS CLI.** Open up terminal and enter `sudo snap install aws-cli --classic`.
2. **Create access key.** Open a menu under your login on the top bar. Go to _My Security Credentials_. Click _Create access key_ button. Save _Access key ID_ and _Secret access key_ for the next step.
3. **Configure AWS CLI.** Enter `aws configure` in terminal. Fill the values. The first two you've just got. Enter `eu-central-1` as `Default region name` and `json` as `Default output format`.
4. **Validate configuration.** Enter `aws s3 ls`. You cannot retrieve `InvalidAccessKeyId`.




