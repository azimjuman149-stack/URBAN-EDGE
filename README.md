# <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>URBAN EDGE — Business Dashboard</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,Helvetica,sans-serif;
}

:root{
    --bg:#f5f6f8;
    --card:#ffffff;
    --text:#151515;
    --muted:#777;
    --border:#e7e7e7;
    --accent:#111;
    --success:#16a34a;
    --danger:#dc2626;
}

body{
    background:var(--bg);
    color:var(--text);
}

/* SIDEBAR */

.sidebar{
    position:fixed;
    left:0;
    top:0;
    width:250px;
    height:100vh;
    background:#111;
    color:white;
    padding:25px 15px;
    z-index:100;
}

.logo{
    font-size:25px;
    font-weight:800;
    letter-spacing:2px;
    text-align:center;
    margin-bottom:35px;
}

.logo span{
    color:#aaa;
}

.nav{
    display:flex;
    flex-direction:column;
    gap:8px;
}

.nav button{
    background:transparent;
    border:0;
    color:#bbb;
    padding:14px;
    text-align:left;
    border-radius:10px;
    cursor:pointer;
    font-size:15px;
    transition:.2s;
}

.nav button:hover,
.nav button.active{
    background:#292929;
    color:white;
}

.mobile-menu{
    display:none;
}

/* MAIN */

.main{
    margin-left:250px;
    padding:30px;
}

.topbar{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:30px;
}

.topbar h1{
    font-size:28px;
}

.profile{
    display:flex;
    align-items:center;
    gap:10px;
}

.avatar{
    width:42px;
    height:42px;
    border-radius:50%;
    background:#111;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:bold;
}

/* SECTIONS */

.section{
    display:none;
}

.section.active{
    display:block;
}

/* CARDS */

.cards{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:18px;
    margin-bottom:25px;
}

.card{
    background:var(--card);
    border:1px solid var(--border);
    border-radius:15px;
    padding:22px;
}

.card-title{
    color:var(--muted);
    font-size:14px;
    margin-bottom:10px;
}

.card-value{
    font-size:28px;
    font-weight:800;
}

.green{
    color:var(--success);
}

.red{
    color:var(--danger);
}

/* GRID */

.grid{
    display:grid;
    grid-template-columns:2fr 1fr;
    gap:20px;
}

.panel{
    background:white;
    border:1px solid var(--border);
    border-radius:15px;
    padding:22px;
    margin-bottom:20px;
}

.panel h2{
    font-size:19px;
    margin-bottom:18px;
}

/* CHART */

.chart{
    height:280px;
    display:flex;
    align-items:flex-end;
    gap:12px;
    padding-top:20px;
}

.bar{
    flex:1;
    background:#111;
    border-radius:6px 6px 0 0;
    min-height:20px;
    position:relative;
}

.bar span{
    position:absolute;
    bottom:-25px;
    left:50%;
    transform:translateX(-50%);
    font-size:12px;
    color:#777;
}

/* ORDERS */

.search{
    width:100%;
    padding:13px;
    border:1px solid var(--border);
    border-radius:9px;
    margin-bottom:15px;
    outline:none;
}

.table-wrap{
    overflow-x:auto;
}

table{
    width:100%;
    border-collapse:collapse;
}

th,td{
    padding:14px;
    border-bottom:1px solid var(--border);
    text-align:left;
    white-space:nowrap;
}

th{
    font-size:13px;
    color:#777;
}

.status{
    padding:6px 10px;
    border-radius:20px;
    font-size:12px;
    font-weight:bold;
}

.delivered{
    background:#dcfce7;
    color:#166534;
}

.pending{
    background:#fef3c7;
    color:#92400e;
}

.cancelled{
    background:#fee2e2;
    color:#991b1b;
}

/* PRODUCTS */

.product-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:18px;
}

.product{
    background:white;
    border:1px solid var(--border);
    border-radius:14px;
    overflow:hidden;
}

.product-img{
    height:180px;
    background:#eee;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:50px;
}

.product-info{
    padding:17px;
}

.product-info h3{
    margin-bottom:8px;
}

.product-price{
    font-weight:bold;
    font-size:20px;
}

/* BUTTONS */

.btn{
    border:none;
    padding:11px 16px;
    border-radius:9px;
    cursor:pointer;
    font-weight:bold;
}

.btn-dark{
    background:#111;
    color:white;
}

.btn-light{
    background:#eee;
    color:#111;
}

.btn:hover{
    opacity:.85;
}

/* SOCIAL */

.social-grid{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:18px;
}

