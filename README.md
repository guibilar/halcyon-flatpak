# Halcyon, the built app

This branch is Halcyon's Flatpak repository: the built app, signed, served as a web site by
GitHub Pages at https://guibilar.github.io/halcyon-flatpak/. Install Halcyon from it, with updates from then on:

    flatpak install --user https://guibilar.github.io/halcyon-flatpak/net.bilars.Halcyon.flatpakref

Now here: Halcyon 0.8.3, published 2026-12-06.

It is generated. Each release replaces the whole branch with one new commit, so it has no
history and anything else put here is lost at the next release. Nothing is to be edited by hand:
every file is signed or checked against the key in the .flatpakref.
