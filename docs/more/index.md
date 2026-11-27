---
hide_feedback: true
---

# More

Background reading on privacy and network isolation, plus optional extras you can add once your Argus NVR is running reliably.

## Privacy & Security

Why local recording matters and how to keep cameras off the cloud and off the rest of your network.

- **[Why a local security camera system?](../privacy/why-local-nvr.md)** — The case for owning your footage instead of sending it to a vendor cloud.
- **[How much does your router matter?](../privacy/does-your-router-matter.md)** — What you gain at each level of network isolation, and what router you need to go further.
- **[What is ONVIF?](../privacy/what-is-onvif.md)** — What the ONVIF standard means when choosing or configuring cameras.
- **[Understanding network segmentation and VLANs](../privacy/network-segmentation.md)** — What VLANs and network segmentation are, and why cameras should live on an isolated segment.
- **[Remote access with Tailscale](../privacy/remote-access-tailscale.md)** — Reaching the NVR from outside when your router can't run WireGuard, and what you're trusting when you do.

## Going Further

Optional integrations and community resources after your Argus NVR is running reliably.

- **[Additional notification integrations](../further/notification-integrations.md)** — Send Frigate alerts to Telegram, Discord, Slack, email, or a custom webhook via frigate-notify.
- **[Adding Home Assistant](../further/home-assistant.md)** — Run Home Assistant alongside Frigate on the NVR or another host.
- **[Frigate + Home Assistant](../further/frigate-home-assistant.md)** — Expose Frigate cameras, events, and automations in Home Assistant.
- **[Hardware potential](../further/hardware-potential.md)** — What else the NVR hardware can run within sensible limits.
- **[Running your own containers safely](../further/container-networking.md)** — Keep containers you add off your LAN using Docker's internal networking, the same pattern Dozzle already uses.
- **[Community resources](../further/community.md)** — Frigate, OPNsense, and other forums and docs worth bookmarking.
