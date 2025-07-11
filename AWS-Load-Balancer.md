<h3 data-start="166" data-end="418"><strong data-start="174" data-end="418">Imagine: You run a big restaurant (your AWS application), and customers (users) come in from different places (devices or locations). You need someone at the entrance (a load balancer) to direct them to the right table (server) efficiently.</strong></h3>
<hr data-start="420" data-end="423">
<h3 data-start="425" data-end="488">1. <strong data-start="432" data-end="467">Application Load Balancer (ALB)</strong> – <em data-start="470" data-end="488">“The Smart Host”</em></h3>
<ul data-start="489" data-end="900">
<li data-start="489" data-end="610">
<p data-start="491" data-end="610"><strong data-start="491" data-end="503">Analogy:</strong> A host who <strong data-start="515" data-end="550">asks what type of food you want</strong> (e.g., veg/non-veg) and <strong data-start="575" data-end="609">sends you to the right section</strong>.</p>
</li>
<li data-start="611" data-end="705">
<p data-start="613" data-end="705"><strong data-start="613" data-end="631">Real-life use:</strong> Routes web traffic <strong data-start="651" data-end="671">based on content</strong> (like URL path, host name, etc.).</p>
</li>
<li data-start="706" data-end="749">
<p data-start="708" data-end="749"><strong data-start="708" data-end="721">Best for:</strong> Web apps and microservices.</p>
</li>
<li data-start="750" data-end="900">
<p data-start="752" data-end="900"><strong data-start="752" data-end="764">Example:</strong> If you go to <code data-start="778" data-end="798">yourapp.com/photos</code>, it sends you to the photo servers; if you go to <code data-start="848" data-end="868">yourapp.com/videos</code>, it sends you to video servers.</p>
</li>
</ul>
<hr data-start="902" data-end="905">
<h3 data-start="907" data-end="971">2. <strong data-start="914" data-end="945">Network Load Balancer (NLB)</strong> – <em data-start="948" data-end="971">“The Fast Gatekeeper”</em></h3>
<ul data-start="972" data-end="1351">
<li data-start="972" data-end="1087">
<p data-start="974" data-end="1087"><strong data-start="974" data-end="986">Analogy:</strong> A <strong data-start="989" data-end="1000">bouncer</strong> at the door who doesn’t ask questions, just <strong data-start="1045" data-end="1071">quickly lets people in</strong> based on rules.</p>
</li>
<li data-start="1088" data-end="1195">
<p data-start="1090" data-end="1195"><strong data-start="1090" data-end="1108">Real-life use:</strong> Handles <strong data-start="1117" data-end="1152">high-speed, low-latency traffic</strong> like for video games or financial systems.</p>
</li>
<li data-start="1196" data-end="1272">
<p data-start="1198" data-end="1272"><strong data-start="1198" data-end="1211">Best for:</strong> High-performance applications needing very fast connections.</p>
</li>
<li data-start="1273" data-end="1351">
<p data-start="1275" data-end="1351"><strong data-start="1275" data-end="1287">Example:</strong> Handles thousands of connections per second at lightning speed.</p>
</li>
</ul>
<hr data-start="1353" data-end="1356">
<h3 data-start="1358" data-end="1424">3. <strong data-start="1365" data-end="1397">Gateway Load Balancer (GWLB)</strong> – <em data-start="1400" data-end="1424">“The Security Officer”</em></h3>
<ul data-start="1425" data-end="1826">
<li data-start="1425" data-end="1548">
<p data-start="1427" data-end="1548"><strong data-start="1427" data-end="1439">Analogy:</strong> A <strong data-start="1442" data-end="1465">security checkpoint</strong> at the entrance where all customers must go through <strong data-start="1518" data-end="1531">screening</strong> before entering.</p>
</li>
<li data-start="1549" data-end="1669">
<p data-start="1551" data-end="1669"><strong data-start="1551" data-end="1569">Real-life use:</strong> Helps deploy <strong data-start="1583" data-end="1606">security appliances</strong> (like firewalls or intrusion detection) <strong data-start="1647" data-end="1668">alongside traffic</strong>.</p>
</li>
<li data-start="1670" data-end="1729">
<p data-start="1672" data-end="1729"><strong data-start="1672" data-end="1685">Best for:</strong> Advanced security and inspection use cases.</p>
</li>
<li data-start="1730" data-end="1826">
<p data-start="1732" data-end="1826"><strong data-start="1732" data-end="1744">Example:</strong> All traffic must pass through a firewall for inspection before reaching your app.</p>
</li>
</ul>
<hr data-start="1828" data-end="1831">
<h3 data-start="1833" data-end="1897">4. <strong data-start="1840" data-end="1871">Classic Load Balancer (CLB)</strong> – <em data-start="1874" data-end="1897">“The Old-School Host”</em></h3>
<ul data-start="1898" data-end="2277">
<li data-start="1898" data-end="2001">
<p data-start="1900" data-end="2001"><strong data-start="1900" data-end="1912">Analogy:</strong> A <strong data-start="1915" data-end="1929">basic host</strong> who just sends customers to available tables without much intelligence.</p>
</li>
<li data-start="2002" data-end="2113">
<p data-start="2004" data-end="2113"><strong data-start="2004" data-end="2022">Real-life use:</strong> Older version that supports both HTTP and TCP but <strong data-start="2073" data-end="2087">less smart</strong> and flexible than others.</p>
</li>
<li data-start="2114" data-end="2187">
<p data-start="2116" data-end="2187"><strong data-start="2116" data-end="2129">Best for:</strong> Legacy systems, <strong data-start="2146" data-end="2186">not recommended for new applications</strong>.</p>
</li>
<li data-start="2188" data-end="2277">
<p data-start="2190" data-end="2277"><strong data-start="2190" data-end="2202">Example:</strong> Just balances traffic without checking URLs or deeply inspecting requests.</p>
</li>
</ul>
<hr data-start="2279" data-end="2282">
<h3 data-start="2284" data-end="2305">🧾 Summary Table:</h3>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Load Balancer | Analogy | Best For | Intelligence | Speed
-- | -- | -- | -- | --
Application (ALB) | Smart Host | Web apps, routing by URL/host | High | Medium
Network (NLB) | Fast Gatekeeper | Ultra-fast, low-latency traffic | Low | High
Gateway (GWLB) | Security Officer | Traffic inspection & firewalls | Medium | Medium
Classic (CLB) | Old-School Host | Legacy apps (not for new systems) | Low | Medium