.social{
    padding:20px;
    border:1px solid var(--border);
    border-radius:14px;
    background:white;
}

.social-top{
    display:flex;
    align-items:center;
    gap:15px;
    margin-bottom:15px;
}

.social-icon{
    width:48px;
    height:48px;
    border-radius:12px;
    background:#111;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:bold;
}

.social p{
    color:#777;
    font-size:13px;
    margin-bottom:15px;
}

/* ADVERTISING */

.ad-box{
    background:#111;
    color:white;
    border-radius:15px;
    padding:25px;
    margin-bottom:20px;
}

.ad-box h2{
    margin-bottom:10px;
}

.ad-box p{
    color:#bbb;
    margin-bottom:18px;
}

.form{
    display:grid;
    gap:12px;
}

.form input,
.form textarea,
.form select{
    width:100%;
    padding:13px;
    border:1px solid var(--border);
    border-radius:9px;
    outline:none;
}

.form textarea{
    min-height:100px;
}

/* MODAL */

.modal{
    display:none;
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.55);
    align-items:center;
    justify-content:center;
    z-index:999;
}

.modal-box{
    background:white;
    padding:25px;
    width:90%;
    max-width:450px;
    border-radius:15px;
}

.modal-box h2{
    margin-bottom:20px;
}

/* RESPONSIVE */

@media(max-width:1000px){

    .cards{
        grid-template-columns:repeat(2,1fr);
    }

    .grid{
        grid-template-columns:1fr;
    }

    .product-grid{
        grid-template-columns:repeat(2,1fr);
    }
}

@media(max-width:700px){

    .sidebar{
        display:none;
    }

    .main{
        margin-left:0;
        padding:18px;
    }

    .mobile-menu{
        display:block;
        position:fixed;
        bottom:15px;
        left:15px;
        right:15px;
        background:#111;
        border-radius:15px;
        padding:10px;
        z-index:200;
        display:flex;
        justify-content:space-around;
    }

    .mobile-menu button{
        border:0;
        background:none;
        color:white;
        padding:8px;
        font-size:12px;
    }

    .cards{
        grid-template-columns:1fr 1fr;
        gap:10px;
    }

    .card{
        padding:16px;
    }

    .card-value{
        font-size:22px;
    }

    .product-grid,
    .social-grid{
        grid-template-columns:1fr;
    }

    .topbar h1{
        font-size:22px;
    }
}
</style>
</head>

<body>

<!-- SIDEBAR -->

<aside class="sidebar">

<div class="logo">
URBAN <span>EDGE</span>
</div>

<div class="nav">

<button class="active" onclick="showSection('dashboard',this)">
📊 Dashboard
</button>

<button onclick="showSection('orders',this)">
📦 Orders
</button>

<button onclick="showSection('products',this)">
🛍️ Products
</button>

<button onclick="showSection('profit',this)">
💰 Profit
</button>

<button onclick="showSection('social',this)">
📱 Social Media
</button>

<button onclick="showSection('advertising',this)">
📢 Advertising
</button>

<button onclick="showSection('settings',this)">
⚙️ Settings
</button>

</div>

</aside>


<!-- MOBILE NAV -->

<div class="mobile-menu">

<button onclick="showSection('dashboard')">📊<br>Home</button>
<button onclick="showSection('orders')">📦<br>Orders</button>
<button onclick="showSection('products')">🛍️<br>Products</button>
<button onclick="showSection('social')">📱<br>Social</button>
<button onclick="showSection('settings')">⚙️<br>More</button>

</div>


<main class="main">

<!-- TOP BAR -->

<div class="topbar">

<h1 id="pageTitle">Dashboard</h1>

<div class="profile">
<div>
<strong>URBAN EDGE</strong>
</div>
<div class="avatar">UE</div>
</div>

</div>


<!-- DASHBOARD -->

<section id="dashboard" class="section active">

<div class="cards">

<div class="card">
<div class="card-title">Total Sales</div>
<div class="card-value">₹48,950</div>
<div class="green">↑ 18.4%</div>
</div>

<div class="card">
<div class="card-title">Orders</div>
<div class="card-value">126</div>
<div class="green">↑ 12.2%</div>
</div>

<div class="card">
<div class="card-title">Profit</div>
<div class="card-value">₹16,840</div>
<div class="green">↑ 15.8%</div>
</div>

<div class="card">
<div class="card-title">Products</div>
<div class="card-value">32</div>
<div>Active products</div>
</div>

</div>


<div class="grid">

<div class="panel">

