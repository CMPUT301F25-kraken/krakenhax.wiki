## UML Diagram:
<?xml version="1.0" encoding="UTF-8" standalone="no"?><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentStyleType="text/css" height="2141px" preserveAspectRatio="none" style="width:2368px;height:2141px;background:#FFFFFF;" version="1.1" viewBox="0 0 2368 2141" width="2368px" zoomAndPan="magnify"><defs/><g><!--MD5=[7b57f7066b803747d2119f99dd1555d4]
class Profile--><g id="elem_Profile"><rect codeLine="7" fill="#F1F1F1" height="406.5313" id="Profile" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="353" x="1248.73" y="1488"/><ellipse cx="1399.98" cy="1504" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1402.9488,1509.6406 Q1402.3706,1509.9375 1401.73,1510.0781 Q1401.0894,1510.2344 1400.3863,1510.2344 Q1397.8863,1510.2344 1396.5581,1508.5938 Q1395.2456,1506.9375 1395.2456,1503.8125 Q1395.2456,1500.6875 1396.5581,1499.0313 Q1397.8863,1497.375 1400.3863,1497.375 Q1401.0894,1497.375 1401.73,1497.5313 Q1402.3863,1497.6875 1402.9488,1497.9844 L1402.9488,1500.7031 Q1402.3238,1500.125 1401.73,1499.8594 Q1401.1363,1499.5781 1400.5113,1499.5781 Q1399.1675,1499.5781 1398.48,1500.6563 Q1397.7925,1501.7188 1397.7925,1503.8125 Q1397.7925,1505.9063 1398.48,1506.9844 Q1399.1675,1508.0469 1400.5113,1508.0469 Q1401.1363,1508.0469 1401.73,1507.7813 Q1402.3238,1507.5 1402.9488,1506.9219 L1402.9488,1509.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="42" x="1420.48" y="1508.8467">Profile</text><line style="stroke:#181818;stroke-width:0.5;" x1="1249.73" x2="1600.73" y1="1520" y2="1520"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="70" x="1254.73" y="1536.9951">-id : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="128" x="1254.73" y="1553.292">-username : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="94" x="1254.73" y="1569.5889">-email : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="158" x="1254.73" y="1585.8857">-phoneNumber : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="341" x="1254.73" y="1602.1826">-type : String          ' "Admin", "Organizer", "Entrant"</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="213" x="1254.73" y="1618.4795">-notificationsEnabled : boolean</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="117" x="1254.73" y="1634.7764">-latitude : double</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="131" x="1254.73" y="1651.0732">-longitude : double</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="154" x="1254.73" y="1667.3701">-history : List&lt;Action&gt;</text><line style="stroke:#181818;stroke-width:0.5;" x1="1249.73" x2="1600.73" y1="1674.6719" y2="1674.6719"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="112" x="1254.73" y="1691.667">+getID() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="169" x="1254.73" y="1707.9639">+getUsername() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="134" x="1254.73" y="1724.2607">+getEmail() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="198" x="1254.73" y="1740.5576">+getPhoneNumber() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="132" x="1254.73" y="1756.8545">+getType() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="242" x="1254.73" y="1773.1514">+isNotificationsEnabled() : boolean</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="155" x="1254.73" y="1789.4482">+setUsername(String)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="120" x="1254.73" y="1805.7451">+setEmail(String)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="184" x="1254.73" y="1822.042">+setPhoneNumber(String)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="240" x="1254.73" y="1838.3389">+setNotificationsEnabled(boolean)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="147" x="1254.73" y="1854.6357">+setLatitude(double)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="161" x="1254.73" y="1870.9326">+setLongitude(double)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="161" x="1254.73" y="1887.2295">+updateHistory(Action)</text></g><!--MD5=[f8e7078f77c005d15b486c0c98deb1e6]
class Action--><g id="elem_Action"><rect codeLine="32" fill="#F1F1F1" height="162.0781" id="Action" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="213" x="1318.73" y="1972"/><ellipse cx="1399.48" cy="1988" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1402.4488,1993.6406 Q1401.8706,1993.9375 1401.23,1994.0781 Q1400.5894,1994.2344 1399.8863,1994.2344 Q1397.3863,1994.2344 1396.0581,1992.5938 Q1394.7456,1990.9375 1394.7456,1987.8125 Q1394.7456,1984.6875 1396.0581,1983.0313 Q1397.3863,1981.375 1399.8863,1981.375 Q1400.5894,1981.375 1401.23,1981.5313 Q1401.8863,1981.6875 1402.4488,1981.9844 L1402.4488,1984.7031 Q1401.8238,1984.125 1401.23,1983.8594 Q1400.6363,1983.5781 1400.0113,1983.5781 Q1398.6675,1983.5781 1397.98,1984.6563 Q1397.2925,1985.7188 1397.2925,1987.8125 Q1397.2925,1989.9063 1397.98,1990.9844 Q1398.6675,1992.0469 1400.0113,1992.0469 Q1400.6363,1992.0469 1401.23,1991.7813 Q1401.8238,1991.5 1402.4488,1990.9219 L1402.4488,1993.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="43" x="1419.98" y="1992.8467">Action</text><line style="stroke:#181818;stroke-width:0.5;" x1="1319.73" x2="1530.73" y1="2004" y2="2004"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="135" x="1324.73" y="2020.9951">-description : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="94" x="1324.73" y="2037.292">-value : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="109" x="1324.73" y="2053.5889">-eventId : String</text><line style="stroke:#181818;stroke-width:0.5;" x1="1319.73" x2="1530.73" y1="2060.8906" y2="2060.8906"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="201" x="1324.73" y="2077.8857">+Action(String, String, String)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="177" x="1324.73" y="2094.1826">+getDescription() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="136" x="1324.73" y="2110.4795">+getValue() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="149" x="1324.73" y="2126.7764">+getEventId() : String</text></g><!--MD5=[ac13618b1a974308c1f12eb6c57723dc]
class Event--><g id="elem_Event"><rect codeLine="42" fill="#F1F1F1" height="683.5781" id="Event" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="267" x="1092.73" y="697"/><ellipse cx="1202.48" cy="713" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1205.4488,718.6406 Q1204.8706,718.9375 1204.23,719.0781 Q1203.5894,719.2344 1202.8863,719.2344 Q1200.3863,719.2344 1199.0581,717.5938 Q1197.7456,715.9375 1197.7456,712.8125 Q1197.7456,709.6875 1199.0581,708.0313 Q1200.3863,706.375 1202.8863,706.375 Q1203.5894,706.375 1204.23,706.5313 Q1204.8863,706.6875 1205.4488,706.9844 L1205.4488,709.7031 Q1204.8238,709.125 1204.23,708.8594 Q1203.6363,708.5781 1203.0113,708.5781 Q1201.6675,708.5781 1200.98,709.6563 Q1200.2925,710.7188 1200.2925,712.8125 Q1200.2925,714.9063 1200.98,715.9844 Q1201.6675,717.0469 1203.0113,717.0469 Q1203.6363,717.0469 1204.23,716.7813 Q1204.8238,716.5 1205.4488,715.9219 L1205.4488,718.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="39" x="1222.98" y="717.8467">Event</text><line style="stroke:#181818;stroke-width:0.5;" x1="1093.73" x2="1358.73" y1="729" y2="729"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="70" x="1098.73" y="745.9951">-id : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="83" x="1098.73" y="762.292">-title : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="144" x="1098.73" y="778.5889">-eventDetails : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="112" x="1098.73" y="794.8857">-location : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="178" x="1098.73" y="811.1826">-categories : List&lt;String&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="211" x="1098.73" y="827.4795">-timeframe : List&lt;Timestamp&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="160" x="1098.73" y="843.7764">-dateTime : Timestamp</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="108" x="1098.73" y="860.0732">-radius : double</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="103" x="1098.73" y="876.3701">-poster : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="136" x="1098.73" y="892.667">-qrCodeURL : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="93" x="1098.73" y="908.9639">-orgId : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="183" x="1098.73" y="925.2607">-useGeolocation : boolean</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="112" x="1098.73" y="941.5576">-waitListCap : int</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="136" x="1098.73" y="957.8545">-winnerNumber : int</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="157" x="1098.73" y="974.1514">-waitList : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="159" x="1098.73" y="990.4482">-wonList : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="155" x="1098.73" y="1006.7451">-lostList : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="175" x="1098.73" y="1023.042">-cancelList : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="177" x="1098.73" y="1039.3389">-acceptList : List&lt;Profile&gt;</text><line style="stroke:#181818;stroke-width:0.5;" x1="1093.73" x2="1358.73" y1="1046.6406" y2="1046.6406"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="110" x="1098.73" y="1063.6357">+getId() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="127" x="1098.73" y="1079.9326">+getTitle() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="1098.73" y="1096.2295">+getLocation() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="184" x="1098.73" y="1112.5264">+getEventDetails() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="255" x="1098.73" y="1128.8232">+getTimeframe() : List&lt;Timestamp&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="202" x="1098.73" y="1145.1201">+getDateTime() : Timestamp</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="199" x="1098.73" y="1161.417">+getWaitList() : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="201" x="1098.73" y="1177.7139">+getWonList() : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="199" x="1098.73" y="1194.0107">+getLostList() : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="217" x="1098.73" y="1210.3076">+getCancelList() : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="218" x="1098.73" y="1226.6045">+getAcceptList() : List&lt;Profile&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="135" x="1098.73" y="1242.9014">+getOrgId() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="178" x="1098.73" y="1259.1982">+getWinnerNumber() : int</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="154" x="1098.73" y="1275.4951">+getWaitListCap() : int</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="224" x="1098.73" y="1291.792">+getUseGeolocation() : boolean</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="160" x="1098.73" y="1308.0889">+addToWaitList(Profile)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="203" x="1098.73" y="1324.3857">+removeFromWaitList(Profile)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="178" x="1098.73" y="1340.6826">+addToCancelList(Profile)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="179" x="1098.73" y="1356.9795">+addToAcceptList(Profile)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="216" x="1098.73" y="1373.2764">+drawLottery(List&lt;Profile&gt;, int)</text></g><!--MD5=[93df55591d31354df5088a70f9ebd34b]
class NotificationJ--><g id="elem_NotificationJ"><rect codeLine="84" fill="#F1F1F1" height="259.8594" id="NotificationJ" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="344" x="441.23" y="360"/><ellipse cx="569.48" cy="376" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M572.4488,381.6406 Q571.8706,381.9375 571.23,382.0781 Q570.5894,382.2344 569.8863,382.2344 Q567.3863,382.2344 566.0581,380.5938 Q564.7456,378.9375 564.7456,375.8125 Q564.7456,372.6875 566.0581,371.0313 Q567.3863,369.375 569.8863,369.375 Q570.5894,369.375 571.23,369.5313 Q571.8863,369.6875 572.4488,369.9844 L572.4488,372.7031 Q571.8238,372.125 571.23,371.8594 Q570.6363,371.5781 570.0113,371.5781 Q568.6675,371.5781 567.98,372.6563 Q567.2925,373.7188 567.2925,375.8125 Q567.2925,377.9063 567.98,378.9844 Q568.6675,380.0469 570.0113,380.0469 Q570.6363,380.0469 571.23,379.7813 Q571.8238,379.5 572.4488,378.9219 L572.4488,381.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="79" x="589.98" y="380.8467">NotificationJ</text><line style="stroke:#181818;stroke-width:0.5;" x1="442.23" x2="784.23" y1="392" y2="392"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="83" x="447.23" y="408.9951">-title : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="92" x="447.23" y="425.292">-body : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="168" x="447.23" y="441.5889">-timestamp : Timestamp</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="111" x="447.23" y="457.8857">-eventID : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="105" x="447.23" y="474.1826">-read : boolean</text><line style="stroke:#181818;stroke-width:0.5;" x1="442.23" x2="784.23" y1="481.4844" y2="481.4844"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="332" x="447.23" y="498.4795">-sender : String        ' profile ID (organizer/admin)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="269" x="447.23" y="514.7764">-recipient : String     ' profile ID (entrant)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="127" x="447.23" y="531.0732">+getTitle() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="133" x="447.23" y="547.3701">+getBody() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="148" x="447.23" y="563.667">+getSender() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="151" x="447.23" y="579.9639">+getEventID() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="163" x="447.23" y="596.2607">+getRecipient() : String</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="138" x="447.23" y="612.5576">+isRead() : boolean</text></g><!--MD5=[52eab5c5c139fb1eadaf5c374a3a71cd]
class NotifyUser--><g id="elem_NotifyUser"><rect codeLine="100" fill="#F1F1F1" height="113.1875" id="NotifyUser" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="276" x="1601.23" y="433.5"/><ellipse cx="1699.98" cy="449.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1702.9488,455.1406 Q1702.3706,455.4375 1701.73,455.5781 Q1701.0894,455.7344 1700.3863,455.7344 Q1697.8863,455.7344 1696.5581,454.0938 Q1695.2456,452.4375 1695.2456,449.3125 Q1695.2456,446.1875 1696.5581,444.5313 Q1697.8863,442.875 1700.3863,442.875 Q1701.0894,442.875 1701.73,443.0313 Q1702.3863,443.1875 1702.9488,443.4844 L1702.9488,446.2031 Q1702.3238,445.625 1701.73,445.3594 Q1701.1363,445.0781 1700.5113,445.0781 Q1699.1675,445.0781 1698.48,446.1563 Q1697.7925,447.2188 1697.7925,449.3125 Q1697.7925,451.4063 1698.48,452.4844 Q1699.1675,453.5469 1700.5113,453.5469 Q1701.1363,453.5469 1701.73,453.2813 Q1702.3238,453 1702.9488,452.4219 L1702.9488,455.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="70" x="1720.48" y="454.3467">NotifyUser</text><line style="stroke:#181818;stroke-width:0.5;" x1="1602.23" x2="1876.23" y1="465.5" y2="465.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="124" x="1607.23" y="482.4951">-context : Context</text><line style="stroke:#181818;stroke-width:0.5;" x1="1602.23" x2="1876.23" y1="489.7969" y2="489.7969"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="146" x="1607.23" y="506.792">+NotifyUser(Context)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="223" x="1607.23" y="523.0889">+sendNotification(Profile, String)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="264" x="1607.23" y="539.3857">+sendBroadcast(List&lt;Profile&gt;, String)</text></g><!--MD5=[5db00888549904919e3a09c35d77129e]
class MainActivity--><g id="elem_MainActivity"><rect codeLine="111" fill="#F1F1F1" height="113.1875" id="MainActivity" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="240" x="1986.23" y="88.5"/><ellipse cx="2062.48" cy="104.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M2065.4488,110.1406 Q2064.8706,110.4375 2064.23,110.5781 Q2063.5894,110.7344 2062.8863,110.7344 Q2060.3863,110.7344 2059.0581,109.0938 Q2057.7456,107.4375 2057.7456,104.3125 Q2057.7456,101.1875 2059.0581,99.5313 Q2060.3863,97.875 2062.8863,97.875 Q2063.5894,97.875 2064.23,98.0313 Q2064.8863,98.1875 2065.4488,98.4844 L2065.4488,101.2031 Q2064.8238,100.625 2064.23,100.3594 Q2063.6363,100.0781 2063.0113,100.0781 Q2061.6675,100.0781 2060.98,101.1563 Q2060.2925,102.2188 2060.2925,104.3125 Q2060.2925,106.4063 2060.98,107.4844 Q2061.6675,108.5469 2063.0113,108.5469 Q2063.6363,108.5469 2064.23,108.2813 Q2064.8238,108 2065.4488,107.4219 L2065.4488,110.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="79" x="2082.98" y="109.3467">MainActivity</text><line style="stroke:#181818;stroke-width:0.5;" x1="1987.23" x2="2225.23" y1="120.5" y2="120.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="142" x="1992.23" y="137.4951">-currentUser : Profile</text><line style="stroke:#181818;stroke-width:0.5;" x1="1987.23" x2="2225.23" y1="144.7969" y2="144.7969"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="86" x="1992.23" y="161.792">+onCreate()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="199" x="1992.23" y="178.0889">+createNotificationChannel()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="228" x="1992.23" y="194.3857">+requestNotificationPermission()</text></g><!--MD5=[2f83559f2d336a6176adedf007924bac]
class EventViewModel--><g id="elem_EventViewModel"><rect codeLine="118" fill="#F1F1F1" height="113.1875" id="EventViewModel" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="335" x="820.73" y="433.5"/><ellipse cx="927.48" cy="449.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M930.4488,455.1406 Q929.8706,455.4375 929.23,455.5781 Q928.5894,455.7344 927.8863,455.7344 Q925.3863,455.7344 924.0581,454.0938 Q922.7456,452.4375 922.7456,449.3125 Q922.7456,446.1875 924.0581,444.5313 Q925.3863,442.875 927.8863,442.875 Q928.5894,442.875 929.23,443.0313 Q929.8863,443.1875 930.4488,443.4844 L930.4488,446.2031 Q929.8238,445.625 929.23,445.3594 Q928.6363,445.0781 928.0113,445.0781 Q926.6675,445.0781 925.98,446.1563 Q925.2925,447.2188 925.2925,449.3125 Q925.2925,451.4063 925.98,452.4844 Q926.6675,453.5469 928.0113,453.5469 Q928.6363,453.5469 929.23,453.2813 Q929.8238,453 930.4488,452.4219 L930.4488,455.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="113" x="947.98" y="454.3467">EventViewModel</text><line style="stroke:#181818;stroke-width:0.5;" x1="821.73" x2="1154.73" y1="465.5" y2="465.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="281" x="826.73" y="482.4951">-downloadedBitmap : LiveData&lt;Bitmap&gt;</text><line style="stroke:#181818;stroke-width:0.5;" x1="821.73" x2="1154.73" y1="489.7969" y2="489.7969"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="207" x="826.73" y="506.792">+urlToBitmap(Context, String)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="323" x="826.73" y="523.0889">+getDownloadedBitmap() : LiveData&lt;Bitmap&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="190" x="826.73" y="539.3857">+clearDownloadedBitmap()</text></g><!--MD5=[3c69f78740819cbb33c56eee103286ad]
class ProfileViewModel--><g id="elem_ProfileViewModel"><rect codeLine="125" fill="#F1F1F1" height="80.5938" id="ProfileViewModel" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="306" x="1817.23" y="998.5"/><ellipse cx="1907.98" cy="1014.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1910.9488,1020.1406 Q1910.3706,1020.4375 1909.73,1020.5781 Q1909.0894,1020.7344 1908.3863,1020.7344 Q1905.8863,1020.7344 1904.5581,1019.0938 Q1903.2456,1017.4375 1903.2456,1014.3125 Q1903.2456,1011.1875 1904.5581,1009.5313 Q1905.8863,1007.875 1908.3863,1007.875 Q1909.0894,1007.875 1909.73,1008.0313 Q1910.3863,1008.1875 1910.9488,1008.4844 L1910.9488,1011.2031 Q1910.3238,1010.625 1909.73,1010.3594 Q1909.1363,1010.0781 1908.5113,1010.0781 Q1907.1675,1010.0781 1906.48,1011.1563 Q1905.7925,1012.2188 1905.7925,1014.3125 Q1905.7925,1016.4063 1906.48,1017.4844 Q1907.1675,1018.5469 1908.5113,1018.5469 Q1909.1363,1018.5469 1909.73,1018.2813 Q1910.3238,1018 1910.9488,1017.4219 L1910.9488,1020.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="116" x="1928.48" y="1019.3467">ProfileViewModel</text><line style="stroke:#181818;stroke-width:0.5;" x1="1818.23" x2="2122.23" y1="1030.5" y2="1030.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="254" x="1823.23" y="1047.4951">-profileList : LiveData&lt;List&lt;Profile&gt;&gt;</text><line style="stroke:#181818;stroke-width:0.5;" x1="1818.23" x2="2122.23" y1="1054.7969" y2="1054.7969"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="294" x="1823.23" y="1071.792">+getProfileList() : LiveData&lt;List&lt;Profile&gt;&gt;</text></g><!--MD5=[c5c3e04de4bc8a398ef652620003513c]
class EventsFragment--><g id="elem_EventsFragment"><rect codeLine="134" fill="#F1F1F1" height="145.7813" id="EventsFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="196" x="74.23" y="72"/><ellipse cx="112.18" cy="88" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M115.1488,93.6406 Q114.5706,93.9375 113.93,94.0781 Q113.2894,94.2344 112.5863,94.2344 Q110.0863,94.2344 108.7581,92.5938 Q107.4456,90.9375 107.4456,87.8125 Q107.4456,84.6875 108.7581,83.0313 Q110.0863,81.375 112.5863,81.375 Q113.2894,81.375 113.93,81.5313 Q114.5863,81.6875 115.1488,81.9844 L115.1488,84.7031 Q114.5238,84.125 113.93,83.8594 Q113.3363,83.5781 112.7113,83.5781 Q111.3675,83.5781 110.68,84.6563 Q109.9925,85.7188 109.9925,87.8125 Q109.9925,89.9063 110.68,90.9844 Q111.3675,92.0469 112.7113,92.0469 Q113.3363,92.0469 113.93,91.7813 Q114.5238,91.5 115.1488,90.9219 L115.1488,93.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="113" x="131.28" y="92.8467">EventsFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="75.23" x2="269.23" y1="104" y2="104"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="80.23" y="120.9951">-db : FirebaseFirestore</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="166" x="80.23" y="137.292">-eventList : List&lt;Event&gt;</text><line style="stroke:#181818;stroke-width:0.5;" x1="75.23" x2="269.23" y1="144.5938" y2="144.5938"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="80.23" y="161.5889">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="169" x="80.23" y="177.8857">+startFirestoreListener()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="184" x="80.23" y="194.1826">+startNotificationListener()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="176" x="80.23" y="210.4795">+navigateToEvent(Event)</text></g><!--MD5=[bd83c5a2eb5b30bc2664b93289fdb99f]
class EventFragment--><g id="elem_EventFragment"><rect codeLine="143" fill="#F1F1F1" height="276.1563" id="EventFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="262" x="1572.23" y="7"/><ellipse cx="1646.48" cy="23" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1649.4488,28.6406 Q1648.8706,28.9375 1648.23,29.0781 Q1647.5894,29.2344 1646.8863,29.2344 Q1644.3863,29.2344 1643.0581,27.5938 Q1641.7456,25.9375 1641.7456,22.8125 Q1641.7456,19.6875 1643.0581,18.0313 Q1644.3863,16.375 1646.8863,16.375 Q1647.5894,16.375 1648.23,16.5313 Q1648.8863,16.6875 1649.4488,16.9844 L1649.4488,19.7031 Q1648.8238,19.125 1648.23,18.8594 Q1647.6363,18.5781 1647.0113,18.5781 Q1645.6675,18.5781 1644.98,19.6563 Q1644.2925,20.7188 1644.2925,22.8125 Q1644.2925,24.9063 1644.98,25.9844 Q1645.6675,27.0469 1647.0113,27.0469 Q1647.6363,27.0469 1648.23,26.7813 Q1648.8238,26.5 1649.4488,25.9219 L1649.4488,28.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="105" x="1666.98" y="27.8467">EventFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="1573.23" x2="1833.23" y1="39" y2="39"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="96" x="1578.23" y="55.9951">-event : Event</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="142" x="1578.23" y="72.292">-currentUser : Profile</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="1578.23" y="88.5889">-db : FirebaseFirestore</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="159" x="1578.23" y="104.8857">-timerHandler : Handler</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="175" x="1578.23" y="121.1826">-tvWaitlistEntry : TextView</text><line style="stroke:#181818;stroke-width:0.5;" x1="1573.23" x2="1833.23" y1="128.4844" y2="128.4844"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="1578.23" y="145.4795">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="126" x="1578.23" y="161.7764">+updateButtons()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="94" x="1578.23" y="178.0732">+joinWaitlist()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="202" x="1578.23" y="194.3701">+getLocationAndJoinWaitlist()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="183" x="1578.23" y="210.667">+updateEventInFirestore()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="117" x="1578.23" y="226.9639">+setWaitlistInfo()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="250" x="1578.23" y="243.2607">+setRegistrationDeadline(TextView)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="178" x="1578.23" y="259.5576">+setEventDate(TextView)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="169" x="1578.23" y="275.8545">+startFirestoreListener()</text></g><!--MD5=[766f4f4a7e09554bba6bcfa27ad3a1c7]
class MyEventDetailsFragment--><g id="elem_MyEventDetailsFragment"><rect codeLine="160" fill="#F1F1F1" height="129.4844" id="MyEventDetailsFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="234" x="305.23" y="80.5"/><ellipse cx="334.18" cy="96.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M337.1488,102.1406 Q336.5706,102.4375 335.93,102.5781 Q335.2894,102.7344 334.5863,102.7344 Q332.0863,102.7344 330.7581,101.0938 Q329.4456,99.4375 329.4456,96.3125 Q329.4456,93.1875 330.7581,91.5313 Q332.0863,89.875 334.5863,89.875 Q335.2894,89.875 335.93,90.0313 Q336.5863,90.1875 337.1488,90.4844 L337.1488,93.2031 Q336.5238,92.625 335.93,92.3594 Q335.3363,92.0781 334.7113,92.0781 Q333.3675,92.0781 332.68,93.1563 Q331.9925,94.2188 331.9925,96.3125 Q331.9925,98.4063 332.68,99.4844 Q333.3675,100.5469 334.7113,100.5469 Q335.3363,100.5469 335.93,100.2813 Q336.5238,100 337.1488,99.4219 L337.1488,102.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="171" x="351.28" y="101.3467">MyEventDetailsFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="306.23" x2="538.23" y1="112.5" y2="112.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="96" x="311.23" y="129.4951">-event : Event</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="311.23" y="145.792">-db : FirebaseFirestore</text><line style="stroke:#181818;stroke-width:0.5;" x1="306.23" x2="538.23" y1="153.0938" y2="153.0938"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="311.23" y="170.0889">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="102" x="311.23" y="186.3857">+drawLottery()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="222" x="311.23" y="202.6826">+updateEventInFirestore(Event)</text></g><!--MD5=[47bcdfb8d3fa62cbd88ca95695ab78fb]
class EntrantInfoFragment--><g id="elem_EntrantInfoFragment"><rect codeLine="168" fill="#F1F1F1" height="162.0781" id="EntrantInfoFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="188" x="1339.23" y="64"/><ellipse cx="1360.98" cy="80" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1363.9488,85.6406 Q1363.3706,85.9375 1362.73,86.0781 Q1362.0894,86.2344 1361.3863,86.2344 Q1358.8863,86.2344 1357.5581,84.5938 Q1356.2456,82.9375 1356.2456,79.8125 Q1356.2456,76.6875 1357.5581,75.0313 Q1358.8863,73.375 1361.3863,73.375 Q1362.0894,73.375 1362.73,73.5313 Q1363.3863,73.6875 1363.9488,73.9844 L1363.9488,76.7031 Q1363.3238,76.125 1362.73,75.8594 Q1362.1363,75.5781 1361.5113,75.5781 Q1360.1675,75.5781 1359.48,76.6563 Q1358.7925,77.7188 1358.7925,79.8125 Q1358.7925,81.9063 1359.48,82.9844 Q1360.1675,84.0469 1361.5113,84.0469 Q1362.1363,84.0469 1362.73,83.7813 Q1363.3238,83.5 1363.9488,82.9219 L1363.9488,85.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="141" x="1376.48" y="84.8467">EntrantInfoFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="1340.23" x2="1526.23" y1="96" y2="96"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="96" x="1345.23" y="112.9951">-event : Event</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="1345.23" y="129.292">-db : FirebaseFirestore</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="161" x="1345.23" y="145.5889">-selectedGroup : String</text><line style="stroke:#181818;stroke-width:0.5;" x1="1340.23" x2="1526.23" y1="152.8906" y2="152.8906"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="1345.23" y="169.8857">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="124" x="1345.23" y="186.1826">+loadEntrantList()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="176" x="1345.23" y="202.4795">+sendGroupNotification()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="166" x="1345.23" y="218.7764">+removeEntrant(Profile)</text></g><!--MD5=[8fceb785b79b717ddbb3f6ac42d60093]
class NotificationFragment--><g id="elem_NotificationFragment"><rect codeLine="178" fill="#F1F1F1" height="129.4844" id="NotificationFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="239" x="987.73" y="80.5"/><ellipse cx="1031.98" cy="96.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1034.9488,102.1406 Q1034.3706,102.4375 1033.73,102.5781 Q1033.0894,102.7344 1032.3863,102.7344 Q1029.8863,102.7344 1028.5581,101.0938 Q1027.2456,99.4375 1027.2456,96.3125 Q1027.2456,93.1875 1028.5581,91.5313 Q1029.8863,89.875 1032.3863,89.875 Q1033.0894,89.875 1033.73,90.0313 Q1034.3863,90.1875 1034.9488,90.4844 L1034.9488,93.2031 Q1034.3238,92.625 1033.73,92.3594 Q1033.1363,92.0781 1032.5113,92.0781 Q1031.1675,92.0781 1030.48,93.1563 Q1029.7925,94.2188 1029.7925,96.3125 Q1029.7925,98.4063 1030.48,99.4844 Q1031.1675,100.5469 1032.5113,100.5469 Q1033.1363,100.5469 1033.73,100.2813 Q1034.3238,100 1034.9488,99.4219 L1034.9488,102.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="142" x="1052.48" y="101.3467">NotificationFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="988.73" x2="1225.73" y1="112.5" y2="112.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="227" x="993.73" y="129.4951">-notifications : List&lt;NotificationJ&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="993.73" y="145.792">-db : FirebaseFirestore</text><line style="stroke:#181818;stroke-width:0.5;" x1="988.73" x2="1225.73" y1="153.0938" y2="153.0938"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="993.73" y="170.0889">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="135" x="993.73" y="186.3857">+loadNotifications()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="176" x="993.73" y="202.6826">+openEvent(NotificationJ)</text></g><!--MD5=[d38b5570d0976c345c411de84aa2bcc2]
class AdminListFragment--><g id="elem_AdminListFragment"><rect codeLine="186" fill="#F1F1F1" height="113.1875" id="AdminListFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="239" x="608.73" y="88.5"/><ellipse cx="657.98" cy="104.5" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M660.9488,110.1406 Q660.3706,110.4375 659.73,110.5781 Q659.0894,110.7344 658.3863,110.7344 Q655.8863,110.7344 654.5581,109.0938 Q653.2456,107.4375 653.2456,104.3125 Q653.2456,101.1875 654.5581,99.5313 Q655.8863,97.875 658.3863,97.875 Q659.0894,97.875 659.73,98.0313 Q660.3863,98.1875 660.9488,98.4844 L660.9488,101.2031 Q660.3238,100.625 659.73,100.3594 Q659.1363,100.0781 658.5113,100.0781 Q657.1675,100.0781 656.48,101.1563 Q655.7925,102.2188 655.7925,104.3125 Q655.7925,106.4063 656.48,107.4844 Q657.1675,108.5469 658.5113,108.5469 Q659.1363,108.5469 659.73,108.2813 Q660.3238,108 660.9488,107.4219 L660.9488,110.1406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="132" x="678.48" y="109.3467">AdminListFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="609.73" x2="846.73" y1="120.5" y2="120.5"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="227" x="614.73" y="137.4951">-notifications : List&lt;NotificationJ&gt;</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="614.73" y="153.792">-db : FirebaseFirestore</text><line style="stroke:#181818;stroke-width:0.5;" x1="609.73" x2="846.73" y1="161.0938" y2="161.0938"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="614.73" y="178.0889">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="129" x="614.73" y="194.3857">+getNotifications()</text></g><!--MD5=[4ded613f88ec8f0e6cda58286b44e711]
class ProfileFragment--><g id="elem_ProfileFragment"><rect codeLine="193" fill="#F1F1F1" height="145.7813" id="ProfileFragment" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:0.5;" width="218" x="1912.23" y="417"/><ellipse cx="1962.98" cy="433" fill="#ADD1B2" rx="11" ry="11" style="stroke:#181818;stroke-width:1.0;"/><path d="M1965.9488,438.6406 Q1965.3706,438.9375 1964.73,439.0781 Q1964.0894,439.2344 1963.3863,439.2344 Q1960.8863,439.2344 1959.5581,437.5938 Q1958.2456,435.9375 1958.2456,432.8125 Q1958.2456,429.6875 1959.5581,428.0313 Q1960.8863,426.375 1963.3863,426.375 Q1964.0894,426.375 1964.73,426.5313 Q1965.3863,426.6875 1965.9488,426.9844 L1965.9488,429.7031 Q1965.3238,429.125 1964.73,428.8594 Q1964.1363,428.5781 1963.5113,428.5781 Q1962.1675,428.5781 1961.48,429.6563 Q1960.7925,430.7188 1960.7925,432.8125 Q1960.7925,434.9063 1961.48,435.9844 Q1962.1675,437.0469 1963.5113,437.0469 Q1964.1363,437.0469 1964.73,436.7813 Q1965.3238,436.5 1965.9488,435.9219 L1965.9488,438.6406 Z " fill="#000000"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="108" x="1983.48" y="437.8467">ProfileFragment</text><line style="stroke:#181818;stroke-width:0.5;" x1="1913.23" x2="2129.23" y1="449" y2="449"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="102" x="1918.23" y="465.9951">-profile : Profile</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="156" x="1918.23" y="482.292">-db : FirebaseFirestore</text><line style="stroke:#181818;stroke-width:0.5;" x1="1913.23" x2="2129.23" y1="489.5938" y2="489.5938"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="139" x="1918.23" y="506.5889">+onViewCreated(...)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="113" x="1918.23" y="522.8857">+updateProfile()</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="206" x="1918.23" y="539.1826">+toggleNotifications(boolean)</text><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="76" x="1918.23" y="555.4795">+signOut()</text></g><!--MD5=[6679cb0ad6a252019eeb59dd9cb7b9fe]
reverse link Profile to Action--><g id="link_Profile_Action"><path codeLine="207" d="M1425.23,1908.38 C1425.23,1930.79 1425.23,1952.42 1425.23,1971.79 " fill="none" id="Profile-backto-Action" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="1425.23,1895.1,1421.23,1901.1,1425.23,1907.1,1429.23,1901.1,1425.23,1895.1" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="43" x="1426.23" y="1938.0669">history</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1417.0863" y="1914.7641">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="1401.2058" y="1960.9586">0..*</text></g><!--MD5=[b074675e0089e8891cd2ab96fcbad797]
link Event to Profile--><g id="link_Event_Profile"><path codeLine="210" d="M1330.68,1381.44 C1341.28,1416.09 1351.81,1450.49 1361.77,1483.06 " fill="none" id="Event-to-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1363.24,1487.86,1364.4184,1478.0819,1361.7706,1483.0808,1356.7717,1480.433,1363.24,1487.86" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="60" x="1351.23" y="1431.5669">organizer</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="42" x="1360.23" y="1446.6997">(orgId)</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1324.7204" y="1400.6207">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1352.6623" y="1476.691">1</text></g><!--MD5=[25b4cc9b7ed18b3330b528f17446fbc0]
reverse link Event to Profile--><g id="link_Event_Profile"><path codeLine="213" d="M1223.02,1394.12 C1227.7,1416.03 1233.68,1437.49 1241.23,1458 C1244.92,1468.02 1249.22,1477.95 1254.01,1487.73 " fill="none" id="Event-backto-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="1220.42,1381.17,1217.6787,1387.8397,1222.781,1392.9354,1225.5223,1386.2657,1220.42,1381.17" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="54" x="1261.73" y="1424.0669">entrants</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="90" x="1243.73" y="1439.1997">(wait/won/lost/</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="93" x="1242.23" y="1454.3325">cancel/accept)</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1212.2207" y="1400.3452">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="1224.4435" y="1477.2152">0..*</text></g><!--MD5=[36870345857f8a90aa24be28430273d7]
link NotificationJ to Profile--><g id="link_NotificationJ_Profile"><path codeLine="216" d="M649.76,620.05 C706.33,803.51 828.75,1143.71 1018.23,1381 C1080.74,1459.28 1167.24,1528.7 1244.42,1581.84 " fill="none" id="NotificationJ-to-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1248.55,1584.68,1243.3997,1576.2851,1244.4298,1581.8474,1238.8675,1582.8774,1248.55,1584.68" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="55" x="1019.23" y="1043.5669">recipient</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="628.207" y="640.0769">0..*</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1232.9276" y="1576.9367">1</text></g><!--MD5=[36870345857f8a90aa24be28430273d7]
link NotificationJ to Profile--><g id="link_NotificationJ_Profile"><path codeLine="217" d="M573.4,620.13 C524.4,806.33 465.74,1152.89 624.23,1381 C763.77,1581.84 1053.39,1652.38 1243.45,1677.13 " fill="none" id="NotificationJ-to-Profile-1" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1248.48,1677.78,1240.0673,1672.6588,1243.5213,1677.1388,1239.0413,1680.5928,1248.48,1677.78" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="44" x="625.23" y="1043.5669">sender</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="547.5929" y="639.731">0..*</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1232.8546" y="1673.9644">1</text></g><!--MD5=[e70bd0f92567df385faf5ebf6e5e91fe]
link NotificationJ to Event--><g id="link_NotificationJ_Event"><path codeLine="218" d="M758.11,620.28 C858.16,709.56 990.39,827.55 1088.79,915.35 " fill="none" id="NotificationJ-to-Event" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1092.57,918.73,1088.5199,909.7524,1088.8401,915.4002,1083.1923,915.7203,1092.57,918.73" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="36" x="796.23" y="663.0669">event</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="742.4042" y="639.8892">0..*</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="24" x="1060.6042" y="908.8246">0..1</text></g><!--MD5=[4cc85b2c8a09a246b0e57b60dbff23d3]
link NotifyUser to Profile--><g id="link_NotifyUser_Profile"><path codeLine="221" d="M1718.59,546.93 C1703.8,588.11 1683.96,645.62 1669.23,697 C1573.45,1030.99 1576.8,1121.51 1490.23,1458 C1488.15,1466.07 1486.01,1474.28 1483.82,1482.58 " fill="none" id="NotifyUser-to-Profile" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1482.45,1487.75,1488.6099,1480.0652,1483.7232,1482.9148,1480.8736,1478.0281,1482.45,1487.75" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="53" x="1670.23" y="1043.5669">sendsTo</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1707.587" y="566.846">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="1461.0931" y="1477.2359">0..*</text></g><!--MD5=[ecff69e2353f68ddd4cc74031fc3b197]
reverse link MainActivity to Profile--><g id="link_MainActivity_Profile"><path codeLine="228" d="M2133.79,213.99 C2150.17,255.73 2170.71,310.5 2186.23,360 C2321.97,793 2361.35,961.96 2187.23,1381 C2095.39,1602.03 1797.12,1666.3 1602.13,1684.33 " fill="none" id="MainActivity-backto-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="2128.96,201.75,2127.4428,208.7997,2133.3666,212.9116,2134.8838,205.8619,2128.96,201.75" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="76" x="2273.23" y="663.0669">currentUser</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="2123.2427" y="221.644">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="24" x="1609.5089" y="1680.8356">0..1</text></g><!--MD5=[2893149d1beefb3c6a6a1f4f6a74f5c0]
link MainActivity to NotifyUser--><g id="link_MainActivity_NotifyUser"><path codeLine="229" d="M2046.45,201.87 C1979.44,264.5 1871.22,365.64 1802.73,429.66 " fill="none" id="MainActivity-to-NotifyUser" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1798.68,433.44,1807.9883,430.2221,1802.3348,430.0279,1802.529,424.3744,1798.68,433.44" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="112" x="1923.23" y="326.0669">managesChannel</text></g><!--MD5=[925f01c35c575ae8b1c4a2bc79253880]
reverse link ProfileViewModel to Profile--><g id="link_ProfileViewModel_Profile"><path codeLine="232" d="M1956.12,1092.33 C1931.25,1176.93 1872.87,1345.6 1776.23,1458 C1727.98,1514.12 1662.99,1562.21 1602.05,1599.86 " fill="none" id="ProfileViewModel-backto-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="1959.76,1079.74,1954.2543,1084.397,1956.4355,1091.2703,1961.9412,1086.6133,1959.76,1079.74" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="102" x="1808.23" y="1439.0669">profilesLiveData</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1949.5443" y="1099.2349">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="1609.9947" y="1592.7571">0..*</text></g><!--MD5=[b62258389dcc6b57335bbecce9d26d94]
link EventViewModel to Event--><g id="link_EventViewModel_Event"><path codeLine="233" d="M1012.47,546.71 C1031.74,591 1060.37,656.81 1090.47,725.98 " fill="none" id="EventViewModel-to-Event" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1092.64,730.96,1092.7343,721.1116,1090.6532,726.3717,1085.3931,724.2905,1092.64,730.96" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="105" x="1060.23" y="663.0669">loadsQRCodeFor</text></g><!--MD5=[3b55533b902d7342d9f6f0fe1c39eee0]
reverse link EventsFragment to Event--><g id="link_EventsFragment_Event"><path codeLine="236" d="M160.16,231.67 C148.92,349.84 149.43,560.32 274.23,667 C342.61,725.45 1009.27,645.81 1083.23,697 C1086.4,699.19 1089.49,701.47 1092.52,703.82 " fill="none" id="EventsFragment-backto-Event" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="161.51,218.43,156.9237,223.9947,160.2964,230.3685,164.8827,224.8038,161.51,218.43" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="51" x="229.23" y="494.5669">displays</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="152.153" y="237.9738">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="1063.394" y="686.4418">0..*</text></g><!--MD5=[f5e971812dc5a7c8957aca37f45c93c2]
link EventsFragment to Profile--><g id="link_EventsFragment_Profile"><path codeLine="237" d="M154.72,218.08 C108.38,428.02 6,1045.4 311.23,1381 C436.01,1518.2 961.08,1618.59 1243.54,1663.83 " fill="none" id="EventsFragment-to-Profile" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1248.51,1664.62,1240.2496,1659.2567,1243.572,1663.8351,1238.9936,1667.1575,1248.51,1664.62" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="108" x="102.23" y="663.0669">usesCurrentUser</text></g><!--MD5=[cfab5e965a878c6349e7d71df2143e29]
link EventsFragment to NotificationJ--><g id="link_EventsFragment_NotificationJ"><path codeLine="238" d="M225.69,218.08 C243.9,240.22 265.25,263.8 287.23,283 C332.47,322.52 386.05,359.64 436.56,391.2 " fill="none" id="EventsFragment-to-NotificationJ" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="440.81,393.84,435.2857,385.6864,436.566,391.1964,431.0559,392.4768,440.81,393.84" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="61" x="346.23" y="326.0669">listensFor</text></g><!--MD5=[e412b673ab02d1159553e84ab9a5361a]
link EventFragment to Event--><g id="link_EventFragment_Event"><path codeLine="241" d="M1590.99,283.41 C1585.78,293.11 1581.12,303.01 1577.23,313 C1519.92,460.3 1619.76,528.7 1543.23,667 C1532.64,686.13 1519.91,681.76 1504.23,697 C1454.99,744.87 1406.05,801.17 1363.26,854.09 " fill="none" id="EventFragment-to-Event" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1359.93,858.21,1368.6918,853.7122,1363.0674,854.3168,1362.4627,848.6924,1359.93,858.21" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1576.9964" y="302.9998">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1367.8908" y="844.4074">1</text></g><!--MD5=[e4f7859d80ca013d5f04d37e6f018209]
link EventFragment to Profile--><g id="link_EventFragment_Profile"><path codeLine="242" d="M1834.27,216.62 C1876.89,238.75 1924.69,262.68 1969.23,283 C2001.89,297.9 2011.2,298.94 2044.23,313 C2090.9,332.87 2120.72,317.38 2148.23,360 C2173.11,398.55 2211.46,1275.2 2141.23,1381 C2022.76,1559.48 1777.31,1635.56 1607.04,1667.65 " fill="none" id="EventFragment-to-Profile" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1602.02,1668.58,1611.5998,1670.8663,1606.9357,1667.6655,1610.1365,1663.0013,1602.02,1668.58" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="76" x="2175.23" y="663.0669">currentUser</text></g><!--MD5=[33fda41981a027e55860f93bcb5d35fe]
link EventFragment to NotifyUser--><g id="link_EventFragment_NotifyUser"><path codeLine="243" d="M1717.61,283.04 C1722.88,333.22 1728.58,387.51 1732.8,427.74 " fill="none" id="EventFragment-to-NotifyUser" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1733.36,433.08,1736.386,423.7075,1732.8314,428.108,1728.4309,424.5533,1733.36,433.08" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="129" x="1724.23" y="326.0669">sendsOSNotification</text></g><!--MD5=[e82ef018e224cc2cf9c745245abe79a7]
link EventFragment to NotificationJ--><g id="link_EventFragment_NotificationJ"><path codeLine="244" d="M1572.14,268.19 C1563.03,273.73 1553.7,278.74 1544.23,283 C1508.54,299.05 1234.14,325.89 1195.23,330 C1108.35,339.17 885.7,331.16 803.23,360 C798.88,361.52 794.53,363.17 790.2,364.93 " fill="none" id="EventFragment-to-NotificationJ" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="785.5,366.88,795.3464,367.1,790.1133,364.9519,792.2614,359.7187,785.5,366.88" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="156" x="1354.23" y="326.0669">createsCancellationNotif</text></g><!--MD5=[937d7a16b793d48b9f99ca26402e5f17]
link MyEventDetailsFragment to Event--><g id="link_MyEventDetailsFragment_Event"><path codeLine="247" d="M399.61,209.63 C368.63,309.33 327.09,503.02 423.23,620 C514.74,731.34 606.92,637.6 738.23,697 C865.82,754.72 995.04,846.85 1088.44,920.81 " fill="none" id="MyEventDetailsFragment-to-Event" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1092.58,924.1,1088.0276,915.3664,1088.6673,920.987,1083.0467,921.6267,1092.58,924.1" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="388.5321" y="230.0166">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1076.6221" y="929.9739">1</text></g><!--MD5=[27f3ba6b06951d10a73f9ef47e772d8b]
link MyEventDetailsFragment to Profile--><g id="link_MyEventDetailsFragment_Profile"><path codeLine="248" d="M394.72,209.64 C378.63,251.47 360.63,307.89 356.23,360 C317.57,817.48 249.15,1005.44 513.23,1381 C598.48,1502.24 1003.01,1603.98 1243.74,1655.09 " fill="none" id="MyEventDetailsFragment-to-Profile" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1248.69,1656.14,1240.7198,1650.3541,1243.7995,1655.0992,1239.0545,1658.1789,1248.69,1656.14" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="90" x="329.23" y="663.0669">winners/losers</text></g><!--MD5=[6895ef35a0d7eaa947e94fadb383bfa6]
link MyEventDetailsFragment to NotificationJ--><g id="link_MyEventDetailsFragment_NotificationJ"><path codeLine="249" d="M457.71,209.71 C480.48,250.61 510.92,305.27 538.83,355.39 " fill="none" id="MyEventDetailsFragment-to-NotificationJ" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="541.35,359.92,540.4758,350.11,538.9218,355.5492,533.4826,353.9952,541.35,359.92" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="137" x="525.23" y="326.0669">createsWinLoseNotifs</text></g><!--MD5=[648046884e9f82b63d00c01b3ed24b9a]
link EntrantInfoFragment to Event--><g id="link_EntrantInfoFragment_Event"><path codeLine="252" d="M1420.17,226.11 C1404.24,320.71 1375.44,482.59 1343.23,620 C1337.73,643.47 1331.77,667.61 1325.56,691.87 " fill="none" id="EntrantInfoFragment-to-Event" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1324.32,696.72,1330.4317,688.9968,1325.5629,691.8769,1322.6828,687.0082,1324.32,696.72" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1410.6506" y="246.0712">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1318.5252" y="685.5954">1</text></g><!--MD5=[a845d8cb4cf1b5f1bd41d3e901f5cd6d]
reverse link EntrantInfoFragment to Profile--><g id="link_EntrantInfoFragment_Profile"><path codeLine="253" d="M1432.75,239.13 C1431.48,483.9 1428.03,1149.68 1426.28,1487.73 " fill="none" id="EntrantInfoFragment-backto-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="1432.82,226.06,1428.7871,232.0379,1432.7541,238.0598,1436.787,232.0819,1432.82,226.06" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="76" x="1432.23" y="663.0669">entrantLists</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1424.4272" y="246.0167">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="1402.9045" y="1477.2152">0..*</text></g><!--MD5=[5c2bb8a3cd4f1425b511354f6b146211]
link EntrantInfoFragment to NotifyUser--><g id="link_EntrantInfoFragment_NotifyUser"><path codeLine="254" d="M1503.82,226.15 C1520.33,244.83 1537.87,264.63 1554.23,283 C1598.21,332.38 1648.34,388.17 1685.32,429.23 " fill="none" id="EntrantInfoFragment-to-NotifyUser" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1688.85,433.16,1685.8025,423.7945,1685.5052,429.4435,1679.8561,429.1462,1688.85,433.16" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="92" x="1596.23" y="326.0669">directOSNotifs</text></g><!--MD5=[ee07950e8eae738ef5d8b87c27d6496e]
link EntrantInfoFragment to NotificationJ--><g id="link_EntrantInfoFragment_NotificationJ"><path codeLine="255" d="M1341.47,226.06 C1312.15,247.78 1278.39,269.11 1244.23,283 C1158.93,317.69 1129.97,297.34 1039.23,313 C986.54,322.1 852.56,339.35 803.23,360 C798.84,361.84 794.45,363.78 790.06,365.83 " fill="none" id="EntrantInfoFragment-to-NotificationJ" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="785.31,368.08,795.1564,367.8596,789.8325,365.9476,791.7445,360.6236,785.31,368.08" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="150" x="1040.23" y="326.0669">createsBroadcastNotifs</text></g><!--MD5=[36d2f2ac957ec00779440eeedeb4880e]
reverse link NotificationFragment to NotificationJ--><g id="link_NotificationFragment_NotificationJ"><path codeLine="258" d="M1004.97,217 C941.63,260.98 858.67,318.58 785.41,369.45 " fill="none" id="NotificationFragment-backto-NotificationJ" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="1015.76,209.51,1008.5502,209.6485,1005.9051,216.357,1013.1149,216.2185,1015.76,209.51" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="39" x="861.23" y="326.0669">shows</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="996.7213" y="229.8827">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="793.159" y="361.1206">0..*</text></g><!--MD5=[f7705b58bc3842ee710c31dfaebef5b5]
link NotificationFragment to Event--><g id="link_NotificationFragment_Event"><path codeLine="259" d="M1130.93,209.68 C1145.57,251.75 1163.39,308.44 1173.23,360 C1193.63,466.88 1206.21,584.68 1213.96,691.68 " fill="none" id="NotificationFragment-to-Event" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1214.32,696.77,1217.6667,687.5072,1213.9627,691.7828,1209.6872,688.0788,1214.32,696.77" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="125" x="1209.23" y="494.5669">opensEventForNotif</text></g><!--MD5=[ced8d7b9372ac089ead12ebd1aa98fcf]
reverse link AdminListFragment to NotificationJ--><g id="link_AdminListFragment_NotificationJ"><path codeLine="262" d="M717.67,214.68 C711.28,249.72 701.89,292.71 689.23,330 C685.89,339.85 682.09,349.89 678.02,359.89 " fill="none" id="AdminListFragment-backto-NotificationJ" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="none" points="719.97,201.67,714.9898,206.8851,717.8883,213.4881,722.8685,208.2729,719.97,201.67" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="39" x="695.23" y="326.0669">audits</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="710.4758" y="221.5543">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="23" x="658.1008" y="349.0092">0..*</text></g><!--MD5=[141f6a58e4a4836eafc9c556eec14201]
link ProfileFragment to Profile--><g id="link_ProfileFragment_Profile"><path codeLine="265" d="M1953.08,563.08 C1934.41,582.03 1913.89,602.15 1894.23,620 C1853.99,656.53 1825.12,649.21 1799.23,697 C1653.63,965.72 1858.16,1104.36 1728.23,1381 C1699.41,1442.36 1653.31,1498.88 1605.68,1546.37 " fill="none" id="ProfileFragment-to-Profile" style="stroke:#181818;stroke-width:1.0;"/><polygon fill="#181818" points="1601.95,1550.06,1611.1566,1546.5616,1605.4998,1546.5388,1605.5226,1540.8819,1601.95,1550.06" style="stroke:#181818;stroke-width:1.0;"/><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1938.2032" y="582.8439">1</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthAdjust="spacing" textLength="8" x="1609.5741" y="1540.8562">1</text></g><!--MD5=[31cb7784a3149e99377d17291b04b283]
link ProfileFragment to ProfileViewModel--><g id="link_ProfileFragment_ProfileViewModel"><path codeLine="266" d="M2014.51,563.07 C2003.81,677.82 1983.22,898.7 1974.4,993.26 " fill="none" id="ProfileFragment-to-ProfileViewModel" style="stroke:#181818;stroke-width:1.0;stroke-dasharray:7.0,7.0;"/><polygon fill="#181818" points="1973.91,998.49,1978.7173,989.8941,1974.3678,993.511,1970.7509,989.1615,1973.91,998.49" style="stroke:#181818;stroke-width:1.0;"/></g><!--MD5=[f8cf654ef2e4dcb723b51f88e43c1297]
@startuml
skinparam classAttributeIconSize 0

