# Treino semanal

App de treino semanal com aquecimento guiado, figuras animadas dos exercícios, cronómetro de séries e descanso, corrida de 5 km com ritmo-alvo e exercícios Kegel.

Funciona num único ficheiro (`index.html`), sem instalação e sem servidor.

## Como publicar no GitHub Pages

1. Cria um repositório novo no GitHub (por exemplo `treino-semanal`).
2. Carrega os ficheiros `index.html` e `README.md` (botão **Add file → Upload files**) e faz **Commit**.
3. Vai a **Settings → Pages**.
4. Em **Build and deployment**, escolhe **Deploy from a branch**, branch `main` e pasta `/ (root)`, e guarda.
5. Após cerca de um minuto, o app fica em `https://O-TEU-UTILIZADOR.github.io/treino-semanal/`.

## Personalizar

- Exercícios, séries e dias da semana: no início do `<script>` do `index.html` (`WARM`, `FS`, `FS2`, `CP`, `DAYS`).
- Ritmo da corrida: campo editável no ecrã de cada dia de corrida.