<h2>Sales Overview</h2>

<div class="chart">

<div class="bar" style="height:35%"><span>Mon</span></div>
<div class="bar" style="height:48%"><span>Tue</span></div>
<div class="bar" style="height:42%"><span>Wed</span></div>
<div class="bar" style="height:70%"><span>Thu</span></div>
<div class="bar" style="height:58%"><span>Fri</span></div>
<div class="bar" style="height:85%"><span>Sat</span></div>
<div class="bar" style="height:65%"><span>Sun</span></div>

</div>

</div>


<div class="panel">

<h2>Quick Actions</h2>

<button class="btn btn-dark" onclick="openModal()">
+ Add Product
</button>

<br><br>

<button class="btn btn-light" onclick="showSection('orders')">
View Orders
</button>

<br><br>

<button class="btn btn-light" onclick="showSection('advertising')">
Create Advertisement
</button>

</div>

</div>


<div class="panel">

<h2>Recent Orders</h2>

<div class="table-wrap">

<table>

<thead>
<tr>
<th>Order</th>
<th>Customer</th>
<th>Product</th>
<th>Amount</th>
<th>Status</th>
</tr>
</thead>

<tbody id="recentOrders">

<tr>
<td>#UE1001</td>
<td>Customer 1</td>
<td>Classic Watch</td>
<td>₹999</td>
<td><span class="status delivered">Delivered</span></td>
</tr>

<tr>
<td>#UE1002</td>
<td>Customer 2</td>
<td>Urban Bracelet</td>
<td>₹499</td>
<td><span class="status pending">Pending</span></td>
</tr>

<tr>
<td>#UE1003</td>
<td>Customer 3</td>
<td>Premium Watch</td>
<td>₹1,499</td>
<td><span class="status delivered">Delivered</span></td>
</tr>

</tbody>

</table>

</div>

</div>

</section>


<!-- ORDERS -->

<section id="orders" class="section">

<div class="panel">

<h2>Order Management</h2>

<input
class="search"
placeholder="Search order, customer or product..."
onkeyup="searchOrders(this.value)"
>

<div class="table-wrap">

<table id="ordersTable">

<thead>
<tr>
<th>Order ID</th>
<th>Customer</th>
<th>Product</th>
<th>Cost</th>
<th>Sale</th>
<th>Profit</th>
<th>Status</th>
</tr>
</thead>

<tbody>

<tr>
<td>#UE1001</td>
<td>Customer 1</td>
<td>Classic Watch</td>
<td>₹600</td>
<td>₹999</td>
<td class="green">₹399</td>
<td><span class="status delivered">Delivered</span></td>
</tr>

<tr>
<td>#UE1002</td>
<td>Customer 2</td>
<td>Urban Bracelet</td>
<td>₹250</td>
<td>₹499</td>
<td class="green">₹249</td>
<td><span class="status pending">Pending</span></td>
</tr>

<tr>
<td>#UE1003</td>
<td>Customer 3</td>
<td>Premium Watch</td>
<td>₹900</td>
<td>₹1,499</td>
<td class="green">₹599</td>
<td><span class="status delivered">Delivered</span></td>
</tr>

</tbody>

</table>

</div>

</div>

</section>


<!-- PRODUCTS -->

<section id="products" class="section">

<div class="panel">

<div style="display:flex;justify-content:space-between;align-items:center">

<h2>My Products</h2>

<button class="btn btn-dark" onclick="openModal()">
+ Add Product
</button>

</div>

<br>

<div class="product-grid" id="productGrid">

<div class="product">

<div class="product-img">⌚</div>

<div class="product-info">

<h3>Classic Watch</h3>

<p>Fashion accessory</p>

<br>

<div class="product-price">₹999</div>

<br>

<button class="btn btn-light">
Edit
</button>

</div>

</div>


<div class="product">

<div class="product-img">💎</div>

<div class="product-info">

<h3>Urban Bracelet</h3>

<p>Premium accessory</p>

<br>

<div class="product-price">₹499</div>

<br>

<button class="btn btn-light">
Edit
</button>

</div>

</div>


<div class="product">

<div class="product-img">⌚</div>

<div class="product-info">

<h3>Premium Watch</h3>

<p>Luxury collection</p>

<br>

<div class="product-price">₹1,499</div>

<br>

<button class="btn btn-light">
Edit
</button>

</div>

</div>

</div>

</div>

</section>


<!-- PROFIT -->

<section id="profit" class="section">

<div class="cards">

<div class="card">
<div class="card-title">Revenue</div>
<div class="card-value">₹48,950</div>
</div>

