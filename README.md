<h1 align="center">☁️ Nuvem Regadora (Cloudraining) 🌸</h1>

<p align="center">
  <img src="docs/Tela_inicial.jpg" alt="Tela Inicial do Nuvem Regadora" width="720" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android_%7C_Web-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android | Web" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Canvas_API-00599C?style=flat-square" alt="Canvas API" />
  <img src="https://img.shields.io/badge/Multi--Idioma-PT_%7C_EN_%7C_ES-blue?style=flat-square" alt="Multi-Idioma" />
  <img src="https://img.shields.io/badge/Status-Concluído-success?style=flat-square" alt="Status" />
</p>

---

### 🚀 Sobre o Projeto
**Nuvem Regadora** (*Cloudraining*) é um jogo casual 2D de estratégia e reflexos desenvolvido em **HTML5 Canvas** e **JavaScript puro**, estruturado para rodar de forma responsiva em dispositivos **Android** e navegadores modernos.

No controle de uma nuvem simpática, o jogador deve gerenciar seu reservatório de água e regar diferentes espécies de plantas na medida certa — mantendo cada uma na **faixa verde de hidratação**, evitando que murchem por falta d'água ou se afoguem pelo excesso, enquanto recarrega a nuvem no lago e enfrenta ondas de calor.

<p align="center">
  <img src="docs/Fase1.jpg" alt="Gameplay da Fase 1 no Nuvem Regadora" width="720" />
</p>

---

### 🌱 Mecânicas, Plantas e Poderes

#### 🪴 Espécies de Plantas
* **🌸 Flor:** Equilibrada; exige atenção constante para permanecer na faixa ideal de umidade.
* **🌵 Cacto:** Planta desértica que seca devagar, mas afoga facilmente se receber água em excesso.
* **🪷 Vitória-régia:** Planta aquática que necessita de altos níveis de hidratação e seca rapidamente.

#### ✨ Power-Ups (Bolhas Mágicas)
* **✨ Chuva Dupla:** Amplia a área e a intensidade das gotas por alguns segundos.
* **🛢️ Super Tanque:** Enche o reservatório da nuvem e permite chover sem gastar água temporariamente.
* **🌤️ Orvalho:** Estabiliza o clima e impede que as plantas percam umidade por alguns segundos.

#### 🔥 Eventos Climáticos e Progressão
* **8 Fases Progressivas:** *Primeiros Brotos*, *Bolhas Mágicas*, *Chegou o Cacto*, *Super Tanque*, *Lagoa das Vitórias-régias*, *Orvalho da Manhã*, *Onda de Calor* e *Jardim Mestre*.
* **Onda de Calor:** Aumenta drasticamente a taxa de evaporação das plantas nas fases avançadas.
* **Sistema de Estrelas e Ranking Local (`localStorage`):** Avaliação de desempenho ao final de cada fase e tabela de recordes salva no dispositivo.

---

### ✨ Diferenciais Técnicos
* **Áudio Procedural 100% Nativo:** Trilha de chuva contínua (ruído filtrado) e efeitos sonoros gerados em tempo real com a **Web Audio API**, sem dependência de arquivos externos de áudio.
* **Internacionalização (i18n) Integrada:** Suporte completo para **Português**, **English** e **Español**, com detecção automática do idioma do dispositivo.
* **Tutoriais Interativos com Preview Dinâmico:** Painéis explicativos ilustrados em tempo real no `<canvas>` sempre que uma nova planta, poder ou evento climático surge.
* **Controles Híbridos:** Suporte total a **Toque / Arrastar** (mobile/tablet), **Mouse** e **Teclado** (`←` / `→` ou `A` / `D` para mover, `Espaço` para chover e `P` / `Esc` para pausar).

---

### 💻 Tecnologias Utilizadas
* **Frontend / Game Engine:** HTML5 Canvas, CSS3, JavaScript (ES6+)
* **Áudio:** Web Audio API
* **Mobile / Empacotamento:** Android Studio / WebView

---

### ⚙️ Como Executar o Projeto

#### 🌐 No Navegador
1. Clone o repositório:
   ```bash
   git clone [https://github.com/thiagoyagame/Cloudraining.git](https://github.com/thiagoyagame/Cloudraining.git)
