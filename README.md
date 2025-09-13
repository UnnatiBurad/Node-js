Timport { useState } from "react";
import { Globe } from "react-globe.gl";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";
import countries from "@/data/countries.json"; // list of countries with coordinates

export default function HomePage() {
  const [selectedCountry, setSelectedCountry] = useState(null);

  const handleCountryClick = (country) => {
    setSelectedCountry(country);
    // fetch top 10 data dynamically (from CMS or API)
  };

  return (
    <div className="min-h-screen bg-gradient-to-b from-blue-900 to-black text-white flex flex-col">
      {/* Hero Section */}
      <header className="text-center py-8 space-y-4">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-5xl font-bold tracking-wide drop-shadow-lg"
        >
          🌍 Explore The World's Top 10 in Every Field
        </motion.h1>
        <motion.p
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ delay: 0.3 }}
          className="text-lg text-gray-300 max-w-2xl mx-auto"
        >
          Discover the best restaurants, resorts, hospitals, education hubs, travel destinations and more — country by country.
        </motion.p>
      </header>

      {/* Main Content */}
      <div className="flex flex-col lg:flex-row w-full flex-grow">
        {/* Globe Section */}
        <div className="flex-1 h-[600px]">
          <Globe
            globeImageUrl="//unpkg.com/three-globe/example/img/earth-dark.jpg"
            backgroundColor="rgba(0,0,0,0)"
            onCountryClick={handleCountryClick}
            polygonsData={countries}
            polygonLabel={(d) => d.name}
            polygonCapColor={() => "rgba(0, 150, 255, 0.4)"}
            polygonSideColor={() => "rgba(0, 150, 255, 0.2)"}
            polygonStrokeColor={() => "#00ffff"}
          />
        </div>

        {/* Side Panel */}
        <div className="lg:w-1/3 p-4 overflow-y-auto bg-black/50 backdrop-blur-md rounded-2xl shadow-2xl">
          <h2 className="text-2xl font-semibold mb-4">Select Country</h2>
          <ul className="space-y-2 max-h-[500px] overflow-y-auto">
            {countries.map((c) => (
              <li key={c.code}>
                <Button
                  variant="ghost"
                  className="w-full justify-start hover:bg-blue-800"
                  onClick={() => handleCountryClick(c)}
                >
                  {c.name}
                </Button>
              </li>
            ))}
          </ul>
        </div>
      </div>

      {/* Selected Country Section */}
      {selectedCountry && (
        <motion.div
          initial={{ opacity: 0, y: 50 }}
          animate={{ opacity: 1, y: 0 }}
          className="bg-white text-black rounded-2xl shadow-2xl p-6 max-w-5xl mx-auto my-8"
        >
          <h2 className="text-3xl font-bold mb-4">Top 10 in {selectedCountry.name}</h2>
          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-4">
            {[...Array(10)].map((_, i) => (
              <Card key={i} className="hover:scale-105 transition-transform">
                <CardContent>
                  <h3 className="text-xl font-semibold">Item {i + 1}</h3>
                  <p className="text-gray-600 text-sm">Brief description goes here.</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </motion.div>
      )}

      {/* Footer */}
      <footer className="text-center text-gray-400 py-6 border-t border-gray-700">
        <p>© {new Date().getFullYear()} GlobalTop10 – Your Ultimate Global Guide</p>
      </footer>
    </div>
  );
}his is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&ut