' ===========================
' DOMAIN CLASSES
' ===========================

class Profile {
  - id : String
  - username : String
  - email : String
  - phoneNumber : String
  - type : String          ' "Admin", "Organizer", "Entrant"
  - notificationsEnabled : boolean
  - latitude : double
  - longitude : double
  - history : List<Action>
  + getID() : String
  + getUsername() : String
  + getEmail() : String
  + getPhoneNumber() : String
  + getType() : String
  + isNotificationsEnabled() : boolean
  + setUsername(String)
  + setEmail(String)
  + setPhoneNumber(String)
  + setNotificationsEnabled(boolean)
  + setLatitude(double)
  + setLongitude(double)
  + updateHistory(Action)
}

class Action {
  - description : String
  - value : String
  - eventId : String
  + Action(String, String, String)
  + getDescription() : String
  + getValue() : String
  + getEventId() : String
}

class Event {
  - id : String
  - title : String
  - eventDetails : String
  - location : String
  - categories : List<String>
  - timeframe : List<Timestamp>
  - dateTime : Timestamp
  - radius : double
  - poster : String
  - qrCodeURL : String
  - orgId : String
  - useGeolocation : boolean
  - waitListCap : int
  - winnerNumber : int
  - waitList : List<Profile>
  - wonList : List<Profile>
  - lostList : List<Profile>
  - cancelList : List<Profile>
  - acceptList : List<Profile>
  + getId() : String
  + getTitle() : String
  + getLocation() : String
  + getEventDetails() : String
  + getTimeframe() : List<Timestamp>
  + getDateTime() : Timestamp
  + getWaitList() : List<Profile>
  + getWonList() : List<Profile>
  + getLostList() : List<Profile>
  + getCancelList() : List<Profile>
  + getAcceptList() : List<Profile>
  + getOrgId() : String
  + getWinnerNumber() : int
  + getWaitListCap() : int
  + getUseGeolocation() : boolean
  + addToWaitList(Profile)
  + removeFromWaitList(Profile)
  + addToCancelList(Profile)
  + addToAcceptList(Profile)
  + drawLottery(List<Profile>, int)
}

