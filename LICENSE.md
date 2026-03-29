import React from "react";

export default function KeeraFarms() {
  return (
    <div className="min-h-screen bg-green-50 text-gray-800">
      {/* Header */}
      <header className="bg-green-700 text-white p-6 shadow-md">
        <h1 className="text-3xl font-bold">KEERA FARMS</h1>
        <p className="text-sm">Fresh • Organic • Sustainable</p>
      </header>

      {/* Hero Section */}
      <section className="p-10 text-center">
        <h2 className="text-4xl font-semibold mb-4">Welcome to Keera Farms</h2>
        <p className="max-w-2xl mx-auto text-lg">
          We provide high-quality organic produce directly from our farms to your table. 
          Freshness and sustainability are at the heart of everything we do.
        </p>
      </section>

      {/* About Section */}
      <section className="bg-white p-10 shadow-inner">
        <h3 className="text-2xl font-semibold mb-4 text-center">About Us</h3>
        <p className="max-w-3xl mx-auto text-center">
          KEERA FARMS is dedicated to sustainable agriculture, producing fresh vegetables, fruits, and livestock using eco-friendly practices.
        </p>
      </section>

      {/* Products Section */}
      <section className="p-10">
        <h3 className="text-2xl font-semibold mb-6 text-center">Our Products</h3>
        <div className="grid md:grid-cols-3 gap-6">
          <div className="bg-white p-6 rounded-2xl shadow">
            <h4 className="font-bold text-xl">Vegetables</h4>
            <p>Fresh and organic vegetables grown naturally.</p>
          </div>
          <div className="bg-white p-6 rounded-2xl shadow">
            <h4 className="font-bold text-xl">Fruits</h4>
            <p>Seasonal fruits rich in nutrients and flavor.</p>
          </div>
          <div className="bg-white p-6 rounded-2xl shadow">
            <h4 className="font-bold text-xl">Livestock</h4>
            <p>Healthy, farm-raised animals with quality care.</p>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section className="bg-green-100 p-10 text-center">
        <h3 className="text-2xl font-semibold mb-4">Contact Us</h3>
        <p>Email: info@keerafarms.com</p>
        <p>Phone: +234 000 000 0000</p>
      </section>

      {/* Footer */}
      <footer className="bg-green-700 text-white text-center p-4">
        <p>© {new Date().getFullYear()} KEERA FARMS. All rights reserved.</p>
      </footer>
    </div>
  );
}
