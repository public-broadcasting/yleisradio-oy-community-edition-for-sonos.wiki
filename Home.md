> [!CAUTION]
> With the Sonos update announced for May 7, 2024, as reported by <a href="https://www.theverge.com/2024/4/10/24125866/sonos-new-app-features">The Verge</a>, this integration will become obsolete.

# Yleisradio Oy (Community Edition) for Sonos

**Yleisradio Oy (Community Edition)** is a dedicated and thus alternative integration to existing solutions from radio station aggregators, such as TuneIn or Sonos Radio.

<img src="https://raw.githubusercontent.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/main/img/rte-radio-player-community-edition-demo.gif">

---

## Content

- [Installation](https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#installation)
- [Troubleshooting](https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#troubleshooting)
- [Frequently Asked Questions](https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#frequently-asked-questions)

---

## Installation

1.) Get the IP Address of one of your speakers

&nbsp;&nbsp; Sonos App for iOS/Android: `Settings` -> `System` -> `About My System`<br>
&nbsp;&nbsp; Sonos App for macOS: `Sonos` -> `About My System`<br>
&nbsp;&nbsp; Sonos App for Windows: `Help` -> `About My System`

<img src="https://raw.githubusercontent.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/main/img/about_my_system.jpg" alt="About My System" width="236" height="483">

In this example the IP Address of the speaker is `192.168.0.156`. For the following steps, replace the IP Address shown here with the IP Address shown in the app.

2.) Open the custom service descriptor page by opening the web address below with a web browser of your choice:

http://`192.168.0.156`:1400/customsd (Replace the IP Address shown here.)

3.) Fill out all fields as shown below:

**Tip:** For a better view download the <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/blob/main/customsd_setup.html" target="_blank">HTML file</a>.

&nbsp;&nbsp; 3.1 SID: Enter `255`<br>
&nbsp;&nbsp; ℹ️ If you already have a CustomSD, then switch to one of 240-253.<br>

&nbsp;&nbsp; 3.2 Service Name (leave blank to erase): Enter `Yleisradio Oy (CE)`<br>
&nbsp;&nbsp; ℹ️ You can also specify a name of your choice.

&nbsp;&nbsp; 3.3 Secure Endpoint URL: Enter `https://smapi.streamurl.link/public-broadcasting/fi_FI/`

&nbsp;&nbsp; 3.4 Polling interval (seconds): Enter `300`

&nbsp;&nbsp; 3.5 Authentication SOAP header policy: Choose `Anonymous`

&nbsp;&nbsp; 3.6a Strings table (optional) - Version: Enter `1`<br>
&nbsp;&nbsp; ⚠️ After an update, this number must be increased. (May differ from screenshot.)<br>
&nbsp;&nbsp; 3.6b Strings table (optional) - Uri: Enter `https://smapi.streamurl.link/public-broadcasting/fi_FI/manifest1.json`

&nbsp;&nbsp; 3.7  Container Type: Choose `Music Service`

&nbsp;&nbsp; 3.8  Capabilities - Search: Check the option `Search`

&nbsp;&nbsp; 3.9  Capabilities - Playback event logging during track play: Check the option `Playback event logging during track play`

&nbsp;&nbsp; 3.10  Capabilities - Account logging: Check the option `Account logging`

&nbsp;&nbsp; 3.11a  Capabilities - Extended Metadata: Check the option `Extended Metadata (More Menu, Info & Options)`<br>
&nbsp;&nbsp; 3.11b  Capabilities - Extended Metadata: Check the option `Extended Metadata for radios ("program") and streams ("stream") to support Info View. Requires Extended Metadata Capability.` 

&nbsp;&nbsp; 3.12  Capabilities - Support manifest file: Check the option `Support manifest file`

Press the `submit` button after you have filled in the fields.

The settings should look like this screenshot:

<img src="https://raw.githubusercontent.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/main/img/customsd_setup.jpg" alt="About My System" width="519" height="445">

4.) Add the service as a music service

You will notice that you now have an additional music service to choose from.

<img src="https://raw.githubusercontent.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/main/img/music_service_list.jpg" alt="About My System" width="236" height="483">

<a href="https://support.sonos.com/article/add-a-music-service-to-sonos" target="_blank">Add</a> **Yleisradio Oy (Community Edition)** as a usual <a href="https://support.sonos.com/article/add-a-music-service-to-sonos" target="_blank">music service</a> to your system.

---

## Troubleshooting

