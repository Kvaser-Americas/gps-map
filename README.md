# GPS Map for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.2.0**

Plot decoded latitude and longitude on street or satellite maps inside CanKing. Follow the latest GPS fix, view the recorded route, and explore positions during replay using integration with Kvaser’s Signal Plot 1.2.0.

[![Download GPS Map 1.2.0](assets/download-gps-map.svg)](https://github.com/Kvaser-Americas/gps-map/releases/download/v1.2.0/canking-gps-map-1.2.0.tgz)

**Click the green button to download the extension.** Save `canking-gps-map-1.2.0.tgz` and install it directly in CanKing. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![GPS Map in Kvaser CanKing showing a recorded route and latest-position marker on an OpenStreetMap street map, with latitude/longitude signal selectors, Follow GPS, Fit route, and Smooth playback controls.](assets/gps-map.png)

*Example recorded route. The screenshot shows the measurement offline. Map data © OpenStreetMap contributors.*

## Requirements

- **Kvaser CanKing 7.6.1**, as specified by the supplied package documentation. Compatibility with other versions has not been verified here.
- **Internet access** for the street and satellite basemaps.
- For live or replayed GPS, a database or decoder providing latitude and longitude signals in the CanKing measurement.
- Coordinates decoded as **signed decimal degrees**. Configure decoder scale and offset if the source encodes degrees as integers.
- Appropriate Kvaser hardware and drivers for a physical CAN connection, or a replay source carrying the expected GPS messages.
- **Kvaser Signal Plot 1.2.0** for optional plot-cursor integration. This separate extension is not included in the download.

Street maps use OpenStreetMap; satellite maps use Esri World Imagery. Neither mode requires a Google account or API key.

## Install and plot GPS

1. Download `canking-gps-map-1.2.0.tgz` using the green button above.
2. Open CanKing and choose **More (…) → Extensions → Install**.
3. Select the downloaded `.tgz` file. Do not extract it.
4. Add **GPS Map** as a workspace pane.
5. Make the database or decoder defining your GPS signals available to the measurement.
6. Choose **CanKing signals** under **Data source**. Use **Latitude** and **Longitude** to select the appropriate decoded channels. These choices are saved with the CanKing project.
7. Start the measurement and send or replay the GPS messages.
8. Select **Map** or **Satellite**. Use **Fit route** to see the complete plotted route and **Follow GPS** to recenter on the latest fix. Dragging the map pauses following.

If the download button is unavailable, this version’s release attachment may not yet be published.

## Features

- **Street and satellite basemaps:** Switch between OpenStreetMap and Esri World Imagery.
- **Decoded GPS signals:** Choose latitude and longitude channels and retain the selection in the CanKing project.
- **Route and position display:** Draw a route from recorded fixes and mark the current displayed position.
- **Follow and fit controls:** Follow the GPS marker or fit the route into view.
- **Smooth playback:** Optionally estimate marker movement between recorded fixes while the measurement runs.
- **Signal Plot integration:** Move through collected GPS fixes using a time cursor in Kvaser Signal Plot 1.2.0.
- **Demo and manual entry:** Try **Demo route**, or use **Manual coordinates** and **Plot point** to enter points in order.

## Smooth playback and route history

The extension pairs fresh latitude and longitude samples with matching or nearby measurement timestamps, up to 500 milliseconds apart. It remembers fixes received by the pane for the current measurement and displays up to 5,000 route points leading to the marker. A new measurement or a changed signal selection starts a new route.

**Smooth playback** uses the last two fixes and CanKing’s measurement clock to estimate marker movement. Estimated coordinates are labeled as such, reset to each new recorded fix, and are limited to at most one second of estimated movement. Estimation stops when the next fix is overdue.

Turn off **Smooth playback** to display recorded positions throughout playback. The route always comes from recorded fixes; estimated marker positions are not additional measured GPS fixes.

## Follow a Signal Plot cursor during replay

1. Add **Kvaser Signal Plot 1.2.0** to the same workspace. Open GPS Map before replaying so it can collect the route.
2. Pause Signal Plot and enable a time cursor.
3. Drag the cursor. GPS Map moves the marker to the last collected fix at or before that measurement time and displays the selected plot time in seconds.
4. If both cursors are visible, choose **Follow cursor** in GPS Map. If multiple Signal Plot panes are present, choose one using the **Signal Plot** selector.
5. Resume plotting to return to the latest GPS fix. While the plot is paused without a visible cursor, the map holds at the pause position.
6. Enable **Follow GPS** if you want the map to recenter as the marker moves.

GPS Map reads Signal Plot 1.2.0’s CanKing session data. A cursor drag may be followed by a short delay while CanKing saves the new position.

## Troubleshooting and limitations

**No basemap:** Check internet access and access to the selected map provider. Measurement replay does not remove the internet requirement for basemaps.

**No position or an incorrect location:** Check the selected latitude/longitude channels, signed decimal-degree decoding, and incoming GPS traffic. Confirm the timestamps allow samples to be paired.

**Missing earlier route:** The pane collects fixes it receives. Open GPS Map before replaying, and remember that a new measurement or signal selection starts a new route.

**Cursor does not move the marker:** Check that Signal Plot 1.2.0 is in the same workspace, paused, and has a visible time cursor. Verify the chosen plot pane and cursor, and allow time for the session state to update.

This is example software for self-service use. Validate coordinate decoding, timestamps, GPS quality, and map behavior for your application. Smooth marker movement is an estimate, not a measurement of the path between fixes. Map imagery and coordinate display alone do not establish positioning accuracy.

## Version 1.2.0

This package documents street/satellite mapping, decoded signal selection, route collection, smooth playback, Signal Plot 1.2.0 cursor integration, demo routes, and manual coordinate entry. A separate change-by-change release history was not included in the supplied package.

## Feedback and product support

Where enabled, use this repository’s **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, data source, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential routes, coordinates, databases, or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution, licensing, and map attribution

This repository distributes a built CanKing extension package. The extension’s package metadata is marked `UNLICENSED`; no open-source license for the extension or original development source project was supplied. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

The archive includes separate third-party license notices for Leaflet, React, and React DOM under `package/dist/third-party/`. These notices remain intact in the original download and do not change the extension’s own license designation.

Map rendering uses [Leaflet](https://leafletjs.com/). Street map data is © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Satellite imagery uses Esri World Imagery. Retain the map-provider attribution shown by the extension when displaying or sharing maps.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