<div class="card">
<div class="card-title">Product Cost</div>
<div class="card-value">₹28,200</div>
</div>

<div class="card">
<div class="card-title">Advertising</div>
<div class="card-value">₹3,910</div>
</div>

<div class="card">
<div class="card-title">Net Profit</div>
<div class="card-value green">₹16,840</div>
</div>

</div>


<div class="panel">

<h2>Profit Calculator</h2>

<div class="form">

<input id="buyPrice" type="number" placeholder="Product buying price">

<input id="sellPrice" type="number" placeholder="Selling price">

<input id="shipping" type="number" placeholder="Shipping cost">

<input id="adsCost" type="number" placeholder="Advertising cost">

<button class="btn btn-dark" onclick="calculateProfit()">
Calculate Profit
</button>

<h2 id="profitResult">Profit: ₹0</h2>

</div>

</div>

</section>


<!-- SOCIAL -->

<section id="social" class="section">

<div class="panel">

<h2>Social Media Accounts</h2>

<p style="color:#777;margin-bottom:20px">
Connect your business accounts through official account authorization.
Do not enter your social-media passwords into this website.
</p>

<div class="social-grid">

<div class="social">

<div class="social-top">
<div class="social-icon">IG</div>
<h3>Instagram</h3>
</div>

<p>
Connect your Instagram professional account for publishing,
analytics and advertising workflows.
</p>

<button class="btn btn-dark" onclick="connectSocial('Instagram')">
Connect Instagram
</button>

</div>


<div class="social">

<div class="social-top">
<div class="social-icon">FB</div>
<h3>Facebook</h3>
</div>

<p>
Connect your Facebook Page for business management and
advertising.
</p>

<button class="btn btn-dark" onclick="connectSocial('Facebook')">
Connect Facebook
</button>

</div>


<div class="social">

<div class="social-top">
<div class="social-icon">T</div>
<h3>Threads</h3>
</div>

<p>
Connect your Threads account through the supported official
authentication system.
</p>

<button class="btn btn-dark" onclick="connectSocial('Threads')">
Connect Threads
</button>

</div>


<div class="social">

<div class="social-top">
<div class="social-icon">YT</div>
<h3>YouTube</h3>
</div>

<p>
Connect your YouTube channel for video-related management
and analytics.
</p>

<button class="btn btn-dark" onclick="connectSocial('YouTube')">
Connect YouTube
</button>

</div>

</div>

</div>

</section>


<!-- ADVERTISING -->

<section id="advertising" class="section">

<div class="ad-box">

<h2>📢 Advertising Center</h2>

<p>
Create campaigns and keep your product links organized for
your social-media promotions.
</p>

<button class="btn btn-light" onclick="openInstagramAd()">
Instagram Advertising
</button>

</div>


<div class="panel">

<h2>Instagram Product Advertisement</h2>

<div class="form">

<input
id="instagramLink"
placeholder="Product URL"
/>

<textarea
id="instagramCaption"
placeholder="Advertisement caption..."
></textarea>

<button class="btn btn-dark" onclick="createInstagramAd()">
Create Instagram Ad Link
</button>

<div id="instagramOutput"></div>

</div>

</div>


<div class="panel">

<h2>YouTube Product Promotion</h2>

<p style="color:#777;margin-bottom:15px">
Create a product link that you can use with your YouTube
promotion workflow.
</p>

<div class="form">

<select id="youtubeProduct">

<option>Classic Watch — ₹999</option>
<option>Urban Bracelet — ₹499</option>
<option>Premium Watch — ₹1,499</option>

</select>

<input
id="youtubeProductUrl"
placeholder="Your product page URL"
/>

<button class="btn btn-dark" onclick="createYoutubeLink()">
Generate Product Link
</button>

<div id="youtubeOutput"></div>

</div>

</div>

</section>


<!-- SETTINGS -->

<section id="settings" class="section">

<div class="panel">

<h2>Store Settings</h2>

<div class="form">

<input value="URBAN EDGE" placeholder="Store name">

<input placeholder="Business email">

<input placeholder="Phone number">

<input placeholder="Website URL">

<textarea placeholder="Store description"></textarea>

<button class="btn btn-dark" onclick="saveSettings()">
Save Settings
</button>

</div>

</div>

</section>

</main>


<!-- ADD PRODUCT MODAL -->

<div class="modal" id="productModal">

<div class="modal-box">

<h2>Add Product</h2>

<div class="form">

<input id="newProductName" placeholder="Product name">

