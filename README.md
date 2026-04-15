<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Maro eCommerce Store</title>
  <style>
    :root{
      --bg:#ffffff;
      --text:#111;
      --card:#f3f3f3;
      --accent:#6a5af9;
    }body.dark{
  --bg:#0e0e11;
  --text:#fff;
  --card:#1c1c22;
}

body{
  margin:0;
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:var(--text);
  transition:0.3s;
}

header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px 20px;
  position:sticky;
  top:0;
  background:var(--card);
  backdrop-filter:blur(10px);
  z-index:10;
}

.hero{
  text-align:center;
  padding:80px 20px;
  background:linear-gradient(135deg,#6a5af9,#00c6ff);
  color:white;
}

.btn{
  padding:10px 15px;
  border:none;
  border-radius:10px;
  cursor:pointer;
  background:var(--accent);
  color:white;
  margin-top:10px;
  display:inline-block;
  text-decoration:none;
}

.container{
  padding:20px;
}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:15px;
}

.card{
  background:var(--card);
  padding:15px;
  border-radius:15px;
  transition:0.3s;
}

.card:hover{
  transform:translateY(-8px);
}

.card img{
  width:100%;
  border-radius:10px;
}

.cart{
  position:fixed;
  right:20px;
  bottom:20px;
  background:var(--card);
  padding:15px;
  border-radius:15px;
  width:220px;
  box-shadow:0 10px 30px rgba(0,0,0,0.2);
}

footer{
  text-align:center;
  padding:20px;
  background:var(--card);
  margin-top:30px;
}

  </style>
</head>
<body><header>
  <h2>🛒 Maro Store</h2>
  <button onclick="toggle()">🌙</button>
</header><section class="hero">
  <h1>Your Target Is Here</h1>
  <p>Modern eCommerce Store</p>
  <a class="btn" href="#products">Shop Now</a>
</section><div class="container">
  <h2>Products</h2>
  <div class="grid" id="products"></div>
</div><div class="cart">
  <h3>Cart 🛒</h3>
  <div id="cartItems">Empty</div>
  <p id="total">Total: $0</p>
</div><footer>
  <p>© 2026 Maro Store</p>
</footer><script>
const products=[
  {id:1,name:"Headphones",price:25,img:"https://via.placeholder.com/200"},
  {id:2,name:"Watch",price:40,img:"https://via.placeholder.com/200"},
  {id:3,name:"Shoes",price:60,img:"https://via.placeholder.com/200"}
];

let cart=JSON.parse(localStorage.getItem("cart"))||[];

function renderProducts(){
  const box=document.getElementById("products");
  box.innerHTML="";
  products.forEach(p=>{
    box.innerHTML+=`
      <div class='card'>
        <img src='${p.img}' />
        <h3>${p.name}</h3>
        <p>$${p.price}</p>
        <button class='btn' onclick='addToCart(${p.id})'>Add</button>
      </div>
    `;
  });
}

function addToCart(id){
  const item=products.find(p=>p.id===id);
  cart.push(item);
  localStorage.setItem("cart",JSON.stringify(cart));
  renderCart();
}

function renderCart(){
  const box=document.getElementById("cartItems");
  let total=0;
  if(cart.length===0){box.innerHTML="Empty";}
  else{
    box.innerHTML="";
    cart.forEach(c=>{
      total+=c.price;
      box.innerHTML+=`<p>${c.name} - $${c.price}</p>`;
    });
  }
  document.getElementById("total").innerText="Total: $"+total;
}

function toggle(){
  document.body.classList.toggle("dark");
}

renderProducts();
renderCart();
</script></body>
</html>