#### When I select Yleisradio Oy (Community Edition) I get the error message "Unable to Browse".

- The management of stream URLs and the API behind it is subject to constant changes that require adjustments. Certain changes require a re-run of the <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#installation" target="_blank">setup</a> via the <a href="https://developer.sonos.com/build/content-service-get-started/test-your-content-service/#Test-your-service-on-Sonos-with-Custom-SD" target="_blank">custom service descriptor page CustomSD</a> with manual increment of the version number. While this happens automatically in the background for common music services, custom services require manual adjustments.
  
  Please run the <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#installation" target="_blank">installation</a> again and make sure that the version in step 3.6a matches the release number.

<img title="" src="https://raw.githubusercontent.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/main/img/release_number.jpg" alt="Release Number">

#### I have a station from Yleisradio Oy (Community Edition) saved in my favorites that suddenly won't play anymore.

- Test if the affected radio station is playable via the usual search and browse function.
  
  - If via search/browse the playback was **successful**, then delete the affected station from your favorites and add it again.
  
  - If via search/browse the playback was **<u>not</u>** **successful**, please report it through this <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/issues/new" target="_blank">link</a>. 

#### I have a station from Yleisradio Oy (Community Edition) set up as an alarm and recently I have been woken up only with a chime instead of music.

- Test if the affected radio station is playable via the usual search and browse function.
  
  - If via search/browse the playback was **successful**, then replace the affected station from your alarm with a station from an <a href="https://support.sonos.com/services" target="_blank">official service</a>.
    
    - If the alarm works with a station from an <a href="https://support.sonos.com/services" target="_blank">official service</a>, retry by adjusting the alarm with the desired station.
    
    - If the alarm still fails, then you are experiencing an issue that is not based on the Yleisradio Oy (Community Edition). In this case get in touch with the <a href="https://en.community.sonos.com/search?q=alarm%20chime" target="_blank">Sonos Community</a> in order to get help.
  
  - If via search/browse the playback was **<u>not</u>** **successful**, please report it through this <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/issues/new" target="_blank">link</a>.

---

## Frequently Asked Questions

#### Does Yleisradio Oy (Community Edition) work with voice services like Amazon Alexa, Google Assistant or Sonos Voice?

- Yleisradio Oy (Community Edition) has no association with Sonos, so it must be integrated through the <a href="https://developer.sonos.com/build/content-service-get-started/test-your-content-service/#Test-your-service-on-Sonos-with-Custom-SD" target="_blank">custom service descriptor page (CustomSD)</a>. This makes the integration self-contained and does not use any cloud-based services from Sonos. As there is no partnership, features like Voice Services cannot be integrated.
  
  The development of an Amazon Skills or Google Action is not planned.

#### There are several radio stations missing in Yleisradio Oy (Community Edition). Can the missing ones be added?

- Feel free to report missing live station through this <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/issues/new" target="_blank">link</a> when missing or non-functional. Requests for private operate radio stations or podcast will not be considered.

#### Can you assign a service logo to the Yleisradio Oy (Community Edition) integration?

- This option is not available for custom integrations.

#### I have found a bug or there is a problem with Yleisradio Oy (Community Edition), who do I contact?

- If you have found an error, please consult the <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#troubleshooting" target="_blank">Troubleshooting</a> section first. If the error is not listed there, report it through this <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/issues/new" target="_blank">link</a>. Please **<u>do not</u>** contact Yle (Yleisradio Oy) and/or Sonos support. They will not be able to help you in any case.

#### How do I delete Yleisradio Oy (Community Edition) from my Sonos?

- First, remove the Yleisradio Oy (Community Edition) as you would do with any regular music service. Use this <a href="https://support.sonos.com/article/remove-a-music-service-account-from-sonos" target="_blank">Article</a> for assistance. 

- Second, run the <a href="https://github.com/public-broadcasting/yleisradio-oy-community-edition-for-sonos/wiki#installation" target="_blank">installation</a> procedure again with the difference that you leave <u>all</u> fields blank. If you have previously customized the SID (Step 1), you must do so before submitting the blank form.

- Optional: Stations that were previously saved in the Sonos Favorites/Alarms must be removed manually. This does not happen automatically.

---

This project is not affiliated with the <a href="https://areena.yle.fi/podcastit/kanavat">Yleisradio Oy</a> or <a href="https://www.sonos.com/">Sonos</a>.

All mentioned trademarks are the property of their respective owners.