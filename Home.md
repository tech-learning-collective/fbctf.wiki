[Our FBCTF code repository](https://github.com/tech-learning-collective/fbctf) is a maintenance and customization fork of the original, open source [Facebook CTF (FBCTF)](https://github.com/facebook/fbctf) gaming platform.

# Suggested configuration

This section describes a suggested configuration for Tech Learning Collective events that are run with FBCTF. These changes must be made using the account of a logged in administrator.

## Configuration

* Registration:
    1. [ ] Turn `Player Names` *on*.
    1. [ ] Set `Players Per Team` to `10` (or thereabouts).
    1. [ ] Turn `Registration` *on*.
* Login:
    1. [ ] Turn `Login` *on*.
    1. [ ] Leave `Team Selection` *off*.
* Internationalization:
    1. [ ] Change the Language to "`techlearningcollective`" to load the custom language file. This changes text such as "conquer the world" to "liberate the world."
* Branding:
    1. [ ] Turn `Custom Logo` *on*.
    1. [ ] Upload a custom logo. Transparent PNGs work well.
    1. [ ] Change the `Custom Organization` text to "`Tech Learning Collective`" or whatever is relevant.
    1. [ ] Change the `Custom Byline` text to "`Brought to you by Tech Learning Collective`" or whatever is relevant.

For more information about these settings, see [FBCTF Admin Guide](https://github.com/facebookarchive/fbctf/wiki/Admin-Guide).

# Troubleshooting

Some notes about troubleshooting the platform.

## Game clock time is wrong

Ensure the underlying system clock is set to the correct time. Usually, it is correct but set to an unexpected time zone.

To fix, reset the timezone using `sudo dpkg-reconfigure tzdata` and choosing the correct timezone. Then, restart the FBCTF system.

If using the FBCTF container, you may need to perform the following procedure:

```
# Enter the container.
sudo docker container exec -ti fbctf /bin/bash
# Set the correct timezone.
sudo dpkg-reconfigure tzdata
# Leave the container.
exit
# Stop the container.
sudo docker container stop fbctf
# Re-start the container.
sudo docker container start fbctf # <-- THIS MAY FAIL. IF SO…
# If the above fails, quickly perform the following:
sudo docker container start fbctf # <-- Try starting again…this will take time to fail.
sudo docker container exec -ti fbctf /bin/bash # While the above is running, enter the container manually again.
service mysql start # <-- Manually start the MySQL daemon. This should succeed.
# Now leave the container again.
exit
```

After the above, the FBCTF "Configuration" screen's "Timer" section should report the correct time.