# LG webOS Remote Bridge

The Bridge connects an LG webOS TV to the LG webOS Remote Dashboard card. Install the card separately through HACS using `https://github.com/sonim1/ha-webos-remote` with category **Dashboard**.

Compatible LG OLED, QNED, NanoCell, UHD and StanbyME webOS TVs are intended targets. The Bridge requires the TV's local control API over secure WebSocket port 3001. LG StanbyME Max 2 is the project-tested device; other models and individual features require validation. See [device compatibility](https://github.com/sonim1/ha-webos-remote/blob/main/docs/COMPATIBILITY.md).

Home Assistant's built-in **LG webOS TV** integration is optional for this remote. If the pointer repeatedly returns to the center while both are enabled, see [pointer troubleshooting](#pointer-returns-to-the-center).

## Configuration

```yaml
tv_ip: "YOUR_TV_IP"
mac_address: "YOUR_TV_NETWORK_MAC"
listen_port: 8788
broadcast_address: "255.255.255.255"
auth_token: "YOUR_RANDOM_TOKEN"
```

- `tv_ip`: the TV's IP on your local network.
- `mac_address`: the MAC of the TV's active Ethernet or Wi-Fi interface for Wake-on-LAN. Wireless wake support varies by model; enable the TV's network wake setting where available.
- `listen_port`: the port the Dashboard card connects to.
- `broadcast_address`: keep the default unless your network requires another address.
- `auth_token`: a random secret of at least 40 characters; use the same value in the card.

Replace all placeholders, save the configuration and select **Start**. Use a new random Bridge token, not a Home Assistant access token or TV pairing key. Turn on the TV and approve pairing if prompted. The Bridge saves the TV-issued key privately at `/data/webos-client-key.json` and reuses it after restart.

Check the **Log** tab for `LG webOS Remote listening on port 8788` (Bridge running) and `TV paired/connected` (TV connection established). Enable **Start on boot** on the **Info** tab for automatic startup.

## Dashboard card

```yaml
type: custom:lg-webos-remote
name: Living Room TV
url: ws://YOUR_HOME_ASSISTANT_IP:8788
token: "YOUR_RANDOM_TOKEN"
sensitivity: 1
scrollSensitivity: 1
```

The URL uses the **Home Assistant IP**, not the TV IP. Replace the placeholders with your own values and use the same token as `auth_token`. Use the Bridge port, not port 8123 or a dashboard path. Select **Save** in the card editor; the visual-editor warning is expected.

## Connection checks

- **Connection error / Disconnected:** start the Bridge and check its log for `LG webOS Remote listening on port 8788`. Confirm the card URL and port.
- **Invalid token:** match the card token to `auth_token`.
- **TV Off · Wake ready:** the Bridge is connected; use Power to wake the TV.
- **Pairing unavailable:** turn on the TV, check its IP and approve the Allow prompt.

With the TV on, confirm **TV On** and test Home, volume, and pointer movement in the TV browser. Test power-off and wake separately: **Wake ready** offers a wake action but does not guarantee the TV's network wake support.

Preserve app configuration and data during updates. Use a trusted local network; plain `ws://` is unencrypted. HTTPS dashboards may require a WSS proxy. Do not expose the Bridge directly to the internet or share tokens/pairing keys.

See the [installation guide](https://github.com/sonim1/ha-webos-remote#installation) and [update instructions](https://github.com/sonim1/ha-webos-remote/blob/main/docs/UPDATING.md).

## Pointer returns to the center

On an LG StanbyME Max 2 setup, the pointer repeatedly returned to the center while this Bridge and the built-in **LG webOS TV** integration were both enabled. Disabling the built-in integration restored normal movement. This workaround has been observed on that setup; it is not a requirement for every TV.

If you experience this symptom, open **Settings → Devices & services → LG webOS TV** and temporarily disable the integration entry for the affected TV. Keep **LG webOS Remote Bridge** running and retest pointer movement in the TV browser.

The Bridge and Dashboard card work independently of the built-in integration. Disabling it makes its TV entities and notifications unavailable and affects automations that depend on them. If the workaround helps and you do not need those features, you can leave the built-in integration disabled.
