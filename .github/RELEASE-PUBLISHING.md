# Release ordering

Create a fresh commit on main and create each new macro release tag at that commit
before publishing its GitHub Release. A lightweight tag at the unchanged initial
commit gives every release the same creation date and breaks the release list order.

Keep release asset URLs and the latest launcher/offsets manifests working. Do not
delete or recreate existing releases, replace assets, or force-update main.
The current local publisher uses release-tools/release_order.py to add the public
manifest under release-records/<tag>.json and then creates the tag at that commit.
