## Componenten
Dankzij de hulp van Roelie, heb ik begrepen hoe ik mijn verschillende componenten kan aanroepen en kan weergeven in App.vue.

In Sveltekit had ik al een map met components. Ik heb de gehele map gekopieerd naar de ```src``` map in Vue.js. Om de code te laten werken moest ik de HTML-code binnen een ```<template></template>``` tag plaatsen. Dit is wat je moet doen wanneer je in Vue.js werkt. Om de componenten weer te geven, gebruik je de ```import```. Ik laat hieronder een voorbeeld zien: 

```vue
<script>
// Importeer je componenten vanuit de 'src/components' map
import Navbar from "./components/Navbar.vue";
import Home from "./components/Home.vue";
import Over from "./components/Over.vue";
import Expertise from "./components/Expertise.vue";
import Klimaatadaptatie from "./components/Klimaatadaptatie.vue";
import Waterkwaliteit from "./components/Waterkwaliteit.vue";
import Brain from "./components/Brain.vue";
import Projecten from "./components/Projecten.vue";
import Kennisbank from "./components/Kennisbank.vue";
import Team from "./components/Team.vue";
import Contact from "./components/Contact.vue";
import Partners from "./components/Partners.vue";
import Footer from "./components/Footer.vue";

// Definieer de componenten
export default {
    components: {
        Navbar,
        Home,
        Over,
        Expertise,
        Klimaatadaptatie,
        Waterkwaliteit,
        Brain,
        Projecten,
        Kennisbank,
        Team,
        Contact,
        Partners,
        Footer,
    },
};
</script>

<!-- Laat de verschillende componenten zien -->
<template>
    <Navbar />
    <Home />
    <Over />
    <Expertise />
    <Klimaatadaptatie />
    <Waterkwaliteit />
    <Brain />
    <Projecten />
    <Kennisbank />
    <Team />
    <Contact />
    <Partners />
    <Footer />
</template>

```

Zoals erboven uitgelegd, moet je de HTML-code in een ```<template></template>``` tag zetten. Dit gaat als volgt: 
```vue
<template>
    <main>
        <section class="home" id="home">
            <section class="parallax">
                <img src="/city.png" id="city" alt="city illustratie" />
                <img src="/water.png" id="water" alt="water illustratie" />
                <img src="/berg4.png" id="layer1" alt="berg illustratie" />
                <img src="/berg3.png" id="layer2" alt="berg illustratie" />
                <img src="/berg2.png" id="layer3" alt="berg illustratie" />
                <img src="/huis.png" id="layer4" alt="huis illustratie" />
                <img src="/bergje1.png" id="layer5" alt="berg illustratie" />
                <div id="text">
                    <h1 class="home-title">Een nieuwe generatie hydrologen</h1>
                    <h2><span class="home-content">Concreet op water en bodem</span></h2>
                    <h3 class="home-scroll">scroll<span class="material-symbols-outlined">arrow_downward</span></h3>
                </div>
                <img src="/grondmobilee.png" id="ground" alt="grond illustratie" />
                <img src="/bird.png" id="bird" alt="vogel illustratie" />
            </section>

            <section class="parallax2">
                <img src="/Parallax2/city-full.png" id="city2" alt="city illustratie" />
                <img src="/Parallax2/water-full.png" id="water2" alt="water illustratie" />
                <img src="/Parallax2/berg4-full.png" id="layer1-2" alt="berg illustratie" />
                <img src="/Parallax2/berg3-full.png" id="layer2-2" alt="berg illustratie" />
                <img src="/Parallax2/berg2-full.png" id="layer3-2" alt="berg illustratie" />
                <img src="/Parallax2/huisje-full.png" id="layer4-2" alt="huis illustratie" />
                <img src="/Parallax2/berg1-full.png" id="layer5-2" alt="berg illustratie" />
                <div id="text2">
                    <h1 class="home-title2">Een nieuwe generatie hydrologen</h1>
                    <span class="home-content2">Concreet op water en bodem</span>
                    <h3 class="home-scroll2">scroll<span class="material-symbols-outlined">arrow_downward</span></h3>
                </div>
                <img src="/backgroundfullfinall.png" id="ground2" alt="grond illustratie" />
                <img src="/bird-full.png" id="bird2" alt="vogel illustratie" />
            </section>
        </section>
    </main>
</template>
```

## Router
Deze code configureert Vue Router voor een Vue.js-toepassing. Vue Router is een routingbibliotheek voor Vue.js waarmee je de navigatie kunt beheren.

```js
// Deze code configureert Vue Router voor een Vue.js-toepassing
import { createRouter, createWebHistory } from "vue-router";

import Home from "../components/Home.vue";

const router = createRouter({
    history: createWebHistory(import.meta.env.BASE_URL),
    routes: [
        {
            path: "/",
            name: "home",
            component: Home,
        },
    ],
});

export default router;
```

## Main.js
Zie hieronder voor de code uitleg
```js
// Deze code initialiseert een Vue.js-applicatie, configureert de router voor navigatie, en bevestigt
// de applicatie aan een specifiek DOM-element met de ID "app" om deze weer te geven en te laten werken.
import { createApp } from "vue";

import App from "./App.vue";
import router from "./router";

const app = createApp(App);

app.use(router);
app.mount("#app");
```

## <style scoped>
Vue.js heeft een hele handige functie. Het heet ```<style scoped```. Wanneer je de style-tag in een component aanmaakt en de scoped-modifier gebruikt (<style scoped>), worden de stijlen beperkt tot alleen de elementen in dat component. Dit betekent dat de stijlen die je binnen de style-tag definieert, niet buiten dat specifieke component van invloed zijn op andere delen.

![image](https://github.com/Amberhva/choices-choices-the-tech-stack/assets/112861033/5f2d6b2d-ea53-4b49-bae1-39cd8f6df4bc)
