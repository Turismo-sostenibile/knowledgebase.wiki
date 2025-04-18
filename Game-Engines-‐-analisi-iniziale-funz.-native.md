> Breve ricerca sui game engine papabili per lo sviluppo del gioco

## Risorse varie
- [3d game engines comparisons](https://bikes-fly-q5t.craft.me/0flTMMy9JOTlmn)

## TLDR

> - **Godot**: soluzione open source un po' piu' da smanettoni ma molto ben strutturata e con licenza MIT. Particolarmente buono per il 2D.
> - **Unity**: game engine molto maturo e ben documentato, closed source, a pagamento sopra una certa soglia di guadagno.
> - **Unreal Engine**: game engine piu' improntato a giochi 3d, closed source, a pagamento sopra una certa soglia di guadagno.

La mia personale preferenza e' verso Godot, oltre che open-source mi sembra avere una architettura molto pulita, anche se piu' scarna degli altri engine. Sia chiaro pero' che tendo spesso a propendere per soluzioni meno preconfezionate e piu' da smanettoni, nel nostro caso pero' dobbiamo stare attenti a non esagerare, non possiamo permetterci di reinventare la ruota troppe volte, quindi considererei seriamente anche Unity come alternativa piu' completa. Unreal Engine mi sembra invece decisamente eccessivo. Ci sono ovviamente una miriade di altri engine che per il momento ho ignorato perche' pensati per casi d'uso troppo specifici o perche' troppo limitati nelle funzionalita' o nel supporto.

## Godot

> Game engine **open source**, molto ben strutturato. Spesso considerato tra i migliori per lo sviluppo di giochi 2d, sicuramente piu' limitato degli altri nel rendering 3d, ma per noi non dovrebbe essere un problema. Ha un sistema di "platform-plugins" che sembra molto ben fatto per l'interfacciamento con funz. native. Pero' essendo meno utilizzato e piu' recente per esempio di Unity non esistono necessariamente plugin pronti e facilmente integrabili per funzioni complesse o non tipiche, qualsiasi cosa e' implementabile a patto di essere disposti a scrivere un po' di codice nativo.

- [Homepage](https://godotengine.org/)
- [Docs](https://docs.godotengine.org/en/stable/index.html)


### Funzionalita' native

- [Docs ufficiali](https://docs.godotengine.org/en/stable/tutorials/platform/index.html)

### AI generated summary

Overview: Godot is a free and open-source game engine (MIT license) that has rapidly gained popularity, especially among indie developers. It is highly suited for 2D games – Godot has a dedicated 2D engine that is lightweight and efficient. It also supports 3D, but 2D is where Godot truly excels (and is often recommended over heavier engines for those projects​
[rocketbrush.com](https://rocketbrush.com/blog/best-mobile-game-engines-for-developers#:~:text=suited%20for%20a%20particular%20style,mobile%20game%20debut%20you%E2%80%99re%20planning)
). Godot uses an accessible scripting language called GDScript (similar to Python), and also supports C# and C++ for those who need it. With its small footprint and permissive license, Godot is very attractive for mobile indie game development.

Mobile-Specific Features (QR Scanning & Bluetooth): Out of the box, Godot’s mobile support focuses on typical game features (inputs, accelerometer, etc.), but it does not include high-level APIs for things like QR code scanning or Bluetooth. Because Godot is open-source, developers can extend it, but implementing QR/Bluetooth requires some work. For QR code scanning, Godot currently lacks a built-in module to access the camera stream and decode QR codes via script. In fact, developers have noted that to scan QR codes on Android, one must build custom functionality – either by writing an Android plugin or compiling Godot with additional libraries​
[forum.godotengine.org](https://forum.godotengine.org/t/get-host-ip-address-from-peers/6528#:~:text=I%20already%20looked%20into%20using,yourself%20including%20other%20necessary%20modules)
. The Godot community has created solutions: for instance, there are GDNative plugins and example projects on GitHub (e.g., a Godot Android plugin using Google’s ML Kit or ZXing for QR scanning). These require moderate effort to integrate (setting up a plugin and calling it from GDScript). On iOS, similar native bridging would be needed (using AVFoundation via an Objective-C module). Bluetooth support is likewise not part of Godot’s standard feature set. To use Bluetooth (for connecting to devices or local multiplayer), one would use the Native Extensions (Android) or Module system. Community forum answers suggest writing a native Android module for Bluetooth or using third-party extensions​
[forum.defold.com](https://forum.defold.com/t/how-do-i-program-a-bluetooth-multiplayer-game/64646#:~:text=Forum%20forum,server%20solution)
. In summary, Godot can support QR scanning and Bluetooth, but it’s “build it yourself” territory – intermediate developers should be prepared to integrate native code. The engine’s architecture does make it possible (Godot 4.x has an Android plugin system and iOS plugin interface), and there are tutorials and open-source demos from the community for these tasks. But unlike Unity/Unreal, where a plugin import might solve it, with Godot you might be compiling a module or using a GitHub project as a library. This is a trade-off of a lightweight engine – less bloat, but also less built-in for uncommon features.

Deployment to Android/iOS: Godot provides an easy export workflow for mobile. In the Godot Editor, you can configure export presets for Android and iOS. Android: Godot allows one-click APK generation if the Android SDK/NDK is configured. You need to download Godot’s Android export templates (precompiled engine binaries) and then you can export an APK directly from the editor for testing or release​
[docs.godotengine.org](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html#:~:text=This%20page%20describes%20how%20to,instead%2C%20read%20Compiling%20for)
. Signing with your keystore for Google Play is also handled in the export preset settings. iOS: Godot cannot directly produce an IPA from Windows; instead, on a Mac, Godot will export an Xcode project for iOS​
[docs.godotengine.org](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_ios.html#:~:text=English%20docs,and%20select%20iOS)
​
[docs.godotengine.org](https://docs.godotengine.org/en/3.2/getting_started/workflow/export/exporting_for_ios.html#:~:text=Exporting%20for%20iOS%20,Manage%20Export)
. You then open it in Xcode to compile and deploy to devices or the App Store. The process is relatively straightforward: Godot handles packaging your game assets and logic into a library that the Xcode project uses. You will need a Mac (or a cloud Mac service) at least to do the final build for iOS​
[docs.godotengine.org](https://docs.godotengine.org/en/3.2/getting_started/workflow/export/exporting_for_ios.html#:~:text=Exporting%20for%20iOS%20,Manage%20Export)
– this is standard since Apple requires Xcode for final packaging. Many developers report that Godot’s mobile export is smooth, with the caveat that if you use custom native plugins (for QR, Bluetooth, etc.), you’ll have to add those files to the Xcode project or Gradle project accordingly. In terms of ease, Godot’s deployment is comparable to Unity’s: setting up the environment might take a bit of initial configuration, but after that, it’s a matter of clicking “Export”. Godot also supports features like screen resolutions, permissions, and app icons within the export settings, making it fairly convenient to prepare mobile builds.

Licensing and Cost: Godot is completely free and open-source. It’s released under the MIT license, meaning no cost, no royalties, no obligations – you can use Godot for commercial projects without ever paying a fee and without having to open source your own code. There are also no splash screen requirements. This is a huge plus for many indie developers. Godot’s permissive license is often highlighted as one of its greatest strengths​
[rocketbrush.com](https://rocketbrush.com/blog/best-mobile-game-engines-for-developers#:~:text=Pros%3A)
. You can modify the engine if needed, or use it as-is, with full commercial freedom. In short, there are zero financial barriers to using Godot.

Documentation and Community Support: Godot’s documentation is good and improving rapidly. The official docs cover the engine’s nodes, scripting API, and have step-by-step tutorials for common tasks. Given that Godot is newer and community-driven, the documentation may not be as polished in certain areas (especially new features of Godot 4.x), but the community often fills the gaps. There is an active Godot community on Q&A forums, Discord, and Reddit. Users frequently share demos and help each other with engine extensions (like how to implement a QR scanner, etc.). The community’s enthusiasm is one of Godot’s strengths, though one might find fewer total resources than Unity simply because Godot has a smaller (but growing) market share. Still, for 2D game development, Godot’s learning materials are plentiful – and its simplicity means many developers pick it up quickly​
[rocketbrush.com](https://rocketbrush.com/blog/best-mobile-game-engines-for-developers#:~:text=%2A%20Completely%20free%20and%20open,and%20is%20easy%20to%20learn)
​
[rocketbrush.com](https://rocketbrush.com/blog/best-mobile-game-engines-for-developers#:~:text=%E2%80%8D)
. The engine’s ease-of-use (GDScript and the editor’s design) also reduces reliance on external documentation; many things “just work” intuitively for those with programming experience. In summary, documentation is solid and the community is very helpful. You may encounter some advanced topics (like integrating native mobile features) where documentation is sparse, but community examples and discussions can guide you. And since Godot is open-source, if you run into a bug or limitation, the community and developers are often collaborative in improving the engine.




## Unreal engine

> Mi sembra piu' improntato a giochi 3d di alta fascia ed estremamente bloated. E' quello che conosco meno ma penso abbia anche una curva di apprendimento un po' piu' ripida degli altri. In generale mi sembra decisamente overkill per quello che contiamo di farci.

- [homepage](https://www.unrealengine.com/en-US)
- [docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-5-documentation)

### AI generated summary
Overview: Unreal Engine (currently UE5) is a powerful game engine known for high-end 3D graphics. It supports mobile development (many visually rich mobile games use Unreal), though for simple 2D projects it’s often considered overkill. Unreal uses C++ (and Blueprint visual scripting). While it’s less commonly used for 2D-only games, it does have a 2D framework (Paper2D) available.

Mobile-Specific Features (QR Scanning & Bluetooth): Unreal Engine, like Unity, does not natively provide QR code scanning or generic Bluetooth APIs as part of its gameplay framework. However, it allows integration of platform-specific code or plugins. Developers can access device cameras and native libraries through UE’s platform APIs or third-party plugins. For QR code scanning, one approach is to use AR libraries (e.g., ARCore/ARKit in Unreal) which can detect markers, or simply call native code: Unreal devs report using iOS’s native APIs (AVFoundation) and Android’s APIs via Java to scan QR codes​
[forums.unrealengine.com](https://forums.unrealengine.com/t/qr-code-scanner-for-android-via-blueprint/664248#:~:text=Cektantwork%20,2023%2C%2010%3A53am%20%202)
. There are community plugins and C++ libraries that can be integrated, but ease-of-use is lower than Unity due to less out-of-the-box support. Similarly, for Bluetooth, Unreal doesn’t provide a built-in blueprint or C++ library for general Bluetooth networking. Developers typically implement this by writing platform-specific code (e.g., using Android Bluetooth SDK via JNI, and Apple’s CoreBluetooth in iOS) and exposing it to the game, or by using a code plugin. In fact, Epic’s forums note that Unreal’s standard networking is focused on Wi-Fi/IP, so Bluetooth multiplayer requires custom work (or a third-party plugin)​
[forums.unrealengine.com](https://forums.unrealengine.com/t/is-bluetooth-android-games-supported/281458#:~:text=Is%20bluetooth%20Android%20games%20supported%3F,it%20if%20it%27s%20something%20simple)
. The Unreal Marketplace does have some Bluetooth plugins​
[unrealengine.com](https://www.unrealengine.com/marketplace/en-US/product/bluetooth-support#:~:text=Bluetooth%20Support%20in%20Code%20Plugins,integrates%20with%20Unreal%20Engine%2C)
, and at least one open-source plugin exists for Android BLE​
[github.com](https://github.com/tahaHichri/UE-Bluetooth-Support#:~:text=tahaHichri%2FUE,Only%20Android%20is%20currently%20supported)
, but overall expect to spend effort on native coding for these features. In summary, Unreal can achieve QR scanning and Bluetooth functionality, but it’s not as plug-and-play; an intermediate developer would need to be comfortable with bridging native code or using community plugins.

Deployment to Android/iOS: Unreal Engine supports mobile platforms well – many of its features target high-end mobile games. Deployment from Unreal is somewhat more involved than Unity’s but still manageable. Unreal’s project settings allow you to package builds for Android (APK or AAB) or iOS (IPA). For Android, Unreal includes an APK packaging system (with Gradle support in newer versions); for iOS, it will generate an Xcode project or directly compile if running on Mac. In general, you’ll need the Android SDK/NDK set up and, for iOS, a Mac with Xcode for signing. The engine’s large size means builds can be hefty, and configuring mobile performance settings (texture compression, etc.) might require tweaking. That said, Unreal has documentation on optimizing for mobile and even provides templates. The ease of mobile deployment is decent if using Blueprints only; if your project includes C++ code, you’ll also need to compile for ARM architectures which means setting up toolchains. Many developers successfully ship to both iOS and Android with Unreal, but it’s often noted that build iteration times and package sizes are larger compared to lighter engines.

Licensing and Cost: Unreal Engine is free to use up-front. Epic’s model is royalty-based for standard licensing: you pay 5% royalty on gross revenue exceeding $1 million USD per title​
[unrealengine.com](https://www.unrealengine.com/en-US/license#:~:text=All%20lifetime%20gross%20revenue%20above,royalty)
​
[unrealengine.com](https://www.unrealengine.com/en-US/blog/we-are-updating-unreal-engine-twinmotion-and-realitycapture-pricing-in-late-april#:~:text=We%20are%20updating%20Unreal%20Engine%2C,3%20or%20any)
. This means if your game makes under $1M, you owe Epic nothing; beyond that, 5% of revenue (after the first $1M) must be paid. There are no monthly fees for using the engine under this standard license. (Epic also offers custom licenses for very large partners or those who negotiate terms, but for an indie developer the 5% royalty is the usual deal.) Importantly, if you release on the Epic Games Store, Epic waives the royalty on those sales (to incentivize using their store). For most users, the cost of Unreal will be zero until the game is quite successful. There’s also no requirement to open your source – you can keep your game code closed. Unreal’s source code itself is available to licensees (you can view and modify the engine source), but it’s under Epic’s license terms rather than an open-source license.

Documentation and Community Support: Unreal Engine’s documentation is extensive, though leaning more towards 3D graphics and complex systems (since that’s Unreal’s forte). Epic provides official documentation, an online knowledge base, and actively maintained forums. For implementing 2D or mobile-specific features, resources exist but may be less abundant than Unity’s. The community is very large – there are forums and Q&A sites (AnswerHub), and a sizable user community on platforms like Reddit. However, intermediate devs often find Unreal’s learning curve steep, especially if diving into C++. Blueprints (visual scripting) are well-documented and can handle a lot of game logic without code. For mobile-specific questions (like AR, networking, etc.), documentation is available but sometimes you rely on community tutorials or answers. For example, threads on scanning QR codes in Unreal exist where users share how they called native code​
[forums.unrealengine.com](https://forums.unrealengine.com/t/qr-code-scanner-for-android-via-blueprint/664248#:~:text=Cektantwork%20,2023%2C%2010%3A53am%20%202)
. In general, official docs and support from Epic are high-quality, comparable to Unity in breadth​
[appsamurai.com](https://appsamurai.com/blog/the-best-10-mobile-game-engines/#:~:text=In%20terms%20of%20official%20support,Games%E2%80%99%20premium%2C%20paid%20support%20resource)
, but finding community-made content for niche 2D mobile topics might be harder simply because fewer developers use Unreal for simple 2D games. If you choose Unreal, be prepared to sift through general documentation and perhaps adapt PC/console-focused tutorials to your mobile project. The community will help if asked, but you might not find as many ready-made code samples for 2D mobile scenarios as you would for Unity or Godot.

## Unity

> Game engine molto maturo. Ne ho sentito parlare non benissimo negli ultimi anni per i discorsi di licenza e il modello a pagamento oltre ad una certa soglia di guadagno, cose che pero' per noi non dovrebbero essere un grosso problema. Per Unity probabilmente ci possiamo aspettare di trovare qualche soluzione in piu' gia' implementata rispetto a Godot, probabilmente anche una documentazione piu' dettagliata, un asset store piu' fornito. Per contro e' certamente piu' bloated di Godot, meno modulare e probabilmente anche leggermente piu' difficile da approcciare.

- [homepage](https://unity.com/)
- [docs](https://docs.unity.com/)

### AI generated summary
Overview: Unity is one of the most popular cross-platform game engines, well-suited for 2D and 3D games. It’s widely used for mobile game development (e.g., Pokémon GO and Monument Valley were made with Unity). Unity provides a robust editor, C# scripting, and a huge ecosystem of assets and plugins.

Mobile-Specific Features (QR Scanning & Bluetooth): Unity doesn’t have built-in QR code or Bluetooth functionality in the core API, but it excels in extensibility. Developers can easily implement QR scanning or Bluetooth via plugins or third-party libraries. For example, there are open-source and Asset Store plugins for QR code scanning (wrapping libraries like ZXing) that work on both iOS and Android​
[github.com](https://github.com/oscnord/UnityQRScanner#:~:text=oscnord%2FUnityQRScanner%3A%20Unity%20QR%20code%20reader%2Fscanner,3%20forks%20Branches%20Tags%20Activity)
. Similarly, multiple Unity plugins provide Bluetooth (including BLE) support on iOS/Android​
[assetstore.unity.com](https://assetstore.unity.com/packages/tools/network/bluetooth-le-for-ios-tvos-and-android-26661?srsltid=AfmBOopLW-HMtOWd35Kq5plabx5quyfEdx9NUeIr1ttPOozL_gxrzvkQ#:~:text=Bluetooth%20LE%20for%20iOS%2C%20tvOS,other%20Network%20options%20on)
. Utilizing these plugins is straightforward – often just a matter of importing a package and calling its C# API. Advanced users can also write native Android/iOS code and integrate it with Unity through the plugin architecture. Overall, Unity’s large community ensures that if a mobile feature isn’t built-in, a solution (tutorial or plugin) likely exists.

Deployment to Android/iOS: Unity offers a very streamlined deployment process. The Unity editor supports “Build and Run” for many platforms; switching between Android or iOS builds is done in the Build Settings. On Windows, developers can build an Android APK directly (after installing the Android SDK). For iOS, Unity generates an Xcode project – building for iOS does require a macOS environment with Xcode to sign and upload the app. In general, Unity lives up to its “build once, deploy anywhere” promise: you maintain one project and can deploy with a few clicks to Android or iOS (after initial SDK setup)​
[learn.unity.com](https://learn.unity.com/pathway/mobile-ar-development/unit/get-started-with-ar/tutorial/66edba36edbc2a0512b946f6?version=#:~:text=Deploy%20your%20project%20to%20iOS,From%20the%20Platform)
​
[quora.com](https://www.quora.com/How-do-I-deploy-games-to-more-than-one-platform-in-Unity#:~:text=Quora%20www,of%20all%20SDK%27s%20and%20plugins)
. Unity’s platform-specific build modules handle differences in input, graphics API, etc., so the heavy lifting is abstracted away. Many developers report that it’s relatively painless to target multiple platforms using Unity’s tools (for example, selecting Android or iOS in Build Settings and providing the required SDK paths)​
[discussions.unity.com](https://discussions.unity.com/t/deploy-to-desktop-and-mobile/217936#:~:text=Deploy%20to%20Desktop%20and%20Mobile,If)
. The main caveat is that iOS deployment requires a Mac for code signing, but this is a general Apple requirement, not Unity-specific.

Licensing and Cost: Unity operates on a “freemium” licensing model. The Unity Personal tier is free for developers or companies with revenue (or funding) under a certain threshold (recently increased to $200,000/year)​
[unity.com](https://unity.com/products/pricing-updates#:~:text=Unity%20Personal%3A%20Higher%20rev%20cap%2C,no%20splash%20screen)
​
[unity.com](https://unity.com/products/pricing-updates#:~:text=Annual%20revenue%20threshold%20in%202025)
. This free tier now has no forced splash screen for projects made with upcoming Unity 6, making it very attractive for indie developers​
[unity.com](https://unity.com/products/pricing-updates#:~:text=Unity%20Personal%3A%20Higher%20rev%20cap%2C,no%20splash%20screen)
. If revenue exceeds the threshold, a Unity Pro subscription is required (Unity Pro costs around $2,200 per seat annually​
[unity.com](https://unity.com/products/pricing-updates#:~:text=Unity%20Pro%20price%20increase)
​
[unity.com](https://unity.com/products/pricing-updates#:~:text=Pricing%20in%202025)
). Notably, Unity does not charge royalties or per-install fees – you pay only the subscription for higher tiers. (Unity briefly announced a per-install “Runtime Fee” in 2023 but canceled this plan after backlash​
[unity.com](https://unity.com/products/pricing-updates#:~:text=The%20Runtime%20Fee%20is%20canceled)
, reaffirming their royalty-free model.) Thus, for intermediate developers, Unity Personal is likely free to use, and even if your game succeeds commercially, you’d upgrade to a fixed-cost license rather than paying any revenue share.

Documentation and Community Support: Unity’s documentation and community are excellent and industry-leading. There are comprehensive official docs, API references, and countless tutorials covering all aspects of the engine. Unity provides guides for both beginners and advanced users, alongside an active Q&A forum, Unity Answers site, and large subreddits/Discord communities. In terms of official support, Unity “sets high standards” with extensive manuals, tutorials, and knowledge base articles for every feature​
[appsamurai.com](https://appsamurai.com/blog/the-best-10-mobile-game-engines/#:~:text=In%20terms%20of%20official%20support,Games%E2%80%99%20premium%2C%20paid%20support%20resource)
. The Asset Store and community contributions further enrich learning resources (for example, many community-made tutorials exist for integrating mobile features like ads, IAP, QR code scanning, etc.). Overall, Unity’s large user base means you can quickly find answers or plugins for almost any question – a major advantage for solving niche problems during development​
[appsamurai.com](https://appsamurai.com/blog/the-best-10-mobile-game-engines/#:~:text=%2A%20,Tutorials)
.