# SociaShare

**Free peer-to-peer shared folders with per-project transport, end-to-end encryption, relay or BitTorrent rendezvous plus direct UDP.**

Website: [www.inforoma.it/sociashare](https://www.inforoma.it/sociashare/) (the future sociashare.com will redirect there)

> **Status: private beta.** SociaShare is in early development and is currently available only as a private beta. There is **no public download** yet. This repository is the public home of the project documentation and discussion.

## Vision

Sharing a folder with people you trust should be simple, private, and independent of a central cloud account. SociaShare aims to make shared project folders feel local: create a project, invite the people who belong in it, and let their devices exchange files directly whenever possible, with a relay only as a fallback, never as the owner of your data.

## Features

- **Shared folders per project** - each project is its own shared space with its own members and settings.
- **Per-project transport** - choose how each project connects, instead of one global mode for everything.
- **End-to-end encryption** - content is encrypted between participating devices.
- **Direct connections first** - direct UDP between peers when the network allows it.
- **Rendezvous options** - relay-based or BitTorrent-based rendezvous to help peers find each other.
- **Free and open** - no subscription and no central account required to share with your group.

## Transports

SociaShare is designed around flexible, per-project transport selection:

| Transport | Role |
| --- | --- |
| Direct UDP | Preferred peer-to-peer path when devices can reach each other directly. |
| Relay | Fallback path through a relay server when direct connectivity is not possible. |
| BitTorrent rendezvous | Peer discovery/rendezvous using BitTorrent mechanisms, so groups can find each other without depending on a single service. |

The goal is graceful degradation: try the most direct private path first, and fall back only as far as the network requires.

## Encryption

SociaShare is built on an end-to-end encryption model: shared content is encrypted for the project's participants, so relays and rendezvous services are not trusted with readable files. Keys belong to the participants and their devices, not to a central provider.

## Colors

Each project can carry its own color identity, so shared folders are easy to recognize at a glance in the app. Color is part of the project's identity - a quick visual signal for which group, client, or topic a folder belongs to - alongside its name and members.

## Availability

SociaShare is in **private beta** on macOS. There is no public download at this time. If you are interested in the beta or in the project, please get in touch through [GitHub Discussions](https://github.com/mmazzilli73/SociaShare/discussions) or visit the [project website](https://www.inforoma.it/sociashare/).

## Relay server

An optional relay server helps peers connect when direct UDP is blocked by NAT or firewalls. The relay forwards encrypted traffic between participants; it is a connectivity aid, not a storage service, and it does not need access to readable project content. Self-hosting a relay for your own group is part of the design.

## Roadmap

- [ ] macOS app (private beta)
- [ ] Per-project transport selection (direct UDP, relay, BitTorrent rendezvous)
- [ ] End-to-end encrypted shared folders
- [ ] Project color identities
- [ ] Self-hostable relay server
- [ ] Windows version

## Contact

Please use [GitHub Discussions](https://github.com/mmazzilli73/SociaShare/discussions) for questions, ideas, and beta interest. Project website: [https://www.inforoma.it/sociashare/](https://www.inforoma.it/sociashare/) (the future sociashare.com will redirect there).

## Contributing

Issues and discussions are welcome. Please use the issue templates for bug reports and feature requests, and keep private data, secrets, and personal files out of public reports.

## License

The license is **to be decided**: AGPL and GPL are the candidates under consideration. No final license has been chosen yet, so please do not assume reuse rights until a `LICENSE` file is published in this repository.

## Credits

Created by **Marcello Mazzilli**.
