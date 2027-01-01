# Awesome WebAssembly [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
<a href="https://webassembly.org/"><img src="media/wasm-logo.png" alt="Wasm Logo" align="right" style="height: 120px; width: 120px"></a>
A curation of WebAssembly resources, projects, and communities. 
> [WebAssembly](https://webassembly.org/) (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable compilation target for programming languages, enabling deployment on the web for client and server applications.

## Contents

- [Resources](#resources)
  - [Basics](#basics)
  - [Articles](#articles)
  - [Books](#books)
  - [Videos](#videos)
- [Projects](#projects)
  - [Compilers](#compilers)
  - [Runtimes](#runtimes)
  - [Libraries](#libraries)
  - [Tools](#tools)
  - [Frameworks](#frameworks)
  - [Games](#games)
- [Communities](#communities)

## Resources

### Basics

- [WebAssembly MDN](https://developer.mozilla.org/en-US/docs/WebAssembly)
- [WebAssembly Specification](https://webassembly.github.io/spec/)

### Articles

- [What is WebAssembly?](https://medium.com/javascript-scene/what-is-webassembly-the-dawn-of-a-new-era-61256ec5a8f6) - Eric Elliott, 2015.
- [7 Things You Should Know About WebAssembly](https://auth0.com/blog/7-things-you-should-know-about-web-assembly/) - Sebastian Peyrott, 2015.
- [WebAssembly Demystified](https://floooh.github.io/2017/06/09/webassembly-demystified.html) - Andre Weissflog, 2017.
- [Why WebAssembly?](https://medium.com/dfinity/why-webassembly-f21967076e4) - Andreas Rossberg, 2018.
- [The world's easiest introduction to WebAssembly](https://medium.com/free-code-camp/webassembly-with-golang-is-fun-b243c0e34f02) - Martin Olsansky, 2019.
- [The Future of Programming: WebAssembly & Life After JavaScript](https://www.sitepoint.com/future-programming-webassembly-life-after-javascript/) - Eric Elliott, 2024.
- [The Web Assembles](https://blog.scottlogic.com/ceberhardt/assets/white-papers/the-web-assembles.pdf) - Chris Price and Colin Eberhardt, 2017.
- [An Empirical Study of Real-World WebAssembly Binaries](https://dlehmann.eu/publications/WasmBench-www2021.pdf) - Aaron Hilbig, Daniel Lehmann, and Michael Pradel, 2021.
- [Not So Fast: Analyzing the Performance of WebAssembly vs. Native Code](https://www.usenix.org/system/files/atc19-jangda.pdf) - Abhinav Jangda, Bobby Powers, Emery D. Berger, and Arjun Guha, 2019.
- [Provably-Safe Multilingual Software Sandboxing using WebAssembly](https://www.usenix.org/system/files/sec22-bosamiya.pdf) - Jay Bosamiya, Wen Shih Lim, and Bryan Parno, 2022.
- [Wasabi: A Framework for Dynamically Analyzing WebAssembly](https://software-lab.org/publications/asplos2019_Wasabi.pdf) - Daniel Lehmann and Michael Pradel, 2019.
- [Bringing the Web up to Speed with WebAssembly](https://github.com/WebAssembly/spec/blob/main/papers/pldi2017.pdf) - Andreas Haas, Andreas Rossberg, Derek L. Schuff, Ben L. Titzer, Michael Holman, Dan Gohman, Luke Wagner, Alon Zakai, JF Bastien, 2017.
- [Building an Open-Source 16.7M-Block 3D Voxel Browser MMO with C++20/WASM, React Three Fiber, and Go](https://dev.to/metacubegames/building-an-open-source-167m-block-3d-voxel-browser-mmo-with-c20wasm-react-three-fiber-and-go-216e) - Metacube Games, 2026.

### Books

- [Rust and WebAssembly](https://rustwasm.github.io/docs/book/) - Open-source book describing how to use Rust and WebAssembly together.
- [Programming WebAssembly with Rust](https://pragprog.com/titles/khrust/programming-webassembly-with-rust/) - Kevin Hoffman, 2019.
- [The Art of WebAssembly](https://nostarch.com/art-webassembly) - Rick Battagline, 2021.

### Videos

- [WebAssembly](https://www.youtube.com/watch?v=NhAPPQqKCi8) - Nick Bray, 2015.
- [What is WebAssembly?](https://www.youtube.com/watch?v=HktWin_LPf4) - Lin Clark, 2017.
- [Get Going with WebAssembly](https://www.youtube.com/watch?v=iTrx0BbUXI4) - Johan Brandhorst, 2018.
- [WebAssembly and the Death of JavaScript](https://www.youtube.com/watch?v=pBYqen3B2gc) - Colin Eberhardt, 2018.

## Projects

### Compilers

- [Emscripten](https://emscripten.org/) - Compile C and C++ to WebAssembly.
- [AssemblyScript](https://www.assemblyscript.org/) - TypeScript-like language compiled to WebAssembly.
- [Binaryen](https://github.com/WebAssembly/binaryen) - Compiler infrastructure for WebAssembly.
- [TinyGo](https://tinygo.org/) - Go compiler for WebAssembly.
- [SEMAPRAX](https://wavect.io/semaprax/) - Experimental agent-native systems programming language with stable semantic identity and a bounded WebAssembly Core output lane.

### Runtimes

- [Wasmtime](https://wasmtime.dev/) - Standalone WebAssembly runtime.
- [WasmEdge](https://github.com/WasmEdge/WasmEdge) - High-performance WebAssembly runtime.
- [WAVM](https://github.com/WAVM/WAVM) - WebAssembly virtual machine.
- [Wasm3](https://github.com/wasm3/wasm3) - Small, fast WebAssembly interpreter.
- [Wasmer](https://wasmer.io/) - WebAssembly runtime for desktop, cloud, and edge.
- [Forkwake](https://github.com/nazeeh111/Forkwake) - Closed local runtime that captures portable JavaScript and WebAssembly continuation cuts at named decisions to branch alternate outcomes.

### Libraries

- [wasm-bindgen](https://github.com/rustwasm/wasm-bindgen) - Interoperability between Rust and JavaScript.
- [wasmer-js](https://github.com/wasmerio/wasmer-js) - WebAssembly runtime for JavaScript.
- [wasm-pack](https://github.com/rustwasm/wasm-pack) - Build, test, and publish Rust-generated Wasm.
- [Wabt](https://github.com/WebAssembly/wabt) - WebAssembly binary tolkit.
- [WASI](https://github.com/WebAssembly/WASI) - WebAssembly system interface.
- [Vedaksha](https://github.com/arthiqlabs/vedaksha) - Rust astronomical ephemeris and Vedic computation library shipping a zero-data WebAssembly package for browsers and edge runtimes.
- [SpriteStudio Player for wgpu](https://github.com/cri-middleware/SSPlayerForWgpu) - Rust player for SpriteStudio animations, shipped to the browser as a WebAssembly package that renders with WebGPU (an npm package and a `<ss-player-webgpu>` element).
- [BTC Migration Kit](https://github.com/btcmigrationkit/btc-migration-kit) - Rust library for Bitcoin wallets, also shipped as a WebAssembly module on npm (`@btcmigrationkit/wasm`), that classifies addresses and outputs under BIP 362 by whether the chain already shows their public key.
- [PDF Bastion](https://github.com/pdfbastion/pdfbastion) - TypeScript library that merges, redacts, signs, compresses and renders PDFs in the browser and Node.js, running PDFium and the jSquash image codecs as WebAssembly in workers, with Tesseract OCR as an optional package.

### Tools

- [Wasm Explorer](https://mbebenita.github.io/WasmExplorer/) - Visualize and debug WebAssembly binaries.
- [wasm2c](https://github.com/WebAssembly/wabt/tree/main/wasm2c) - Convert WebAssembly binaries to C.
- [Cross-Origin Isolation Checker](https://app.cinevva.com/tools/cross-origin-isolation-checker) - Check whether a page is cross-origin isolated (COOP/COEP), the requirement for SharedArrayBuffer and multithreaded WebAssembly.
- [SQLiteLens Studio](https://github.com/aaronaltherr1-png/sqlite-lens) - Desktop-grade in-browser SQLite workbench & ERD studio running 100% locally via WebAssembly.
- [Nyxiontech PDF Tools](https://github.com/jurecki007/nyxiontech-tools) - In-browser toolkit of 25 PDF and image tools, including OCR and background removal, running fully client-side on WebAssembly with no backend.
- [ConvertX](https://convertx.site) - Free in-browser video-to-audio converter that extracts high-quality 320kbps MP3 or lossless 16-bit WAV entirely client-side with WebAssembly; no upload, no sign-up.
- [KBLimit](https://kblimit.com/) - Free browser-local image compressor, HEIC converter (via locally bundled `libheif-js` WebAssembly), and binary EXIF metadata scrubber targeting exact KB limits with zero server uploads.
- [Free Image Compressor](https://free-image-compressor.web-free.site/) - Batch image compressor and converter running client-side with jSquash WebAssembly codecs (MozJPEG, WebP, AVIF, JPEG XL, OxiPNG), with resizing and ZIP download; images are not uploaded.
- [COOP/COEP Header Checker](https://evonx.ai/tools/cross-origin-isolation-checker) - Paste a page's response headers to see why SharedArrayBuffer and Wasm threads are unavailable, and copy COOP/COEP config for Nginx, Apache, Netlify, Vercel, Express, Vite or Next.js.
- [Offline GIF Editor](https://offlinegifeditor.com/) - 100% client-side browser GIF editor, Discord/Slack compressor (gifsicle-wasm), background remover, and WebCodecs MP4/WebP converter with zero uploads.
- [VeilPress](https://lukaslabs.top/veilpress/) - Client-side forensic PDF redaction, self-hosted Tesseract WebAssembly OCR, Auto-PII scrubbing, and Bates exhibit stamping running 100% locally in browser RAM with zero uploads.
- [ZeroLog Proxy Converter](https://github.com/ZerologCH/proxy-converter) - In-browser Rust/WebAssembly reverse proxy, API gateway, and Kubernetes Ingress/Gateway API config converter supporting 12 platforms (including NGINX, HAProxy, Caddy, Traefik, Envoy, Kong, APISIX, F5 BIG-IP, and NetScaler) with security-loss diagnostics.
- [takhrij](https://codercor.github.io/takhrij/) - Offline Rust-to-WebAssembly verification engine for Arabic scriptural citations (Quranic ayat, canonical hadith, and fabricated attribution advisories) compiled into a ~4.0 MB `.wasm` binary running 100% client-side.
- [LocalFileKit](https://www.getlocalfilekit.com/) - Free in-browser file toolkit whose video compression, video-to-GIF and audio extraction run on a self-hosted ffmpeg.wasm, alongside image and PDF tools; files stay on the device and nothing is uploaded.

- [PitchShiftLab](https://pitchshiftlab.com/) - Free browser-local audio pitch (±12 st, -31.77 ct A432 Hz) and pitch-locked BPM (0.50x–2.00x) studio running Signalsmith Stretch WebAssembly in an AudioWorklet with local WAV/MP3 export and zero server uploads.
- [Qiayan PDF Password Protection](https://tools.qiayanai.com/tools/protect-pdf/) - Sets an opening password on a PDF in the browser using qpdf compiled to WebAssembly.
- [TheFaceRatio](https://thefaceratio.com/) - Free client-side 478-landmark MediaPipe WebAssembly facial geometry, HVID millimeter glasses sizing, and 12-season OKLab color analysis running locally in browser RAM with zero uploads for local scans ([MIT math lib](https://github.com/soler-yang/facial-geometry-ratios)).

- [Appbooks](https://oktaspot.com/appbooks/) - Turns App Store Connect financial reports and Google Play earnings reports into a balanced double-entry book with CSV, Xero and QuickBooks exports. Its book engine is a Rust module compiled to WebAssembly that runs in the browser, and report files are not uploaded. Closed source; free for one period at a time.
- [OpenFlux](https://github.com/d1ff1cult0/OpenFlux) - Power-flow solver for electricity grids in Rust, compiled to WebAssembly, that solves, edits and converts MATPOWER, PSS/E and pandapower networks [in the browser](https://openflux.eu/engineer/grid) without uploading them.
- [FoldBase](https://foldbase.net/fold) - Browser editor for folding paper airplanes, with a geometry kernel in Rust compiled to WebAssembly that works out the layers, mass and balance point of each fold. Free, no account; closed source.
- [itwalks](https://abdumutalipabay0.github.io/itwalks/) - 3D-printable robot dog shown on a plain static page that runs MuJoCo's official WebAssembly build.
- [BloodKit](https://github.com/z99wE/BloodKit) - Packages Blood WebAssembly libraries for Node.js and browsers, generates JavaScript and TypeScript bindings, and validates release artifacts.

### Frameworks

- [Blazor](https://blazor.net/) - .NET web framework running on WebAssembly.
- [Yew](https://yew.rs/) - Rust framework for building web applications using WebAssembly.
- [Leptos](https://github.com/leptos-rs/leptos) - Full-stack Rust framework for WebAssembly web apps.
- [Parallax](https://github.com/xuckless/parallax) - Rust GPUI apps in the browser on WebGPU or WebGL2, the same code as on desktop and mobile.

### Games

- [Grainfall](https://github.com/snoopyzak/grainfall) - Falling-sand sandbox written in C++20 and compiled to a 55 KB WebAssembly module, [playable in the browser](https://snoopyzak.itch.io/grainfall).
- [Keypad Era](https://xianliflc.github.io/java_port_games/index.en.html) - Unofficial ports of old Java phone games with HD art, bug fixes and new content, for download on Windows, macOS, Linux and Android or online play through Godot's WebAssembly export.

## Communities

- [WebAssembly GitHub Organization](https://github.com/WebAssembly)
- [W3C WebAssembly Group](https://www.w3.org/wasm/)
- [WebAssembly Subreddit](https://www.reddit.com/r/webassembly/)


## Contributing

Contributions are welcome. Please read the [contribution guidelines](https://github.com/idematos/awesome-webassembly/blob/main/contributing.md) before submitting your changes.
