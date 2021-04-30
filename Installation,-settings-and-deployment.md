After installing the requirements and cloning the repo (or downloading a release in the future ;)) continue with these steps:

# SSH Server
First of all, you will need an SSH server. Although classic sshd can be used, my [sish fork](https://github.com/santomet/sish) is recommended as it does not allow any input under any circumstances and needs no users to be assigned.
> By the way, sish is a very nice tool. It can even do an HTTP tunneling transforming multiple local HTTP services into different paths under one domain and port that is available from the internet. Check it out, If you want a simple traffic-forwarding self-hosted service, it might be all you need! I recommend the fork because the original version does not support port pre-assignment from `authorized_keys` file. That could be dangerous as there is no guarantee that all the ports can be blocked from one agent (if that is compromised). Unfortunately, my pull request [remains stalled.](https://github.com/antoniomika/sish/pull/146)

## Sish
You can find precompiled packages in the linked repo. After unpacking, create an empty file 
This is how I run sish:
```
./sish --http-address=:8080 --ssh-address=:2222 -n "3000-4000" \
--bind-random-ports=false --bind-random-subdomains=false \
--use-ports-from-keys --authentication --idle-connection=false
```
Note that `--http-address` is intended for the HTTP forwarding but sish can not run without it. Remember your selected SSH port and `-n` which the range of ports that can be assigned to the agents. Also, note that `--use-ports-from-keys` is a function that works only with my fork.

# The API
Now we can play with the API. There are two files you need to customize. `helpers/settings.py` and `sql_orm/database.py`.

## settings.py
* `TEST_MODE` allows you to run the API without HTTPS. This is absolutely not recommended for any other reason than for testing the setup or the development.
* `API_PORT` is the local port on which the API will run
* `SSL_*` are the (hopefully self-explanatory) settings for setting up your certificate
* `ALGORITHM` is the algorithm for JWT, it has to stay the same for all the instances in multi-server scenario. `"HS256"` is recommended
* `ACCESS_TOKEN_EXPIRE_MINUTES` how many minutes will last the generated access token after the login
* `CLEANING_LADY_INTERVAL_SECONDS` Cleaning lady is our little "garbage collector" which runs over all the auth keys (see below) and removes all of the expired ones. Yes, this can happend if the agent stops responding suddenly while the tunnel is opened.
* `PORT_LIST` is the range of ports for forwarding. It has to be the same as (or the subset of) the port range on your sish if you use it.
* `SSH_AUTH_KEYS_FILE_PATH` Here are the disposable RSA keypairs stored to which your ssh server has access. In case of sshd it has to be the `~/.ssh/authorized_keys` file (beware of the privileges), in case of it has to be anything in its `deploy/pubkeys/` directory. Alternatively, you can specify another directory to sish with `-k` or `--authentication-keys-directory`
* `SSH_PORT` is the same port you set to sish :)
* `SSH_SERVER_PUBLIC_FINGERPRINT` is a fingerprint of your SSH server - get it with `ssh-keyscan localhost -p [PORT]`, ideally use the `ssh-ed25519` one
* `SSH_SERVER_USERNAME` If you use sish, there is no need for that. If you use classic sshd, you have to specify the user in which the `authorized_keys` is located.

Note that when `TEST_MODE` is `False` you have to provide the certificate and a corresponding key. **You should always use HTTPS in production as the API relies on it as a protection against MiTM attacks.** The certificate has to be from a trusted CA. If you have a standard HTTP port available from the outside, the easiest way is to use [Certbot](https://certbot.eff.org). It can be run as a standalone or integrated to nginx or Apache.

> If you have limited access to ports, you will have to use DNS validation. In that case, if you find your DNS hosting in [this list](https://community.letsencrypt.org/t/dns-providers-who-easily-integrate-with-lets-encrypt-dns-validation/86438), certificate issuing can be automated. Otherwise, you will have to do the DNS validation manually.



## database.py
If SQLite is enough for you, you do not need to touch the settings. If, however, you need to set up a multi-server service, you also need to set up a different type of database that will be common for all the instances. There are commented examples that should make your life easier.

## Running
Of course, now you need to choose the way to run the API (and also the sish) in good manners. There are many possibilities - creating a systemd service might be among them. Also, look at the [Uvicorn deployment page](https://www.uvicorn.org/deployment/) for additional tips: Using a process manager, nginx and hiding behind CDN. Remember that we are running this "programmatically" as they say :)

### Using tmux (only for testing)
There is another way, although absolutely not recommended for production. With `tmux`, you can run multiple virtual consoles at the same time and switch between them. The setup is strikingly fast. My way of doing this is with a pair of scripts: I call one `runscript` and the other one `run`. I believe you will find another uses for that :)

runscript (_change only the [COMMAND HERE] part_):
```
#!/bin/bash
# note that we are getting the current directory so we can use relative path in our run command
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"
cd $DIR

while true
do
[COMMAND HERE]
done
```

run (_this is always the same_):
```
#!/bin/bash
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"
tmux new -d -s "NAME_OF_YOUR_SERVICE" $DIR/runscript

```

Now, if you run `run` script, the desired command will be running in a newly created `tmux` instance from when you can control it. If it crashes, it runs again.

To access this session, you just type `tmux attach` and after `CTRL+B`, then pressing `S` you will see all of the sessions created in tmux. When you attach to the one created with our scripts, you can stop it by rapidly pressing `CTRL+C` which suspends the process and subsequently the loop in `runscript`.

This way you can even create a poor's man service by just appending it in your crontab as `@reboot /path/to/run`. **But please, really, do not use that for production.**