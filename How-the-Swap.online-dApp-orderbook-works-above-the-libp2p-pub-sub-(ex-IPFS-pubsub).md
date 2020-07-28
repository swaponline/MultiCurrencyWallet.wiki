<strong>Order</strong> - is a public announcement about the fact that user is ready to exchange cryptocurrency X for the cryptocurrency Y.

<strong>Orderbook</strong> - is the effective lists of orders used by users to find each other and exchange cryptocurrencies promptly.

On both centralized and semi-decentralized exchanges (e.g. IDEX) orderbook is stored on the basic server. Thus, the server owner is responsible for the matching between buyers and sellers, similarly to the owners of torrent-trackers.

So, the decentralized orderbook addresses the elimination of the administrator’s influence on the exchange processes and on online order matching.
We have solved this problem via the ipfs pubsub library means.
<div class="swap-image-container"><img class="wp-image-5890 aligncenter" src="https://wiki.swap.online/wp-content/uploads/2019/05/Kartinka-1-alisa-i-bob.png" alt="" width="635" height="243" /></div>
So, how does it work?
<ol>
 	<li>We launch the ipfs library and ipfs-pub-sub-room (<a href="https://github.com/ipfs-shipyard/ipfs-pubsub-room#use">https://github.com/ipfs-shipyard/ipfs-pubsub-room#use</a> )</li>
 	<li>We set external public signal server to find the first peer in network (<a href="https://github.com/swaponline/swap.react/blob/master/config/mainnet/ipfs.js">https://github.com/swaponline/swap.react/blob/master/config/mainnet/ipfs.js</a> )</li>
 	<li>User comes and gets connected to some other users. Imagine, they are in the same chat room. This information is shown in the bottom of the page.</li>
</ol>
<div class="swap-image-container"><img class="wp-image-5906 aligncenter" src="https://wiki.swap.online/wp-content/uploads/2019/05/Kartinka-2-peers-online.png" alt="" width="603" height="92" /></div>
<div class="swap-image-container">4. User sends the order via the interface.</div>
<div class="swap-image-container">

      5.The order is formed and sent through the libp2p library here (<a href="https://github.com/swaponline/swap.core/blob/master/src/swap.orders/SwapOrders.js#L317">https://github.com/swaponline/swap.core/blob/master/src/swap.orders/SwapOrders.js#L317</a> ).

</div>
<div class="swap-image-container"><img class="wp-image-5922 aligncenter" src="https://wiki.swap.online/wp-content/uploads/2019/05/Kartinka-3-room.png" alt="" width="648" height="479" /></div>
6. Every message is signed by the private key from the Ethereum network and then checked through web3.ecrecover (<a href="https://github.com/swaponline/swap.core/blob/master/src/swap.room/SwapRoom.js#L174">https://github.com/swaponline/swap.core/blob/master/src/swap.room/SwapRoom.js#L174</a>)
7. Swap.online dApp receives the avaliable orders and shows it to the users.
<div class="swap-image-container"><img class="wp-image-5938 aligncenter" src="https://wiki.swap.online/wp-content/uploads/2019/05/Kartinka-4-ordera.png" alt="" width="570" height="289" /></div>
8. Moreover, this orderbook is analyzed during the exchange via the simplified interface, where the user enters only the sum for exchange and gets the request with the most profitable order
<div class="swap-image-container"><img class="wp-image-5954 aligncenter" src="https://wiki.swap.online/wp-content/uploads/2019/05/Kartinka-5-gifka.gif" alt="" width="594" height="655" /></div>
Full range of messages transferred via the IPFS system:
<ul>
 	<li>ready</li>
 	<li>user online</li>
 	<li>user offline</li>
 	<li>new orders</li>
 	<li>new order</li>
 	<li>remove order</li>
 	<li>hide orders</li>
 	<li>show orders</li>
 	<li>accept request</li>
 	<li>decline request</li>
 	<li>request swap</li>
 	<li>new order request</li>
 	<li>accept swap request</li>
 	<li>request partial fulfilment</li>
 	<li>accept partial fulfilment</li>
 	<li>decline partial fulfilment</li>
 	<li>new partial fulfilment request</li>
</ul>
and some messages inside the swap.