class NotificationJ {
  - title : String
  - body : String
  - sender : String        ' profile ID (organizer/admin)
  - timestamp : Timestamp
  - eventID : String
  - recipient : String     ' profile ID (entrant)
  - read : boolean
  + getTitle() : String
  + getBody() : String
  + getSender() : String
  + getEventID() : String
  + getRecipient() : String
  + isRead() : boolean
}

class NotifyUser {
  - context : Context
  + NotifyUser(Context)
  + sendNotification(Profile, String)
  + sendBroadcast(List<Profile>, String)
}

' ===========================
' ANDROID CORE / VIEWMODELS
' ===========================

class MainActivity {
  - currentUser : Profile
  + onCreate()
  + createNotificationChannel()
  + requestNotificationPermission()
}

class EventViewModel {
  - downloadedBitmap : LiveData<Bitmap>
  + urlToBitmap(Context, String)
  + getDownloadedBitmap() : LiveData<Bitmap>
  + clearDownloadedBitmap()
}

class ProfileViewModel {
  - profileList : LiveData<List<Profile>>
  + getProfileList() : LiveData<List<Profile>>
}

' ===========================
' FRAGMENTS
' ===========================

class EventsFragment {
  - db : FirebaseFirestore
  - eventList : List<Event>
  + onViewCreated(...)
  + startFirestoreListener()
  + startNotificationListener()
  + navigateToEvent(Event)
}

