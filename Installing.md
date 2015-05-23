This guide assumes you have three machines; one client, one server, and one which will run both the master and the UI. See [infrastructure considerations](Infrastructure) for more.

## Building from source for Debian-like systems
Plumage has some Debian packaging metadata which can make installing and updating it much easier. You can perform these steps on any modern Debian/Ubuntu system; not necessarily one of the ones you plan to run Plumage on. (If you're familiar with package maintenance, see [the packaging readme](https://github.com/LionsPhil/plumage/blob/master/packaging/README.md).)
- If you don't have one already, [set up an sbuild environment](https://wiki.debian.org/sbuild) for your target distribution.
  - For Ubuntu Trusty, add the `universe` repository to your build chroot, since some of the dependencies live there:
    - `sudo schroot -c source:trusty-amd64-sbuild -u root`
    - `echo 'deb http://gb.archive.ubuntu.com/ubuntu/ trusty universe' > /etc/apt/sources.list`
    - `echo 'deb-src http://gb.archive.ubuntu.com/ubuntu/ trusty universe' > /etc/apt/sources.list`
    - `logout`
- Unpack a Plumage distribution tarball, or clone the git repository (preferably at a release tag).
- Within the Plumage source, `ln -s packaging/debian` to set up for building as a Debian package
- Run `sbuild`
- Some scrolling text later, you should have a set of `.deb` files in the directory *above*. Copy the appropriate ones to each machine depending on its role(s).
- Install the packages as normal with `dpkg -i`. Note that `plumage-client-highperf` is architecture-specific, although optional (see below).
- Run `sudo apt-get install -f` if dpkg complains about unmet dependencies to install them and finish the job.
- Edit `/etc/default/plumage-{role}` to taste. The defaults should be OK.
- Edit `/etc/plumage/*.json` for your setup. You will likely want to adjust hostnames so they can find each-other, and the agent IPs (see below).
- If you made changes to the above, run `/etc/init.d/plumage-{role} force-reload` for the appropriate roles.

### plumage-client-highperf
The `plumage-client-highperf` package installs a setuid root binary that passes through to the Plumage Client subprocess for managing Polygraph itself after raising the limit on the number of open filehandles for the process. This is necessary for high-load Polygraph testing.

If you want to avoid setuid root binaries, you can not install this package, and edit `/etc/plumage/client.json` to set the path to `plumage_run` *without* the `_suid` suffix.

### Setting host parameters
>**TODO:** Document

### Agent IP address generation
>**TODO:** Document

### Security considerations
Plumage is designed for internal test networks, where access control is handled by firewalling, and those with it (the testing team of an organization) are trusted. Never expose Plumage to the wider Internet. This applies to all components of it, since they communicate via a web service API.

Plumage allows unfettered control of Polygraph, a (potentially) network-saturating traffic generator. While it runs as a restricted user, PGL allows [shelling out to run commands](http://www.web-polygraph.org/docs/reference/pgl/calls.html). So by design Plumage offers remote code execution.

The SUID wrapper, on the other hand, is very restricted and [small enough to be easily audited](https://github.com/LionsPhil/plumage/blob/master/highperf/plumage_run_suid.c).

## Legacy non-package-managed method
> This is **not recommended** since it makes upgrading and removing Plumage harder.

- Check the example configurations make sense for your machines. `deploy`, below, will use them. Modify it to use copies of them if needed.
- Use the `deploy` script to put the four roles into place.
  - Edit it to choose the machine targets.
  - Read the comments about expected directories and permissions.
  - (`deploy` is useful to quickly put code changes onto the machines while developing.)
- Copy `examples/initscripts/plumage` to `/etc/init.d/plumage{UI,Master,Client,Server}` as appropriate on each machine, chmod it to root, and make sure it's executable.
- Make each init script start on boot: `sudo update-rc.d plumage{UI,Master,Client,Server} defaults`
- If you want to be slightly more secure, chown away /opt/plumage/ directories so that Plumage can't write to itself. (This will stop `deploy` working.)