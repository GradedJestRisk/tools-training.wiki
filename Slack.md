# Slack

## Install 

### apt

`slack` package is not slack chat tool. Is is not available for now.
[Source](https://stackoverflow.com/questions/45133562/can-any-one-say-how-to-install-the-slack-in-ubuntu14-04-and-while-trying-this-wa)

### snap

Install Slack using .deb package (apt), as snap version does not persists data.
You have to login each time the application closes.

[Source](https://www.reddit.com/r/Slack/comments/lq2y1i/slack_app_asking_to_log_in_everytime_i_launch_the/)

### deb

Download `.deb` at [Slack site](https://slack.com/downloads)

Install it
```shell
sudo dpkg -i ~/Downloads/slack-desktop-4.47.69-amd64.deb
```
