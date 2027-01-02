sa-redis
=========

[![CI](https://github.com/softasap/sa-redis/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/softasap/sa-redis/actions/workflows/ci.yml)


Installs basic redis setup with necessary system adjustments. Optional config patch.

Redis is an open source (BSD licensed), in-memory data structure store, used as database, cache and message broker.

Supported platforms: Ubuntu (jammy, noble), Debian (bookworm, trixie), EL9 (AppStream `redis`), Alpine (main `redis`).
The role is family-aware: package/service names resolve per platform
(`redis-server` on Debian/Ubuntu, `redis` on EL and Alpine; conf at
`/etc/redis/redis.conf` everywhere except Alpine's `/etc/redis.conf`).

If you have node, installs redis commander https://github.com/joeferner/redis-commander  with option  option_install_redis_commander: true

Example of use:

<pre>

     - {
         role: "sa-redis"
       }

</pre>

Advanced:

<pre>


     - {
         role: "sa-redis",
         redis_bind_to: 0.0.0.0,
         redis_properties:
           - {regexp: "^bind *", line: "bind {{redis_bind_to}}"}
           - {regexp: "^requirepass *", line:"requirepass YOUR_SECURE_PASS"}
         option_install_redis_commander: true
       }


</pre>

Variables:

- `redis_bind_to` — address redis binds to (default `127.0.0.1`)
- `redis_properties` — list of `{regexp, line, insertafter}` patches applied
  to the redis config (default patches the `bind` line from `redis_bind_to`)
- `option_install_redis_commander` — install the redis-commander web UI via
  npm (default `false`; requires node/npm on the target, historically the
  `deploy_user` profile — kept as an opt-in for box-bootstrap managed hosts)

Redis Commander

The role gates commander behind `option_install_redis_commander` (default
false). It is an npm-packaged Node app: enable it on hosts where node + npm
are already provisioned. The molecule matrix exercises the default (false)
so the server role itself stays the tested surface; commander wiring is not
covered by CI on all four platforms.

Deprecation: `option_install_using_chris_lea_ppa` removed

The legacy `ppa:chris-lea/redis-server` option (stale PPA, unmaintained
upstream) was dropped. Redis is installed from the distro repositories
(apt/dnf/apk) on every supported platform, which now also covers EL9 and
Alpine. If you pinned a newer redis via that PPA historically, move to the
distro package or a self-managed repo.

Creating the password:


$ redis-cli Run PING on redis console

127.0.0.1:6379> PING (error) NOAUTH Authentication required.

Now use AUTH and input your password.

127.0.0.1:6379> AUTH 84e5145797f2a1593a38677389c081630ce67cd3b5f272f3f750c5ae2cf50090 OK

If authentication is successful it will return OK. Now if you run PING again, it will return PONG as expected.

127.0.0.1:6379> PING PONG 127.0.0.1:6379>


Ideas for some random password:

Creating an MD5 Hash for a Redis password

echo "sa-redis" | md5sum
7ea22b9f6fb7f5ad679b59aa3aa349f0  -


Creating an SHA1 Hash for a Redis password

➜  ~  echo "sa-redis" | sha1sum
2b03a562498cffe7558f40131646bac6111d3881  -


Creating a SHA256 Hash for Redis password

➜  ~  echo "sa-redis" | sha256sum
84e5145797f2a1593a38677389c081630ce67cd3b5f272f3f750c5ae2cf50090  -

Testing (molecule)
------------------

- `make molecule-libvirt` — full default scenario: libvirt VMs
  rocky9 / ubuntu2404 / debian13 / alpine319; verifies service
  running+enabled, 6379 listener per `redis_bind_to`, a real SET/GET
  round-trip through redis plus PING->PONG, and that the templated `bind`
  is observable in the running instance (`CONFIG GET bind`).
- `make molecule-libvirt-converge` — converge-only iteration gate.
- `make molecule-docker` — docker scenario (geerlingguy ubuntu2404+ubuntu2604
  images, systemd via a cgroup-v2-safe wrapper): same gold round-trip.
- `make galaxy-secret` / `make galaxy-secret-check` — sync/verify the
  GALAXY_API_KEY repo secret used by the release workflow.

CI runs lint + the docker scenario on push/PR (`.github/workflows/ci.yml`);
releases import the role into Ansible Galaxy on tags
(`.github/workflows/release.yml`).

## Migration notes

### From 1.4.0

- `option_install_using_chris_lea_ppa` — removed. The `ppa:chris-lea/redis-server` PPA is stale and unmaintained; the role installs distro-tracked redis now.
