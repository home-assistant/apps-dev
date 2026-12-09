- Migrate EuroDNS, Gehirn, and noris network to certbot-dns-multi (#28)

lego now supports eurodns (since v4.33.0), gehirn (since v5.0.0), and
norisnetwork (since v5.9.0), all of which are bundled in
certbot-dns-multi 5.9.0.

Route dns-eurodns, dns-gehirn, and dns-noris through certbot-dns-multi
using their existing configuration options, and drop the standalone
certbot-dns-eurodns, certbot-dns-gehirn, and certbot-dns-norisnetwork
plugins along with their Renovate rules.

All of these changes should be non-breaking. Deprecated dns-azure and
dns-he plugins remain outside certbot-dns-multi - those still need to be
replaced or removed.

Closes #26
