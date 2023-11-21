# Pokédex com Vue.js + Vite

![Vue.js](https://img.shields.io/badge/Vue.js-3.4-4FC08D?logo=vuedotjs)
![Vite](https://img.shields.io/badge/Vite-5.2-646CFF?logo=vite)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

Uma aplicação de front-end que consome a [PokéAPI](https://pokeapi.co/) para exibir uma lista dos 151 Pokémon originais. O projeto é construído com **Vue.js 3** e a **Composition API**, utilizando **Vite** como ferramenta de build.

## ✨ Conceitos Aplicados

-   **Single File Components (SFCs):** A estrutura, lógica e estilo de cada componente (`App`, `PokemonCard`) são encapsulados em arquivos `.vue`.
-   **Composition API:** Utiliza `ref`, `onMounted` e `computed` para gerenciar o estado reativo e o ciclo de vida do componente de forma moderna e organizada.
-   **Comunicação com API (`fetch`):** Faz requisições assíncronas para a PokéAPI para buscar a lista e os detalhes dos Pokémon.
-   **Renderização de Listas (`v-for`):** A diretiva `v-for` é usada para iterar sobre a lista de Pokémon e renderizar um componente `PokemonCard` para cada um.
-   **Propriedades Computadas (`computed`):** Uma propriedade computada é usada para criar a funcionalidade de busca, filtrando a lista de Pokémon em tempo real de forma eficiente.
-   **Props:** O componente `App` passa os dados de cada Pokémon para o componente `PokemonCard` via props.

## 📦 Instalação e Configuração

```bash
git clone <URL_DO_SEU_REPOSITORIO>
cd app-consumo-api-vuejs
npm install