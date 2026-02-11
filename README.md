# 🎬 Floating Background -- React + Lottie

A high-performance animated background component built with **React,
TypeScript, Tailwind CSS, and lottie-react**.

Perfect for:

-   🔐 Authentication pages\
-   🚀 Landing pages\
-   💼 Dashboards\
-   🌊 Hero sections\
-   ✨ Splash screens

------------------------------------------------------------------------

## 🚀 Features

-   ✅ Full-screen or contained mode\
-   ✅ Dark mode ready\
-   ✅ Blur overlay support\
-   ✅ Performance optimized\
-   ✅ SVG crisp rendering\
-   ✅ Fully responsive\
-   ✅ TypeScript support\
-   ✅ Tailwind compatible\
-   ✅ Production ready

------------------------------------------------------------------------

# 📦 Installation

``` bash
npm install lottie-react
```

------------------------------------------------------------------------

# 📁 Project Structure

    src/
     ├── assets/
     │    └── splashAnim.json
     ├── components/
     │    └── FloatingBackground.tsx

------------------------------------------------------------------------

# 🧩 Component Code

``` tsx
"use client";

import Lottie from "lottie-react";
import { useEffect, useRef } from "react";
import animationData from "@/assets/splashAnim.json";

interface FloatingBackgroundProps {
  contained?: boolean;
  overlay?: boolean;
  dark?: boolean;
  blur?: boolean;
}

export function FloatingBackground({
  contained = false,
  overlay = false,
  dark = false,
  blur = false,
}: FloatingBackgroundProps) {
  const lottieRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (lottieRef.current) {
      lottieRef.current.style.opacity = "1";
    }
  }, []);

  return (
    <div
      aria-hidden
      className={`overflow-hidden -z-10 ${
        dark ? "bg-black" : "bg-white"
      } ${contained ? "absolute inset-0" : "fixed inset-0"}`}
      style={{
        willChange: "transform",
        contain: "layout style paint",
      }}
    >
      <div
        ref={lottieRef}
        className={`${blur ? "backdrop-blur-md" : ""}`}
        style={{
          width: "100%",
          height: "100%",
        }}
      >
        <Lottie
          animationData={animationData}
          loop
          autoplay
          renderer="svg"
          rendererSettings={{
            preserveAspectRatio: "xMidYMid slice",
            progressiveLoad: false,
          }}
          style={{
            width: "100%",
            height: "100%",
            transform: "scale(1.15)",
            display: "block",
          }}
        />
      </div>

      {overlay && (
        <div className="absolute inset-0 bg-black/40 pointer-events-none" />
      )}
    </div>
  );
}
```

------------------------------------------------------------------------

# 🧠 Props Documentation

  ------------------------------------------------------------------------
  Prop         Type         Default              Description
  ------------ ------------ -------------------- -------------------------
  contained    boolean      false                Makes background absolute
                                                 instead of fixed

  overlay      boolean      false                Adds dark transparent
                                                 overlay

  dark         boolean      false                Enables dark background

  blur         boolean      false                Adds blur effect
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 📚 Documentation Links

-   Lottie React: https://github.com/Gamote/lottie-react
-   Lottie Files: https://lottiefiles.com/
-   Tailwind CSS: https://tailwindcss.com/
-   React Docs: https://react.dev/

------------------------------------------------------------------------

# 👨‍💻 Author

**Nitin Gupta**\
GitHub: https://github.com/0501guptanitin
