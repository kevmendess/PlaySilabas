<div align="center">
<img src="./src/assets/inicio/logo_playsilabas.png" alt="Logo PlaySílabas" width="350" />
  
<!-- # PlaySílabas -->

### Jogo Educacional Interativo de Alfabetização e Consciência Fonológica

Aplicação web educacional desenvolvida em React para apoiar o processo de alfabetização infantil por meio da associação visual, sonora e tátil de sílabas.

![React 19](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![Vite 8](https://img.shields.io/badge/Build-Vite%208-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ESModules-F7DF1E?logo=javascript&logoColor=black)
![Áudio TTS](https://img.shields.io/badge/Áudio-Python%20%7C%20edge--tts-3776AB?logo=python&logoColor=white)

</div>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Estrutura das fases](#estrutura-das-fases)
- [Regras de interação e design](#regras-de-interação-e-design)
- [Geração dos áudios (Text-to-Speech)](#geração-dos-áudios-text-to-speech)
- [Arquitetura e organização](#arquitetura-e-organização)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Como executar](#como-executar)
- [Observações](#observações)

## Sobre o projeto

O **PlaySílabas** é uma aplicação web interativa projetada para auxiliar crianças na fase inicial de alfabetização, estimulando a consciência fonológica e o reconhecimento silábico[cite: 6].

Em cada desafio, a criança observa a ilustração de uma palavra, escuta sua pronúncia completa e interage com blocos sonoros para identificar e encaixar as sílabas faltantes[cite: 6]. A experiência é guiada pelo mascote **Mílo**, que oferece instruções por voz, dicas contextuais e reforço positivo[cite: 6, 7].

A interface adota princípios de **Calm Design**, utilizando paleta de cores suaves, tipografia arredondada (`Nunito`) e feedback visual não punitivo para reduzir a sobrecarga cognitiva durante o aprendizado[cite: 6].

## Funcionalidades

### Tela inicial e acolhimento

Apresenta a identidade visual do jogo, o mascote interativo e o acesso direto à trilha de aprendizagem com narração de boas-vindas[cite: 6].

### Mapa de fases progressivo

Exibe uma trilha visual com **5 fases sequenciais** organizadas em três estados distintos:

- **Concluída (`FEITA!`):** fases já superadas, que permanecem liberadas para revisão;
- **Ativa (`FASE LIBERADA!`):** desafio atual disponível para jogar;
- **Bloqueada:** fases futuras aguardando a conclusão das etapas anteriores[cite: 6].

### Desafio de montagem silábica

Cada fase apresenta uma palavra-alvo acompanhada de ilustração, botão para ouvir a palavra completa, slots de montagem e uma bandeja com opções de sílabas[cite: 6]. O sistema suporta dois modos de interação:

- **Clique/Toque:** seleciona o bloco silábico na bandeja e encaixa ao tocar no slot `?`;
- **Arrastar e Soltar (Drag and Drop):** permite arrastar o bloco diretamente até a lacuna desejada[cite: 6].

### Reprodutor de áudio sequencial e individual

Cada bloco silábico, balão de fala do mascote e botão de instrução dispara arquivos de áudio dedicados, interrompendo reproduções anteriores para evitar sobreposição sonora[cite: 6]. Ao concluir a última fase da trilha, o sistema reproduz automaticamente uma sequência encadeada de encerramento e pausa saudável (*stopping cue*)[cite: 6, 7].

## Estrutura das fases

A progressão pedagógica aumenta gradualmente a complexidade da posição e da quantidade de lacunas:

| Fase | Título | Palavra | Estrutura apresentada | Lacunas |
|---|---|---|---|---|
| 1 | Primeiros Sons | `SAPO` | `SA` + `?` | Sílaba final (`PO`) |
| 2 | Os Sons | `SAPO` | `SA` + `?` | Sílaba final (`PO`) |
| 3 | Novas Palavras | `CAVALO` | `CA` + `VA` + `?` | Sílaba final (`LO`) |
| 4 | Sílaba do Meio | `BONECA` | `BO` + `?` + `CA` | Sílaba medial (`NE`) |
| 5 | Desafio Final | `ABACAXI` | `A` + `?` + `?` + `XI` | Duas lacunas (`BA` e `CA`)[cite: 6] |

## Regras de interação e design

Alguns critérios implementados na experiência do usuário:

- **Feedback construtivo (Calm Design):** ao selecionar uma sílaba incorreta, o bloco executa uma animação suave de balanço (`balancoSuave`) em tons pastel, acompanhada de uma dica sonora incentivando a escuta individual dos blocos, sem utilizar alertas vermelhos ou mensagens punitivas;
- **Bloqueio de progressão linear:** uma fase só é desbloqueada após o preenchimento correto de todas as lacunas da fase anterior;
- **Adaptação dinâmica de layout:** palavras de 4 sílabas (como `ABACAXI`) ajustam automaticamente o espaçamento e as dimensões dos blocos na linha de montagem;
- **Prevenção de tradução automática:** a aplicação configura `translate="no"` no documento HTML para impedir que navegadores alterem a grafia das sílabas isoladas durante o jogo[cite: 6].

## Geração dos áudios (Text-to-Speech)

Todos os recursos sonoros do jogo (narrações do mascote, pronúncia das palavras inteiras, sons isolados de sílabas e feedbacks) foram pré-gerados em etapa externa de produção por meio de um script auxiliar em Python utilizando a biblioteca **`edge-tts`** (Microsoft Edge Neural Text-to-Speech)[cite: 7].

> **Nota:** o script Python gerador não está versionado dentro deste repositório; os arquivos finais em `.mp3` já vêm prontos e incluídos na pasta `public/audios/` para consumo direto pela aplicação React[cite: 6].

### Parâmetros de síntese utilizados na produção

| Parâmetro | Configuração | Finalidade |
|---|---|---|
| Voz Neural | `pt-BR-FranciscaNeural` | Voz feminina natural em português brasileiro com dicção clara para o público infantil. |
| Velocidade (`rate`) | `-10%` | Ritmo levemente desacelerado para facilitar a compreensão fonética das sílabas. |
| Formato de saída | `.mp3` | Compatibilidade nativa com a API `Audio` dos navegadores e baixo peso de carregamento[cite: 6, 7]. |

### Fluxo de síntese adotado

1. Mapeamento de cada identificador de áudio (ex: `05_palavra_sapo`, `06_silaba_sa`, `25_erro_complexo_boneca`) ao seu roteiro textual, utilizando acentuação fonética estratégica (ex: `"Sá... Sá."`, `"Bó... Bó"`) para garantir a pronúncia aberta ou fechada correta da sílaba isolada[cite: 7].
2. Síntese assíncrona via `edge_tts.Communicate`, exportando os arquivos `.mp3` diretamente para o diretório estático `public/audios/`[cite: 7].
3. Reprodução sob demanda no front-end pelo utilitário `src/utils/audioPlayer.js`, sem necessidade de backend ou API externa em tempo de execução[cite: 6].

## Arquitetura e organização

O projeto segue uma arquitetura componentizada em React, separando telas, componentes reutilizáveis, dados pedagógicos das fases e tokens visuais:

```text
playsilabas/
├── public/
│   └── audios/                # Arquivos .mp3 pré-gerados via edge-tts
├── src/
│   ├── assets/
│   │   ├── inicio/            # Mascote, ícones e elementos da tela inicial
│   │   └── mapa/              # Ilustrações dos desafios, cadeado e alto-falante
│   ├── components/
│   │   ├── BalaoMascote/      # Balão interativo de fala e áudio do mascote
│   │   ├── BlocoSilaba/       # Bloco clicável/arrastável (fixa, opção, encaixada)
│   │   └── FaseNode/          # Nó visual de cada fase na trilha
│   ├── data/
│   │   └── fases.jsx          # Configuração das palavras, sílabas, dicas e áudios
│   ├── pages/
│   │   ├── TelaInicial/       # Tela de boas-vindas e início do jogo
│   │   ├── MapaFases/         # Trilha progressiva com 5 fases
│   │   └── TelaDesafio/       # Mecânica principal de montagem das palavras
│   ├── styles/
│   │   ├── tokens.css         # Variáveis CSS da paleta Calm Design
│   │   └── global.css         # Tipografia Nunito e estilos globais
│   ├── utils/
│   │   └── audioPlayer.js     # Controle de reprodução individual e sequencial
│   ├── App.jsx                # Gerenciamento de navegação e progresso das fases
│   └── main.jsx               # Ponto de entrada da aplicação React
├── index.html
├── package.json
└── vite.config.js
```

### Responsabilidade das camadas

| Camada | Responsabilidade |
|---|---|
| `pages` | Gerenciar o fluxo de cada tela (`TelaInicial`, `MapaFases` e `TelaDesafio`). |
| `components` | Encapsular elementos reutilizáveis de interface e interação sonora (`BlocoSilaba`, `BalaoMascote`, `FaseNode`). |
| `data` | Centralizar o conteúdo pedagógico de cada fase, facilitando a adição de novas palavras. |
| `utils` | Controlar a reprodução de áudio HTML5 e encadeamento de falas. |
| `styles` | Definir os tokens semânticos de cores e regras globais de tipografia[cite: 6]. |

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| React 19 | Construção da interface declarativa e gerenciamento de estado das fases[cite: 6]. |
| Vite 8 | Bundler e servidor de desenvolvimento rápido[cite: 6]. |
| CSS3 (Custom Properties) | Estilização modular e tokens da paleta Calm Design[cite: 6]. |
| Web Audio / HTML5 Audio API | Reprodução de feedbacks sonoros e narrações[cite: 6]. |
| Python + `edge-tts` | Ferramenta externa utilizada para pré-gerar os arquivos de voz neural em `.mp3`[cite: 7]. |
| Oxlint | Análise estática e padronização do código React[cite: 6]. |

## Como executar

### Pré-requisitos

- **Node.js** (versão 18 ou superior) e **npm**.

*(Não é necessário instalar Python ou `edge-tts` para executar o projeto, pois todos os arquivos `.mp3` já estão incluídos no repositório)[cite: 6].*

### 1. Clonar o repositório

```bash
git clone [https://github.com/kevmendess/playsilabas.git](https://github.com/kevmendess/playsilabas.git)
cd playsilabas
```

### 2. Instalar dependências e iniciar o servidor

```bash
npm install
npm run dev
```

Após iniciar, acesse o endereço local exibido no terminal (geralmente `http://localhost:5173`).

## Observações

- O script Python utilizado na etapa de geração dos áudios foi executado localmente fora do repositório e não faz parte do código versionado; para adicionar novas falas, basta incluir os arquivos `.mp3` correspondentes em `public/audios/` e referenciá-los em `src/data/fases.jsx`[cite: 6, 7].
- O progresso das fases desbloqueadas é mantido em memória durante a sessão ativa (`useState` em `App.jsx`), reiniciando ao recarregar a página[cite: 6].
- Alguns navegadores exigem uma primeira interação do usuário (como o clique no botão **JOGAR**) antes de liberar a reprodução automática de áudio[cite: 6].
- O diretório `public/audios_playsilabas/` contém versões anteriores de prototipagem sonora, enquanto a aplicação em produção consome exclusivamente os arquivos de `public/audios/`[cite: 6].

---

<div align="center">
Desenvolvido por Kevin Iohan Mendes de Sousa, estudante de Engenharia de Software na Universidade Federal do Ceará (UFC), Campus Russas, unindo desenvolvimento front-end em React, design centrado no usuário e síntese de voz para apoiar a alfabetização infantil[cite: 6, 7].
</div>
