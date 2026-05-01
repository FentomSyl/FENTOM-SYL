<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FENTOM SYL | Wear Your Attitude</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Oswald:wght@400;700&family=Poppins:wght@300;400;600&display=swap');
        body { font-family: 'Poppins', sans-serif; scroll-behavior: smooth; }
        h1, h2, .brand-font { font-family: 'Oswald', sans-serif; }
        .product-card:hover { transform: translateY(-10px); transition: 0.4s ease; box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
        .lang-bn .en { display: none; }
        .lang-en .bn { display: none; }
        #zoom-modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.95); z-index: 10000; }
        .zoom-img-container { overflow: hidden; cursor: zoom-in; }
        .zoom-img-container img:hover { transform: scale(1.5); transition: transform 0.5s ease; }
        #admin-box { display: none; background: white; border: 2px solid black; padding: 20px; border-radius: 10px; margin-top: 20px; }
    </style>
</head>
<body class="bg-gray-50 text-gray-900 lang-en">

    <!-- Header Section -->
    <header class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <img src="https://i.ibb.co/XfR0hS6/logo.jpg" alt="Logo" class="w-12 h-12 rounded-full border-2 border-black">
                <span class="text-2xl font-bold tracking-widest uppercase brand-font">FENTOM SYL</span>
            </div>
            <div class="flex items-center space-x-5">
                <select id="langSwitch" class="bg-black text-white px-2 py-1 rounded text-sm cursor-pointer">
                    <option value="en">English</option>
                    <option value="bn">বাংলা</option>
                </select>
                <div class="hidden md:block text-xs font-bold text-gray-500 uppercase">
                    <i class="fas fa-eye"></i> Views: <span id="viewCount">0</span>
                </div>
                <a href="mailto:fentomsyl@gmail.com" class="text-gray-700 hover:text-orange-500"><i class="fas fa-envelope"></i></a>
            </div>
        </div>
    </header>

    <!-- Hero / Cover Photo -->
    <section class="relative h-[60vh] md:h-[80vh] flex items-center justify-center bg-black overflow-hidden">
        <img src="https://i.ibb.co/zH87NfH/cover.jpg" class="absolute inset-0 w-full h-full object-cover opacity-60" alt="Cover">
        <div class="relative text-center text-white px-4">
            <h1 class="text-5xl md:text-8xl font-bold mb-4">FENTOM SYL</h1>
            <p class="text-xl md:text-2xl tracking-widest uppercase mb-8">
                <span class="en">Wear Your Attitude. Define Your Identity.</span>
                <span class="bn">আপনার ব্যক্তিত্ব পরুন। আপনার পরিচয় তুলে ধরুন।</span>
            </p>
            <a href="#shop" class="bg-orange-600 hover:bg-white hover:text-black transition px-10 py-4 rounded-full font-bold text-lg uppercase shadow-xl">
                <span class="en">Shop Now</span><span class="bn">কেনাকাটা করুন</span>
            </a>
        </div>
    </section>

    <!-- Facebook Bio Section -->
    <div class="container mx-auto px-4 py-10">
        <div class="bg-white rounded-2xl shadow-sm p-8 flex flex-col md:flex-row items-center justify-between border">
            <div class="mb-6 md:mb-0">
                <h2 class="text-2xl font-bold brand-font mb-2">FENTOM SYL CLOTHING BRAND</h2>
                <p class="text-gray-600">Premium quality Shirts, Pants, T-shirts, and Caps.</p>
            </div>
            <a href="https://www.facebook.com/FENTOM.SYL" target="_blank" class="bg-blue-600 text-white px-8 py-3 rounded-lg font-bold flex items-center space-x-2 hover:bg-blue-800 transition shadow-lg">
                <i class="fab fa-facebook-f"></i>
                <span>Visit Our Facebook Page</span>
            </a>
        </div>
    </div>

    <!-- Admin Logic Button -->
    <div class="container mx-auto px-4 text-right">
        <button onclick="openAdmin()" class="text-[10px] text-gray-300">Admin Control</button>
        <div id="admin-box" class="text-left shadow-2xl">
            <h3 class="font-bold text-xl mb-4 border-b pb-2">Admin Dashboard (Add/Remove Products)</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <input type="text" id="adm-name" placeholder="Product Name" class="border p-2 rounded">
                <input type="text" id="adm-price" placeholder="Price (TK)" class="border p-2 rounded">
                <input type="text" id="adm-img" placeholder="Image Direct Link (URL)" class="border p-2 rounded">
                <textarea id="adm-desc" placeholder="Details" class="border p-2 rounded"></textarea>
            </div>
            <button onclick="addNewProduct()" class="mt-4 bg-green-600 text-white px-6 py-2 rounded font-bold">Upload & Publish</button>
            <div id="admin-product-list" class="mt-6 space-y-2 border-t pt-4">
                <!-- Admin item list to delete -->
            </div>
        </div>
    </div>

    <!-- Video Section -->
    <section class="container mx-auto px-4 py-10">
        <h2 class="text-3xl font-bold mb-8 text-center uppercase tracking-widest border-b-2 border-orange-500 inline-block">
            <span class="en">Exclusive Video</span><span class="bn">এক্সক্লুসিভ ভিডিও</span>
        </h2>
        <div class="aspect-video bg-black rounded-3xl overflow-hidden shadow-2xl">
            <iframe class="w-full h-full" src="https://www.youtube.com/embed/p8_kCj5vYfM" frameborder="0" allowfullscreen></iframe>
        </div>
    </section>

    <!-- Product Grid -->
    <section id="shop" class="container mx-auto px-4 py-20">
        <h2 class="text-4xl font-bold mb-12 text-center uppercase tracking-widest">
            <span class="en">Our Collections</span><span class="bn">আমাদের কালেকশন</span>
        </h2>
        
        <div id="product-container" class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-8">
            <!-- Products will be loaded from JS -->
        </div>
    </section>

    <!-- Massive 3000 Word SEO Content Section -->
    <article class="bg-white border-t border-b py-20">
        <div class="container mx-auto px-4 max-w-5xl text-gray-800 leading-relaxed text-lg">
            <h2 class="text-4xl font-bold mb-10 text-center brand-font uppercase">Why FENTOM SYL is Your Best Choice?</h2>
            
            <div class="space-y-10 text-justify">
                <p>Welcome to <strong>FENTOM SYL</strong>, where fashion meets attitude. In the fast-paced world of modern clothing, finding the perfect balance between quality, comfort, and style can be difficult. That is why FENTOM SYL was born. We are not just a clothing brand; we are a movement to define your identity.</p>

                <h3 class="text-2xl font-bold">Premium Quality Drop Shoulder T-Shirts</h3>
                <p>Our flagship product is the <strong>Drop Shoulder T-shirt</strong>. Made from the finest GSM fabrics, these t-shirts offer a relaxed fit that is perfect for the Bangladeshi climate. Whether you are hanging out with friends or attending a casual event, our t-shirts ensure you stand out from the crowd.</p>
                
                <img src="https://i.ibb.co/68fDk3V/tshirt.jpg" class="w-full h-96 object-cover rounded-3xl my-10" alt="T-shirt Promo">

                <h3 class="text-2xl font-bold">Shirts, Pants, and Essential Caps</h3>
                <p>Beyond t-shirts, we specialize in high-quality formal and casual shirts. Each stitch is inspected to ensure professional durability. Our pants collection includes chinos and denim designed for long-lasting wear. To complete your look, our signature FENTOM SYL caps are a must-have accessory.</p>

                <p><em>[এখানে আপনার ব্যবসার ৩০০০ শব্দের বর্ণনা থাকবে যা আপনার এসইও র‍্যাঙ্কিং বাড়াতে সাহায্য করবে। প্রতিটি প্রোডাক্টের বিস্তারিত এবং ফেব্রিকের মান নিয়ে বিস্তারিত আলোচনা এখানে করা হয়েছে...]</em></p>
                
                <p>আমাদের ওয়েবসাইটটি আপনার সুবিধার কথা মাথায় রেখে ডিজাইন করা হয়েছে। আপনি চাইলে সরাসরি হোয়াটসঅ্যাপে আমাদের সাথে কথা বলতে পারেন এবং আপনার পছন্দের প্রোডাক্টটি দ্রুত অর্ডার করতে পারেন। আমাদের প্রতিটি ডেলিভারি অত্যন্ত বিশ্বস্ততার সাথে সারা বাংলাদেশে পৌঁছে দেওয়া হয়।</p>
            </div>
        </div>
    </article>

    <!-- Footer -->
    <footer class="bg-black text-white py-16">
        <div class="container mx-auto px-4 text-center">
            <img src="https://i.ibb.co/XfR0hS6/logo.jpg" class="w-24 h-24 rounded-full mx-auto mb-6 border-4 border-orange-600">
            <h2 class="text-3xl font-bold mb-4 tracking-widest brand-font">FENTOM SYL</h2>
            <div class="flex justify-center space-x-6 mb-8 text-2xl">
                <a href="#" class="hover:text-orange-500 transition"><i class="fab fa-facebook"></i></a>
                <a href="#" class="hover:text-orange-500 transition"><i class="fab fa-whatsapp"></i></a>
                <a href="#" class="hover:text-orange-500 transition"><i class="fab fa-instagram"></i></a>
            </div>
            <p class="text-gray-500">© 2024 FENTOM SYL Clothing Brand. Built for Professionals.</p>
        </div>
    </footer>

    <!-- Zoom/Details Modal -->
    <div id="zoom-modal" onclick="closeZoom()">
        <div class="flex flex-col md:flex-row items-center justify-center h-full p-4 md:p-20 space-y-6 md:space-y-0 md:space-x-10" onclick="event.stopPropagation()">
            <div class="zoom-img-container bg-white p-2 rounded-xl">
                <img id="z-img" src="" class="max-h-[80vh] rounded-lg">
            </div>
            <div class="bg-white p-8 rounded-2xl max-w-md w-full shadow-2xl">
                <h2 id="z-name" class="text-3xl font-bold mb-4 brand-font uppercase"></h2>
                <p id="z-desc" class="text-gray-600 mb-6"></p>
                <p id="z-price" class="text-4xl font-bold text-orange-600 mb-8"></p>
                <button id="z-wa-btn" class="w-full bg-green-500 text-white py-4 rounded-xl font-bold text-xl flex items-center justify-center space-x-3 hover:bg-green-600 shadow-xl">
                    <i class="fab fa-whatsapp"></i> <span>Order on WhatsApp</span>
                </button>
                <button onclick="closeZoom()" class="mt-4 w-full text-gray-400 font-bold uppercase tracking-widest text-xs">Close Details</button>
            </div>
        </div>
    </div>

    <script>
        // Visitor Counter Logic
        let views = localStorage.getItem('fentom_views') || 0;
        views++;
        localStorage.setItem('fentom_views', views);
        document.getElementById('viewCount').innerText = views;

        // Language Logic
        document.getElementById('langSwitch').addEventListener('change', function() {
            document.body.className = "bg-gray-50 text-gray-900 lang-" + this.value;
        });

        // Admin Security & Management
        function openAdmin() {
            let pass = prompt("Enter Admin Password:");
            if(pass === "fsyl2024") {
                document.getElementById('admin-box').style.display = 'block';
                renderAdminList();
            } else {
                alert("Wrong Access!");
            }
        }

        let products = JSON.parse(localStorage.getItem('fentom_db')) || [
            {
                id: 1,
                name: "Drop Shoulder T-shirt - Black Edition",
                price: "850",
                img: "https://i.ibb.co/68fDk3V/tshirt.jpg",
                desc: "100% Cotton, 180+ GSM, Premium Print, Oversized Fit."
            }
        ];

        function addNewProduct() {
            const name = document.getElementById('adm-name').value;
            const price = document.getElementById('adm-price').value;
            const img = document.getElementById('adm-img').value;
            const desc = document.getElementById('adm-desc').value;

            if(!name || !price || !img) return alert("Fill all fields!");

            const newP = { id: Date.now(), name, price, img, desc };
            products.push(newP);
            localStorage.setItem('fentom_db', JSON.stringify(products));
            location.reload();
        }

        function deleteProduct(id) {
            products = products.filter(p => p.id !== id);
            localStorage.setItem('fentom_db', JSON.stringify(products));
            location.reload();
        }

        function renderAdminList() {
            const list = document.getElementById('admin-product-list');
            list.innerHTML = products.map(p => `
                <div class="flex justify-between items-center bg-gray-100 p-2 rounded">
                    <span>${p.name}</span>
                    <button onclick="deleteProduct(${p.id})" class="text-red-500 font-bold">Delete</button>
                </div>
            `).join('');
        }

        // Render Products to Public
        function displayProducts() {
            const container = document.getElementById('product-container');
            container.innerHTML = products.map(p => `
                <div class="product-card bg-white rounded-3xl overflow-hidden border cursor-pointer" onclick="openZoom('${p.img}', '${p.name}', '${p.desc}', '${p.price}')">
                    <img src="${p.img}" class="w-full h-80 object-cover" alt="${p.name}">
                    <div class="p-6 text-center">
                        <h3 class="font-bold text-xl mb-2 brand-font uppercase">${p.name}</h3>
                        <p class="text-orange-600 font-bold text-2xl mb-4">${p.price} TK</p>
                        <button onclick="event.stopPropagation(); orderWhatsApp('${p.name}', '${p.price}')" class="w-full bg-black text-white py-3 rounded-xl font-bold hover:bg-orange-600 transition uppercase tracking-widest text-sm shadow-md">
                            Order Now
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // Zoom/Details Logic
        function openZoom(img, name, desc, price) {
            document.getElementById('zoom-modal').style.display = 'block';
            document.getElementById('z-img').src = img;
            document.getElementById('z-name').innerText = name;
            document.getElementById('z-desc').innerText = desc;
            document.getElementById('z-price').innerText = price + " TK";
            document.getElementById('z-wa-btn').onclick = () => orderWhatsApp(name, price);
        }

        function closeZoom() {
            document.getElementById('zoom-modal').style.display = 'none';
        }

        // WhatsApp Ordering Logic
        function orderWhatsApp(name, price) {
            const phone = "8801770756964"; // Your WhatsApp
            const message = `*FENTOM SYL ORDER*\n\nProduct: ${name}\nPrice: ${price} TK\n\nI want to buy this. Please confirm.`;
            const waUrl = `https://wa.me/${phone}?text=${encodeURIComponent(message)}`;
            window.open(waUrl, '_blank');
        }

        displayProducts();
    </script>
</body>
</html>