class EventFragment {
  - event : Event
  - currentUser : Profile
  - db : FirebaseFirestore
  - timerHandler : Handler
  - tvWaitlistEntry : TextView
  + onViewCreated(...)
  + updateButtons()
  + joinWaitlist()
  + getLocationAndJoinWaitlist()
  + updateEventInFirestore()
  + setWaitlistInfo()
  + setRegistrationDeadline(TextView)
  + setEventDate(TextView)
  + startFirestoreListener()
}

class MyEventDetailsFragment {
  - event : Event
  - db : FirebaseFirestore
  + onViewCreated(...)
  + drawLottery()
  + updateEventInFirestore(Event)
}

class EntrantInfoFragment {
  - event : Event
  - db : FirebaseFirestore
  - selectedGroup : String
  + onViewCreated(...)
  + loadEntrantList()
  + sendGroupNotification()
  + removeEntrant(Profile)
}

class NotificationFragment {
  - notifications : List<NotificationJ>
  - db : FirebaseFirestore
  + onViewCreated(...)
  + loadNotifications()
  + openEvent(NotificationJ)
}

class AdminListFragment {
  - notifications : List<NotificationJ>
  - db : FirebaseFirestore
  + onViewCreated(...)
  + getNotifications()
}

class ProfileFragment {
  - profile : Profile
  - db : FirebaseFirestore
  + onViewCreated(...)
  + updateProfile()
  + toggleNotifications(boolean)
  + signOut()
}