<input id="newProductPrice" type="number" placeholder="Selling price">

<input id="newProductCost" type="number" placeholder="Buying price">

<input id="newProductImage" placeholder="Product image URL">

<button class="btn btn-dark" onclick="addProduct()">
Add Product
</button>

<button class="btn btn-light" onclick="closeModal()">
Cancel
</button>

</div>

</div>

</div>


<script>

/* SECTION NAVIGATION */

function showSection(section,button){

document.querySelectorAll(".section").forEach(
s=>s.classList.remove("active")
);

document.getElementById(section).classList.add("active");

document.querySelectorAll(".nav button").forEach(
b=>b.classList.remove("active")
);

if(button){
button.classList.add("active");
}

let titles={
dashboard:"Dashboard",
orders:"Orders",
products:"Products",
profit:"Profit & Analytics",
social:"Social Media",
advertising:"Advertising Center",
settings:"Settings"
};

document.getElementById("pageTitle").innerText=titles[section];

window.scrollTo(0,0);

}


/* PRODUCT MODAL */

function openModal(){
document.getElementById("productModal").style.display="flex";
}

function closeModal(){
document.getElementById("productModal").style.display="none";
}


/* ADD PRODUCT */

function addProduct(){

let name=document.getElementById("newProductName").value;
let price=document.getElementById("newProductPrice").value;
let image=document.getElementById("newProductImage").value;

if(!name || !price){
alert("Please enter product name and price.");
return;
}

let product=document.createElement("div");

product.className="product";

product.innerHTML=`

<div class="product-img">
${image ?
`<img src="${image}" style="width:100%;height:100%;object-fit:cover">`
:"🛍️"}
</div>

<div class="product-info">

<h3>${name}</h3>

<p>New product</p>

<br>

<div class="product-price">₹${price}</div>

<br>

<button class="btn btn-light">
Edit
</button>

</div>
`;

document.getElementById("productGrid").appendChild(product);

closeModal();

document.getElementById("newProductName").value="";
document.getElementById("newProductPrice").value="";
document.getElementById("newProductCost").value="";
document.getElementById("newProductImage").value="";

alert("Product added successfully!");

}


/* SEARCH ORDERS */

function searchOrders(value){

value=value.toLowerCase();

let rows=document.querySelectorAll("#ordersTable tbody tr");

rows.forEach(row=>{

let text=row.innerText.toLowerCase();

row.style.display=text.includes(value) ? "" : "none";

});

}


/* PROFIT CALCULATOR */

function calculateProfit(){

let buy=Number(document.getElementById("buyPrice").value)||0;
let sell=Number(document.getElementById("sellPrice").value)||0;
let shipping=Number(document.getElementById("shipping").value)||0;
let ads=Number(document.getElementById("adsCost").value)||0;

let profit=sell-buy-shipping-ads;

document.getElementById("profitResult").innerText=
"Profit: ₹"+profit;

}


/* SOCIAL CONNECTION DEMO */

function connectSocial(platform){

alert(
platform+
" connection selected.\n\n"+
"Production version: this button must open the official OAuth authorization flow."
);

}


/* INSTAGRAM AD */

function createInstagramAd(){

let link=document.getElementById("instagramLink").value;
let caption=document.getElementById("instagramCaption").value;

if(!link){
alert("Enter your product URL.");
return;
}

document.getElementById("instagramOutput").innerHTML=`

<br>

<div class="card">

<strong>Advertisement Ready</strong>

<p style="margin-top:8px;color:#777">
${caption}
</p>

<br>

<a href="${link}" target="_blank">
<button class="btn btn-dark">
Open Product
</button>
</a>

</div>

`;

}


/* INSTAGRAM ADS */

function openInstagramAd(){

window.open(
"https://www.facebook.com/business/ads",
"_blank"
);

}


/* YOUTUBE PRODUCT LINK */

function createYoutubeLink(){

let product=document.getElementById("youtubeProduct").value;
let url=document.getElementById("youtubeProductUrl").value;

if(!url){
alert("Enter your product page URL.");
return;
}

document.getElementById("youtubeOutput").innerHTML=`

<br>

<div class="card">

<strong>${product}</strong>

<p style="color:#777;margin:8px 0">
Product promotion link generated.
</p>

<a href="${url}" target="_blank">
<button class="btn btn-dark">
Open Product
</button>
</a>

</div>

`;

}


/* SETTINGS */

function saveSettings(){

alert("Store settings saved in this demo.");

}

</script>

</body>
</html>-EDGE
