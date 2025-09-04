<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Motos El Salvador</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 font-sans">
  
  <!-- Header -->
  <header class="bg-red-600 text-white p-5 flex justify-between items-center shadow-md">
    <h1 class="text-2xl font-bold">Motos El Salvador</h1>
    <nav class="space-x-6 hidden md:flex">
      <a href="#catalogo" class="hover:underline">Catálogo</a>
      <a href="https://www.facebook.com/jonaeduar07" target="_blank" class="hover:underline">Facebook</a>
    </nav>
  </header>

  <!-- Hero -->
  <section class="text-center py-16 bg-gray-200 shadow-inner">
    <h2 class="text-4xl font-bold mb-4">🏍️ ¡Encuentra tu moto ideal!</h2>
    <p class="text-lg text-gray-700 mb-6">Modelos nuevos, planes de financiamiento y entrega inmediata.</p>
    <a href="#catalogo" class="px-6 py-3 bg-red-600 text-white rounded-lg hover:bg-red-700">Ver Catálogo</a>
  </section>

  <!-- Buscador y Filtros -->
  <section class="p-8">
    <div class="flex flex-col md:flex-row justify-between items-center mb-6 gap-4">
      <input id="searchInput" type="text" placeholder="🔍 Buscar moto..."
             class="w-full md:w-1/2 px-4 py-2 border rounded-lg shadow-sm focus:outline-none focus:ring-2 focus:ring-red-600">
      <select id="filterSelect" class="px-4 py-2 border rounded-lg shadow-sm">
        <option value="all">Todas</option>
        <option value="hero">Hero</option>
        <option value="freedom">Freedom</option>
        <option value="kayo">Kayo</option>
      </select>
    </div>

    <!-- Catálogo -->
    <div id="catalogo" class="grid sm:grid-cols-2 md:grid-cols-3 gap-6">
      
      <!-- Moto Card -->
      <div class="bg-white shadow-lg rounded-xl overflow-hidden catalog-item" data-brand="hero" data-name="Hero Xtec 150">
        <img src="images/moto1.jpg" alt="Hero Xtec 150" class="w-full h-48 object-cover">
        <div class="p-4">
          <h3 class="text-xl font-semibold">Hero Xtec 150</h3>
          <p class="text-gray-600">Prima desde $225 - Cuotas desde $113</p>
          <a href="https://wa.me/50360730308?text=Hola,%20me%20interesa%20la%20Hero%20Xtec%20150"
             target="_blank"
             class="block mt-3 bg-green-500 text-white text-center py-2 rounded-lg hover:bg-green-600">
             Consultar en WhatsApp
          </a>
        </div>
      </div>

      <!-- Moto Card -->
      <div class="bg-white shadow-lg rounded-xl overflow-hidden catalog-item" data-brand="freedom" data-name="Freedom CR1 150">
        <img src="images/moto2.jpg" alt="Freedom CR1 150" class="w-full h-48 object-cover">
        <div class="p-4">
          <h3 class="text-xl font-semibold">Freedom CR1 150</h3>
          <p class="text-gray-600">Prima desde $155 - Cuotas desde $84</p>
          <a href="https://wa.me/50360730308?text=Hola,%20quiero%20información%20sobre%20la%20Freedom%20CR1%20150"
             target="_blank"
             class="block mt-3 bg-green-500 text-white text-center py-2 rounded-lg hover:bg-green-600">
             Consultar en WhatsApp
          </a>
        </div>
      </div>

      <!-- Moto Card -->
      <div class="bg-white shadow-lg rounded-xl overflow-hidden catalog-item" data-brand="kayo" data-name="Kayo A50">
        <img src="images/moto3.jpg" alt="Kayo A50" class="w-full h-48 object-cover">
        <div class="p-4">
          <h3 class="text-xl font-semibold">Kayo A50</h3>
          <p class="text-gray-600">Moto infantil - Velocidad segura</p>
          <a href="https://wa.me/50360730308?text=Hola,%20me%20interesa%20la%20Kayo%20A50"
             target="_blank"
             class="block mt-3 bg-green-500 text-white text-center py-2 rounded-lg hover:bg-green-600">
             Consultar en WhatsApp
          </a>
        </div>
      </div>

    </div>
  </section>

  <!-- Botón flotante WhatsApp -->
  <a href="https://wa.me/50360730308?text=Hola,%20quiero%20más%20información%20sobre%20las%20motos"
     target="_blank"
     class="fixed bottom-5 right-5 bg-green-500 text-white p-4 rounded-full shadow-lg hover:bg-green-600">
    💬
  </a>

  <!-- Footer -->
  <footer class="bg-red-600 text-white text-center p-6 mt-10">
    <p>&copy; 2025 Motos El Salvador | Síguenos en 
      <a href="https://www.facebook.com/jonaeduar07" target="_blank" class="underline">Facebook</a>
    </p>
  </footer>

  <!-- JS para buscador y filtros -->
  <script>
    const searchInput = document.getElementById('searchInput');
    const filterSelect = document.getElementById('filterSelect');
    const items = document.querySelectorAll('.catalog-item');

    function filterCatalog() {
      const searchText = searchInput.value.toLowerCase();
      const filterValue = filterSelect.value;

      items.forEach(item => {
        const name = item.getAttribute('data-name').toLowerCase();
        const brand = item.getAttribute('data-brand');

        const matchSearch = name.includes(searchText);
        const matchFilter = (filterValue === 'all' || brand === filterValue);

        item.style.display = (matchSearch && matchFilter) ? 'block' : 'none';
      });
    }

    searchInput.addEventListener('input', filterCatalog);
    filterSelect.addEventListener('change', filterCatalog);
  </script>

</body>
</html>