' ===========================
' RELATIONSHIPS (DOMAIN)
' ===========================

' Profile owns many Actions as a history log
Profile "1" o- - "0..*" Action : history

' Event has one organizer (by ID)
Event "1" - -> "1" Profile : organizer\n(orgId)

' Event has many entrant profiles across lists
Event "1" o- - "0..*" Profile : entrants\n(wait/won/lost/\ncancel/accept)

' NotificationJ links sender, recipient, and (optionally) an Event
NotificationJ "0..*" - -> "1" Profile : recipient
NotificationJ "0..*" - -> "1" Profile : sender
NotificationJ "0..*" - -> "0..1" Event : event

' NotifyUser sends local OS notifications to profiles
NotifyUser "1" ..> "0..*" Profile : sendsTo

' ===========================
' RELATIONSHIPS (APP STRUCTURE)
' ===========================

' Core activity holds the logged-in user and manages notification channel
MainActivity "1" o- - "0..1" Profile : currentUser
MainActivity ..> NotifyUser : managesChannel

' ViewModels
ProfileViewModel "1" o- - "0..*" Profile : profilesLiveData
EventViewModel ..> Event : loadsQRCodeFor

' Events list screen
EventsFragment "1" o- - "0..*" Event : displays
EventsFragment ..> Profile : usesCurrentUser
EventsFragment ..> NotificationJ : listensFor

