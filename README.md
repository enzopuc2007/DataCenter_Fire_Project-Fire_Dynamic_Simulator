# 🔥 Simulação de Incêndio em Data Center — Fire Dynamics Simulator (FDS)

Simulação computacional (CFD) de um incêndio em um Data Center (3m × 6m × 3m) com 10 racks de servidores, detecção automática de fumaça, corte de energia e supressão com agente limpo **FK-5-1-12**, desenvolvida no **Fire Dynamics Simulator (FDS)**.

## 📋 Pré-requisitos e Requisitos do Sistema

**Softwares necessários:**
* **FDS-SMV (Fire Dynamics Simulator + Smokeview):** Baixe gratuitamente o instalador oficial para Windows (x64) no site do NIST: [Downloads Oficiais FDS-SMV](https://pages.nist.gov/fds-smv/downloads.html). *(O pacote já inclui o FDS, o visualizador Smokeview, o suporte a MPI e o terminal CMDfds).*
* **Git (opcional):** Para clonar o repositório via linha de comando ([git-scm.com](https://git-scm.com/downloads)). Você também pode baixar o projeto em `.zip` diretamente pelo GitHub.

**Requisitos de Hardware/Sistema (Ambiente de referência):**
* **Sistema Operacional:** Windows 11 (64 bits / x64) — compatível também com Windows 10 x64.
* **Processador (CPU):** Arquitetura x64 multi-core (recomendado 4 a 8+ núcleos/threads para aproveitar o processamento paralelo das 7 malhas MPI).
* **Memória RAM:** Mínimo de 8 GB (recomendado para rodar as 7 malhas em paralelo e renderizar a fumaça 3D no Smokeview sem travamentos).
* **Placa de Vídeo (GPU):** Compatível com OpenGL (necessária para renderização 3D no Smokeview).
* **Armazenamento:** Pelo menos 1 GB de espaço livre em disco para os arquivos de saída da simulação.

## 📂 Estrutura do Repositório
* **`Fire_Project/FDS_Code/`**: Contém o código-fonte da simulação (`together.fds`) e a textura dos racks (`rack.png`).
* **`Fire_Project/Simulation/`**: Contém os arquivos de saída já processados (`together.smv`, `.out`, `.prt5`, `.bf`, etc.) junto com `rack.png`, prontos para visualização imediata no Smokeview.

## ⬇️ 1. Clonar o Repositório
Abra o Prompt de Comando (`cmd`) e execute:

```cmd
git clone [https://github.com/enzopuc2007/DataCenter_Fire_Project-Fire_Dynamic_Simulator.git](https://github.com/enzopuc2007/DataCenter_Fire_Project-Fire_Dynamic_Simulator.git)
cd DataCenter_Fire_Project-Fire_Dynamic_Simulator
```

## 👀 2. Opção A — Visualizar a Simulação Pronta (Mais Rápido)
Para ver o incêndio, a fumaça e a descarga do agente limpo **FK-5-1-12** sem precisar processar os cálculos novamente:

```cmd
cd Fire_Project\Simulation
smokeview together.smv
```
*(Você também pode dar um duplo clique diretamente no arquivo `together.smv` dentro da pasta `Fire_Project/Simulation`.)*

No **Smokeview**, clique com o botão direito na tela para carregar os dados:
* **Load/Unload → 3D Smoke**: fumaça e chamas.
* **Load/Unload → Particles**: gotículas do agente extintor FK-5-1-12 saindo dos 4 bicos.
* **Load/Unload → Slice**: planos de temperatura e fração volumétrica do gás.
* **Load/Unload → Boundary**: temperatura na superfície do rack.

## ⚙️ 3. Opção B — Rodar a Simulação do Zero (CMDfds)
Caso queira editar parâmetros no `together.fds` e rodar a simulação novamente:

1. Abra o terminal **CMDfds** (instalado junto com o FDS no Windows).
2. Navegue até a pasta do código-fonte (mantenha `together.fds` e `rack.png` juntos):
```cmd
cd Fire_Project\FDS_Code
```
3. Execute a simulação. Como o domínio possui **7 malhas (`&MESH`)**, execute em paralelo com 7 processos MPI:
```cmd
fds_local -p 7 together.fds
```
*(Alternativa com MPI direto: `mpiexec -n 7 fds together.fds` | Execução em 1 núcleo, mais lenta: `fds together.fds`)*

4. Aguarde a simulação atingir `T_END = 15.0 s` e abra o arquivo `together.smv` gerado usando o Smokeview:
```cmd
smokeview together.smv
```

## 💬 Suporte e Contato
Encontrou algum problema para rodar a simulação ou quer trocar uma ideia sobre o projeto? Entre em contato diretamente pelo meu **[LinkedIn](https://www.linkedin.com/in/seu-perfil-aqui/)**!

# 🔥 Data Center Fire Simulation — Fire Dynamics Simulator (FDS)

Computational Fluid Dynamics (CFD) fire simulation of a Data Center (3m × 6m × 3m) featuring 10 server racks, automatic smoke detection, power cutoff, and **FK-5-1-12** clean agent fire suppression, built with **Fire Dynamics Simulator (FDS)**.

## 📋 Prerequisites & System Requirements

**Required Software:**
* **FDS-SMV (Fire Dynamics Simulator + Smokeview):** Download the official Windows (x64) installer for free from NIST: [Official FDS-SMV Downloads](https://pages.nist.gov/fds-smv/downloads.html). *(The bundle includes FDS, the Smokeview visualizer, MPI support, and the CMDfds terminal).*
* **Git (optional):** To clone the repository via command line ([git-scm.com](https://git-scm.com/downloads)). Alternatively, you can download the project as a `.zip` directly from GitHub.

**Hardware/System Requirements (Reference Environment):**
* **Operating System:** Windows 11 (64-bit / x64) — also compatible with Windows 10 x64.
* **Processor (CPU):** Multi-core x64 processor (4 to 8+ cores/threads recommended to take advantage of parallel processing across the 7 MPI meshes).
* **Memory (RAM):** Minimum 8 GB (recommended for running 7 parallel meshes and rendering 3D smoke smoothly in Smokeview).
* **Graphics (GPU):** OpenGL-compatible graphics card (required for 3D rendering in Smokeview).
* **Storage:** At least 1 GB of free disk space for simulation output files.

## 📂 Repository Structure
* **`Fire_Project/FDS_Code/`**: Contains the simulation source script (`together.fds`) and the server rack texture (`rack.png`).
* **`Fire_Project/Simulation/`**: Contains the pre-computed simulation output files (`together.smv`, `.out`, `.prt5`, `.bf`, etc.) along with `rack.png`, ready for immediate visualization in Smokeview.

## ⬇️ 1. Clone the Repository
Open Command Prompt (`cmd`) and run:

```cmd
git clone [https://github.com/enzopuc2007/DataCenter_Fire_Project-Fire_Dynamic_Simulator.git](https://github.com/enzopuc2007/DataCenter_Fire_Project-Fire_Dynamic_Simulator.git)
cd DataCenter_Fire_Project-Fire_Dynamic_Simulator
```

## 👀 2. Option A — View the Pre-Computed Simulation (Fastest)
To watch the fire, smoke, and **FK-5-1-12** clean agent discharge without waiting for the solver to run:

```cmd
cd Fire_Project\Simulation
smokeview together.smv
```
*(You can also double-click `together.smv` directly inside the `Fire_Project/Simulation` folder.)*

Inside **Smokeview**, right-click the viewport to load the desired outputs:
* **Load/Unload → 3D Smoke**: smoke and flames.
* **Load/Unload → Particles**: FK-5-1-12 extinguishing agent droplets from the 4 nozzles.
* **Load/Unload → Slice**: temperature and gas volume fraction slices.
* **Load/Unload → Boundary**: rack surface temperature.

## ⚙️ 3. Option B — Run the Simulation from Scratch (CMDfds)
If you want to modify parameters in `together.fds` and re-run the simulation:

1. Open **CMDfds** (the FDS Command Prompt installed on Windows).
2. Navigate to the source code folder (keep `together.fds` and `rack.png` in the same directory):
```cmd
cd Fire_Project\FDS_Code
```
3. Run the simulation. Since the domain is split into **7 meshes (`&MESH`)**, run it in parallel using 7 MPI processes:
```cmd
fds_local -p 7 together.fds
```
*(Alternative with MPI directly: `mpiexec -n 7 fds together.fds` | Single-core execution, slower: `fds together.fds`)*

4. Wait until the simulation reaches `T_END = 15.0 s`, then open the generated `together.smv` file in Smokeview:
```cmd
smokeview together.smv
```

## 💬 Support & Contact
Running into any issues executing the simulation or want to discuss the project? Feel free to reach out directly via my **[LinkedIn](https://www.linkedin.com/in/your-profile-here/)**!
