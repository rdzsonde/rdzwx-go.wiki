Welcome to the rdzwx-go wiki!

<div>
<table>
<tr><td><img style="float: left;" src="img/screen1.png" width="320"/>
<td>
<p>
  Basic usage:
  <ul> 
  <li> tap &#8982; for prediction (start: last RX) <br>
       hold &#8982; to show/hide prediction parameters
  <li> tap [i] to switch between show RX info / direction / hide
  <li> tap &#9635; to zoom to [GPS pos + last RX + prediction] 
  <li> hold <img src="img/ballon.png" width=20/> for context menu<br>
       <i>(prediction / zoom / external map / delete)</i>
  <li> tap <img src="img/landing.png" width=20/> for landing point info<br>
       hold for context menu <i>(zoom / external map)</i>
  <li> hold <img src="img/marker-icon.png" width=20/> for context menu <i>(zoom)</i>
  <li> tap green &#x2714;</span> for TTGO config web site<br>
       (discovered using mDNS)
  <li> Back button will force exit of application;
  <li> App put in background with TTGO connection:<br>
       will remain active (GPS, TTGO connection)
  <li>  App put in background without TTGO connection: <br>stop all activities
  </ul>
</td></tr>
<tr>
<td><img src="img/screen2.png" width="320"/></td>
<td><img src="img/screen3.png" width="320"/></td>
</tr>
<tr>
<td><img src="img/screen4.png" width="320"/></td>
<td>
Direction display:
<ul>
<li> North is always on top
<li> Red arrow points to sonde
<li> black rectangle is phone orientation (compass)
<li> small circle is walking direction from GPS<br>
   yellow: current, gray: no direction info from GPS
</ul>

Note:
<ul>
<li>Height on TTGO display is raw GPS ellipsoid height<br>(as received from radiosonde). 
<li> The app transforms this into EGM96 geoid height<br>(basically "height above mean sea level").
</ul>
</table>
</div>