' Single event screen (entrant side)
EventFragment "1" - -> "1" Event
EventFragment ..> Profile : currentUser
EventFragment ..> NotifyUser : sendsOSNotification
EventFragment ..> NotificationJ : createsCancellationNotif

' Organizer's event details (lottery control)
MyEventDetailsFragment "1" - -> "1" Event
MyEventDetailsFragment ..> Profile : winners/losers
MyEventDetailsFragment ..> NotificationJ : createsWinLoseNotifs

' Organizer entrant management + broadcasts
EntrantInfoFragment "1" - -> "1" Event
EntrantInfoFragment "1" o- - "0..*" Profile : entrantLists
EntrantInfoFragment ..> NotifyUser : directOSNotifs
EntrantInfoFragment ..> NotificationJ : createsBroadcastNotifs

' Entrant notification inbox
NotificationFragment "1" o- - "0..*" NotificationJ : shows
NotificationFragment ..> Event : opensEventForNotif

' Admin notification monitoring
AdminListFragment "1" o- - "0..*" NotificationJ : audits

' Profile editing and opt-out
ProfileFragment "1" - -> "1" Profile
ProfileFragment ..> ProfileViewModel
@enduml

@startuml
skinparam classAttributeIconSize 0


class Profile {
  - id : String
  - username : String
  - email : String
  - phoneNumber : String
  - type : String          ' "Admin", "Organizer", "Entrant"
  - notificationsEnabled : boolean
  - latitude : double
  - longitude : double
  - history : List<Action>
  + getID() : String
  + getUsername() : String
  + getEmail() : String
  + getPhoneNumber() : String
  + getType() : String
  + isNotificationsEnabled() : boolean
  + setUsername(String)
  + setEmail(String)
  + setPhoneNumber(String)
  + setNotificationsEnabled(boolean)
  + setLatitude(double)
  + setLongitude(double)
  + updateHistory(Action)
}

