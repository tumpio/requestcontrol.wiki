<p>This page includes links for testing redirection filtering and URL parameters trimming.

Thanks @Faberman for creating this test page!

<p>Testing tools: <a href="https://addons.mozilla.org/firefox/addon/httpfox/">HttpFox</a>, <a href="http://www.telerik.com/fiddler/">Fiddler</a>, <a href="https://developer.mozilla.org/docs/Tools/Network_Monitor">Firefox Network Monitor</a>, <a href="https://www.wireshark.org/">WireShark</a></p>

<p style="font-variant: small-caps; font-weight: bold;">redirection without parameters</p>
<table class="links">
<tbody>
<tr>
<td>1</td>
<td>
<a href="https://steamcommunity.com/linkfilter/?url=https://addons.mozilla.org/">https://steamcommunity.com/linkfilter/?url=https://addons.mozilla.org/</a><br /><strong>Pattern:</strong> <code>steamcommunity.com</code> <code>linkfilter/?url=*</code><br /><strong>Target URL:</strong> https://addons.mozilla.org/
</td>
</tr>
<tr>
<td>2</td>
<td><a href="https://outgoing.prod.mozaws.net/v1/ca408bc92003166eec54f20e68d7c771ae749b005b72d054ada33f0ef261367d/https%3A//github.com/tumpio/requestcontrol">https://outgoing.prod.mozaws.net/v1/ca408bc92003166eec54f20e68d7c771ae749b005b72d054ada33f0ef261367d/https%3A//github.com/tumpio/requestcontrol</a><br /><strong>Pattern:</strong> <code>outgoing.prod.mozaws.net</code> <code>*</code><br /><strong>Target URL:</strong> https://github.com/tumpio/requestcontrol</td>
</tr>
<tr>
<td>3</td>
<td><a href="http://www.deviantart.com/users/outgoing?http://foobar2000.org">http://www.deviantart.com/users/outgoing?http://foobar2000.org</a><br /><strong>Pattern:</strong><code>*.deviantart.com</code> <code>*outgoing?*</code><br /><strong>Target URL:</strong> https://foobar2000.org</td>
</tr>
<tr>
<td>4</td>
<td><a href="https://www.site2.com/chrome/?i-would-rather-use-firefox=https%3A%2F%2Fwww.mozilla.org/">https://www.site2.com/chrome/?i-would-rather-use-firefox=https%3A%2F%2Fwww.mozilla.org/</a><br /><strong>Pattern:</strong> <code>www.site2.com</code> <code>*?*=*</code><br /><strong>Target URL:</strong> https://www.mozilla.org/</td>
</tr>
</tbody>
</table>
<p style="font-variant: small-caps; font-weight: bold;">redirection with parameters</p>
<table class="links">
<tbody>
<tr>
<td>5</td>
<td><a href="https://site.com/away.php?to=https://github.com&amp;cc_key=">https://site.com/away.php?to=https://github.com&amp;cc_key=</a><br /><strong>Pattern:</strong><code>*.site.com</code> <code>*?to=*</code><br /><strong>Target URL:</strong> https://github.com</td>
</tr>
<tr>
<td>6</td>
<td><a href="https://www.google.com/url?sa=t&amp;rct=j&amp;q=&amp;esrc=s&amp;source=web&amp;cd=1&amp;ved=0ahUKEwiGvaeL1-HTAhUBP5oKHfDoDqQQFggrMAA&amp;url=https%3A%2F%2Faddons.mozilla.org%2F&amp;usg=AFQjCNGoTdPVJJYDmaDkKoFSpuasv6HVCg&amp;cad=rjt">https://www.google.com/url?sa=t&amp;rct=j&amp;q=&amp;esrc=s&amp;source=web&amp;cd=1&amp;ved=0ahUKEwiGvaeL1-HTAhUBP5oKHfDoDqQQFggrMAA&amp;url=https%3A%2F%2Faddons.mozilla.org%2F&amp;usg=AFQjCNGoTdPVJJYDmaDkKoFSpuasv6HVCg&amp;cad=rjt</a><br /><strong>Pattern:</strong><code>*.google.*</code> <code>url?*</code><br /><strong>Target URL:</strong> https://addons.mozilla.org/</td>
</tr>
<tr>
<td>7</td>
<td><a href="https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.fsf.org%2Fcampaigns%2F&amp;h=ATP1kf98S0FxqErjoW8VmdSllIp4veuH2_m1jl69sEEeLzUXbkNXrVnzRMp65r5vf21LJGTgJwR2b66m97zYJoXx951n-pr4ruS1osMvT2c9ITsplpPU37RlSqJsSgba&amp;s=1">https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.fsf.org%2Fcampaigns%2F&amp;h=ATP1kf98S0FxqErjoW8VmdSllIp4veuH2_m1jl69sEEeLzUXbkNXrVnzRMp65r5vf21LJGTgJwR2b66m97zYJoXx951n-pr4ruS1osMvT2c9ITsplpPU37RlSqJsSgba&amp;s=1</a><br /><strong>Pattern:</strong><code>l.facebook.com</code> <code>*u=*</code><br /><strong>Target URL:</strong> https://www.fsf.org/campaigns/</td>
</tr>
<tr>
<td>8</td>
<td><a href="https://out.reddit.com/t3_5pq7qd?url=https%3A%2F%2Finternethealthreport.org%2Fv01%2F&amp;token=AQAAZV6JWHBBnIcVjV1wvxVg5gKyCQQSdUhGIvuEUmdPZhxhm8kH&amp;app_name=reddit.com">https://out.reddit.com/t3_5pq7qd?url=https%3A%2F%2Finternethealthreport.org%2Fv01%2F&amp;token=AQAAZV6JWHBBnIcVjV1wvxVg5gKyCQQSdUhGIvuEUmdPZhxhm8kH&amp;app_name=reddit.com</a><br /><strong>Pattern:</strong> <code>out.reddit.com</code> <code>*url=*</code><br /><strong>Target URL:</strong> https://internethealthreport.org/v01/</td>
</tr>
<tr>
<td>9</td>
<td><a href="http://site3.com/?r=https%3A%2F%2Fwww.yr.no%2Fplace%2FNorway%2FNordland%2FBr%C3%B8nn%C3%B8y%2FBr%C3%B8nn%C3%B8ysund%2Fhour_by_hour.html?key=ms&amp;ww=51802">http://site3.com/?r=https%3A%2F%2Fwww.yr.no%2Fplace%2FNorway%2FNordland%2FBr%C3%B8nn%C3%B8y%2FBr%C3%B8nn%C3%B8ysund%2Fhour_by_hour.html?key=ms&amp;ww=51802</a><br /><strong>Pattern:</strong> <code>site3.com</code> <code>?r=*</code><br /><strong>Target URL:</strong> https://www.yr.no/place/Norway/Nordland/Br&oslash;nn&oslash;y/Br&oslash;nn&oslash;ysund/hour_by_hour.html</td>
</tr>
</tbody>
</table>
<p style="font-variant: small-caps; font-weight: bold;">no redirection, only parameters</p>
<table class="links">
<tbody>
<tr>
<td>10</td>
<td><a href="https://www.amazon.com/AmazonBasics-Type-C-USB-Male-Cable/dp/B01GGKYQ02/ref=sr_1_1?s=amazonbasics&amp;srs=10112675011&amp;ie=UTF8&amp;qid=1489067885&amp;sr=8-1&amp;keywords=usb-c">https://www.amazon.com/AmazonBasics-Type-C-USB-Male-Cable/dp/B01GGKYQ02/ref=sr_1_1?s=amazonbasics&amp;srs=10112675011&amp;ie=UTF8&amp;qid=1489067885&amp;sr=8-1&amp;keywords=usb-c</a><br /><strong>Pattern:</strong><code>*.amazon.com</code> <code>*</code><br /><strong>Regex:</strong> <code class="regex">{href/(.*?)ref=.*/$1}</code><br /><strong>Target URL:</strong> https://www.amazon.com/AmazonBasics-Type-C-USB-Male-Cable/dp/B01GGKYQ02/</td>
</tr>
<tr>
<td>11</td>
<td><a href="https://www.ghacks.net/2017/04/30/firefox-nightly-marks-legacy-add-ons/?utm_source=feedburner&amp;utm_medium=feed">https://www.ghacks.net/2017/04/30/firefox-nightly-marks-legacy-add-ons/?utm_source=feedburner&amp;utm_medium=feed</a><br /><strong>URL parameters:</strong> <code class="param">utm_source, utm_medium</code><br /><strong>Target URL:</strong> https://www.ghacks.net/2017/04/30/firefox-nightly-marks-legacy-add-ons/</td>
</tr>
<tr>
<td>12</td>
<td><a href="https://www.aliexpress.com/item/Xiaomi-Mini-Router-2-4GHz-5GHz-Dual-Band-Max-1167Mbps-Support-Wifi-802-11ac-Xiaomi-Mi/32773978417.html?ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10068_436_10136_10137_10157_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10169_10147_10052_10053_10142_10107_10050_10051_9985_10084_10083_10080_10082_10081_10110_10111_10112_10113_10114_10181_10183_10182_10078_10079_10073_10070_10123-9985,searchweb201603_2,ppcSwitch_5&amp;btsid=3f9443f8-38ad-472c-b6a6-00b8a3db74a3&amp;algo_expid=8f505cf2-0671-4c52-b976-d7a3169da8bc-6&amp;algo_pvid=8f505cf2-0671-4c52-b976-d7a3169da8bc">https://www.aliexpress.com/item/Xiaomi-Mini-Router-2-4GHz-5GHz-Dual-Band-Max-1167Mbps-Support-Wifi-802-11ac-Xiaomi-Mi/32773978417.html?ws_ab_test=searchweb0_0,searchweb201602_3_10152_10065_10151_10068_436_10136_10137_10157_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10169_10147_10052_10053_10142_10107_10050_10051_9985_10084_10083_10080_10082_10081_10110_10111_10112_10113_10114_10181_10183_10182_10078_10079_10073_10070_10123-9985,searchweb201603_2,ppcSwitch_5&amp;btsid=3f9443f8-38ad-472c-b6a6-00b8a3db74a3&amp;algo_expid=8f505cf2-0671-4c52-b976-d7a3169da8bc-6&amp;algo_pvid=8f505cf2-0671-4c52-b976-d7a3169da8bc</a><br /><strong>URL parameters:</strong> <code class="param">ws_ab_test, btsid, algo_expid, algo_pvid</code><br /><strong>Target URL:</strong> https://www.aliexpress.com/item/Xiaomi-Mini-Router-2-4GHz-5GHz-Dual-Band-Max-1167Mbps-Support-Wifi-802-11ac-Xiaomi-Mi/32773978417.html</td>
</tr>
<tr>
<td>13</td>
<td><a href="http://forums.mozillazine.org/viewtopic.php?sid=6fa91cda58212e7e869dc2022b9e6217&amp;f=48&amp;t=1920191">http://forums.mozillazine.org/viewtopic.php?sid=6fa91cda58212e7e869dc2022b9e6217&amp;f=48&amp;t=1920191</a><br /><a href="http://forums.mozillazine.org/viewtopic.php?f=48&amp;sid=6fa91cda58212e7e869dc2022b9e6217&amp;t=1920191">http://forums.mozillazine.org/viewtopic.php?f=48&amp;sid=6fa91cda58212e7e869dc2022b9e6217&amp;t=1920191</a><br /><a href="http://forums.mozillazine.org/viewtopic.php?f=48&amp;t=1920191&amp;sid=6fa91cda58212e7e869dc2022b9e6217">http://forums.mozillazine.org/viewtopic.php?f=48&amp;t=1920191&amp;sid=6fa91cda58212e7e869dc2022b9e6217</a><br /><strong>URL parameters:</strong> <code class="param">sid</code><br /><strong>Target URL:</strong> http://forums.mozillazine.org/viewtopic.php?f=48&amp;t=1920191</td>
</tr>
</tbody>
</table>
<p style="font-variant: small-caps; font-weight: bold;">misc.</p>
<table class="links">
<tbody>
<tr>
<td>14</td>
<td><a href="https://www.dropbox.com/s/vm2mh2lkwsug4gt/rick_morty_at.png?dl=0">https://www.dropbox.com/s/vm2mh2lkwsug4gt/rick_morty_at.png?dl=0</a><br /><strong>Pattern:</strong><code>*.dropbox.com</code> <code>*</code><br /><strong>Regex:</strong> <code class="regex">{href/^https?:\/\/www\.dropbox\.com(\/s\/.+\/.+)\?dl=\d$/https://dl.dropboxusercontent.com$1}</code><br /><strong>Target URL:</strong> https://dl.dropboxusercontent.com/s/vm2mh2lkwsug4gt/rick_morty_at.png</td>
</tr>
</tbody>
</table>