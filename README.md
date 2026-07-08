# Erik Martins — Portfólio Pessoal

Landing page pessoal construída em **React + Tailwind CSS**, com identidade visual inspirada em terminal Linux e na paleta de cores do **Debian**. Serve como currículo/portfólio técnico, com timeline de experiência no estilo `git log`, projetos listados como `ls -la` e skills como pacotes `apt`.

## ✨ Destaques

- **Hero em formato terminal** — simula comandos reais (`whoami`, `cat headline.txt`, `status --current`) com cursor piscando.
- **Tema claro/escuro** — alternável pelo botão no topo da página, mantendo o vermelho Debian (`#c8102e` / `#b30d27`) como accent em ambos.
- **Experiência como `git log --oneline`** — cada cargo é um "commit", com hash curto, data e bullets como linhas de diff (`+`).
- **Projetos como repositórios** — cards com stack, link do repo e, quando existir, link de demo.
- **Skills como `apt list --installed`** — organizadas por categoria (linguagens, frameworks, ferramentas, soft skills).
- **Foto de perfil com fundo removido**, embutida como imagem otimizada.
- Totalmente **responsivo** (mobile-first), com foco visível para navegação por teclado e respeito a `prefers-reduced-motion`.

## 🛠️ Stack técnica

- **React** (componente funcional, sem props obrigatórias)
- **Tailwind CSS** (utilitários padrão, sem classes arbitrárias)
- **lucide-react** para ícones
- CSS puro (variáveis customizadas) para o sistema de temas claro/escuro

## 📁 Estrutura

```
erik-martins-portfolio.jsx   # Componente único (export default), contém:
  ├── TOKENS                 # Design tokens em CSS (:root + [data-theme])
  ├── EXPERIENCE[]            # Dados da timeline profissional
  ├── PROJECTS[]              # Dados dos projetos em destaque
  ├── SKILLS[]                # Skills agrupadas por categoria
  └── ErikMartinsPortfolio()  # Componente principal (hero, seções, footer)
```

## 🎨 Sistema de tema

O tema é controlado por um atributo `data-theme` (`"dark"` ou `"light"`) na raiz do componente, alternado via `useState`. As cores são definidas como variáveis CSS em dois blocos (`[data-theme="dark"]` e `[data-theme="light"]`), então basta editar os valores em `TOKENS` para ajustar a paleta sem tocar no restante do código:

| Variável | Escuro | Claro |
|---|---|---|
| `--bg` | `#0b0b0d` | `#f6f4f0` |
| `--red` (accent) | `#c8102e` | `#b30d27` |
| `--text` | `#ececea` | `#201e1b` |

## ▶️ Como rodar localmente

Este arquivo é um componente React único. Para rodar fora do ambiente onde foi gerado:

1. Crie um projeto novo (ex: com [Vite](https://vitejs.dev/)):
   ```bash
   npm create vite@latest meu-portfolio -- --template react
   cd meu-portfolio
   npm install
   ```
2. Instale as dependências usadas no componente:
   ```bash
   npm install lucide-react
   npx tailwindcss init -p
   ```
3. Configure o Tailwind (`tailwind.config.js`) apontando para seus arquivos `.jsx`, e importe o CSS do Tailwind no `main.jsx`/`index.css`.
4. Copie `erik-martins-portfolio.jsx` para `src/`, importe e renderize no `App.jsx`:
   ```jsx
   import Portfolio from "./erik-martins-portfolio";
   export default function App() {
     return <Portfolio />;
   }
   ```
5. `npm run dev` e acesse `http://localhost:5173`.

## ✏️ Customização rápida

- **Trocar dados pessoais**: edite os arrays `EXPERIENCE`, `PROJECTS` e `SKILLS` no topo do arquivo.
- **Trocar foto**: substitua a constante `PROFILE_PHOTO` por outra imagem em base64 (`data:image/png;base64,...`) ou por um caminho de arquivo importado.
- **Trocar cor de destaque**: ajuste `--red`, `--red-bright` e `--red-deep` em cada bloco de tema.
- **Tema padrão**: altere o valor inicial de `useState("dark")` para `"light"` se preferir abrir no tema claro.

## 📬 Contato

- GitHub: [github.com/Erik-martins99](https://github.com/Erik-martins99)

---

*Gerado como parte de um projeto de portfólio pessoal — sinta-se à vontade para adaptar copy, cores e estrutura.*