class Action {
  - description : String
  - value : String
  - eventId : String
  + Action(String, String, String)
  + getDescription() : String
  + getValue() : String
  + getEventId() : String
}

class Event {
  - id : String
  - title : String
  - eventDetails : String
  - location : String
  - categories : List<String>
  - timeframe : List<Timestamp>
  - dateTime : Timestamp
  - radius : double
  - poster : String
  - qrCodeURL : String
  - orgId : String
  - useGeolocation : boolean
  - waitListCap : int
  - winnerNumber : int
  - waitList : List<Profile>
  - wonList : List<Profile>
  - lostList : List<Profile>
  - cancelList : List<Profile>
  - acceptList : List<Profile>
  + getId() : String
  + getTitle() : String
  + getLocation() : String
  + getEventDetails() : String
  + getTimeframe() : List<Timestamp>
  + getDateTime() : Timestamp
  + getWaitList() : List<Profile>
  + getWonList() : List<Profile>
  + getLostList() : List<Profile>
  + getCancelList() : List<Profile>
  + getAcceptList() : List<Profile>
  + getOrgId() : String
  + getWinnerNumber() : int
  + getWaitListCap() : int
  + getUseGeolocation() : boolean
  + addToWaitList(Profile)
  + removeFromWaitList(Profile)
  + addToCancelList(Profile)
  + addToAcceptList(Profile)
  + drawLottery(List<Profile>, int)
}

