# puck-apt

Signed **APT repository** for [`puck-agent`](https://github.com/data-tier/puck-agent),
served from this repo's `gh-pages` branch via GitHub Pages.

> **Do not edit this branch by hand.** Its contents (`dists/`, `pool/`,
> `puck-archive-keyring.asc`) are generated and GPG-signed by the `apt` job in
> puck-agent's release workflow on every release.

## Install

```sh
curl -fsSL https://apt.puck.data-tier.com/puck-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/puck-archive-keyring.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/puck-archive-keyring.asc] https://apt.puck.data-tier.com stable main" \
  | sudo tee /etc/apt/sources.list.d/puck.list
sudo apt-get update && sudo apt-get install puck-agent
```

If the custom domain is not configured, replace `https://apt.puck.data-tier.com`
with the repo's GitHub Pages URL.