class NotificationJ {
  - title : String
  - body : String
  - sender : String        ' profile ID (organizer/admin)
  - timestamp : Timestamp
  - eventID : String
  - recipient : String     ' profile ID (entrant)
  - read : boolean
  + getTitle() : String
  + getBody() : String
  + getSender() : String
  + getEventID() : String
  + getRecipient() : String
  + isRead() : boolean
}

class NotifyUser {
  - context : Context
  + NotifyUser(Context)
  + sendNotification(Profile, String)
  + sendBroadcast(List<Profile>, String)
}


class MainActivity {
  - currentUser : Profile
  + onCreate()
  + createNotificationChannel()
  + requestNotificationPermission()
}

class EventViewModel {
  - downloadedBitmap : LiveData<Bitmap>
  + urlToBitmap(Context, String)
  + getDownloadedBitmap() : LiveData<Bitmap>
  + clearDownloadedBitmap()
}

class ProfileViewModel {
  - profileList : LiveData<List<Profile>>
  + getProfileList() : LiveData<List<Profile>>
}


class EventsFragment {
  - db : FirebaseFirestore
  - eventList : List<Event>
  + onViewCreated(...)
  + startFirestoreListener()
  + startNotificationListener()
  + navigateToEvent(Event)
}

class EventFragment {
  - event : Event
  - currentUser : Profile
  - db : FirebaseFirestore
  - timerHandler : Handler
  - tvWaitlistEntry : TextView
  + onViewCreated(...)
  + updateButtons()
  + joinWaitlist()
  + getLocationAndJoinWaitlist()
  + updateEventInFirestore()
  + setWaitlistInfo()
  + setRegistrationDeadline(TextView)
  + setEventDate(TextView)
  + startFirestoreListener()
}

class MyEventDetailsFragment {
  - event : Event
  - db : FirebaseFirestore
  + onViewCreated(...)
  + drawLottery()
  + updateEventInFirestore(Event)
}

class EntrantInfoFragment {
  - event : Event
  - db : FirebaseFirestore
  - selectedGroup : String
  + onViewCreated(...)
  + loadEntrantList()
  + sendGroupNotification()
  + removeEntrant(Profile)
}

class NotificationFragment {
  - notifications : List<NotificationJ>
  - db : FirebaseFirestore
  + onViewCreated(...)
  + loadNotifications()
  + openEvent(NotificationJ)
}

class AdminListFragment {
  - notifications : List<NotificationJ>
  - db : FirebaseFirestore
  + onViewCreated(...)
  + getNotifications()
}

class ProfileFragment {
  - profile : Profile
  - db : FirebaseFirestore
  + onViewCreated(...)
  + updateProfile()
  + toggleNotifications(boolean)
  + signOut()
}


Profile "1" o- - "0..*" Action : history

Event "1" - -> "1" Profile : organizer\n(orgId)

Event "1" o- - "0..*" Profile : entrants\n(wait/won/lost/\ncancel/accept)

NotificationJ "0..*" - -> "1" Profile : recipient
NotificationJ "0..*" - -> "1" Profile : sender
NotificationJ "0..*" - -> "0..1" Event : event

NotifyUser "1" ..> "0..*" Profile : sendsTo


MainActivity "1" o- - "0..1" Profile : currentUser
MainActivity ..> NotifyUser : managesChannel

ProfileViewModel "1" o- - "0..*" Profile : profilesLiveData
EventViewModel ..> Event : loadsQRCodeFor

EventsFragment "1" o- - "0..*" Event : displays
EventsFragment ..> Profile : usesCurrentUser
EventsFragment ..> NotificationJ : listensFor

EventFragment "1" - -> "1" Event
EventFragment ..> Profile : currentUser
EventFragment ..> NotifyUser : sendsOSNotification
EventFragment ..> NotificationJ : createsCancellationNotif

MyEventDetailsFragment "1" - -> "1" Event
MyEventDetailsFragment ..> Profile : winners/losers
MyEventDetailsFragment ..> NotificationJ : createsWinLoseNotifs

EntrantInfoFragment "1" - -> "1" Event
EntrantInfoFragment "1" o- - "0..*" Profile : entrantLists
EntrantInfoFragment ..> NotifyUser : directOSNotifs
EntrantInfoFragment ..> NotificationJ : createsBroadcastNotifs

NotificationFragment "1" o- - "0..*" NotificationJ : shows
NotificationFragment ..> Event : opensEventForNotif

AdminListFragment "1" o- - "0..*" NotificationJ : audits

ProfileFragment "1" - -> "1" Profile
ProfileFragment ..> ProfileViewModel
@enduml

PlantUML version 1.2022.7(Mon Aug 22 17:01:30 UTC 2022)
(GPL source distribution)
Java Runtime: OpenJDK Runtime Environment
JVM: OpenJDK 64-Bit Server VM
Default Encoding: UTF-8
Language: en
Country: null
--></g></svg>