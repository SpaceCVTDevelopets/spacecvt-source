# SpaceCVT-Source
Este repositório é dedicado ao armazenamento, versionamento e organização de todos os arquivos brutos e assets editáveis do projeto **SpaceCVT**

O objetivo de manter estes arquivos em um repositório separado é garantir que o repositório principal de código do jogo permaneça leve, centralizando aqui os arquivos binários e de mídia de grande porte.

## 📦 Conteúdo do Repositório

Aqui você encontrará os arquivos base utilizados no desenvolvimento do jogo, divididos nas seguintes categorias:

* **Modelos 3D:** Arquivos de modelagem (ex: `.blend`, `.fbx`, `.obj`).
* **Texturas e Materiais:** Imagens de mapeamento e texturização (ex: `.png`, `.tga`).
* **Imagens:** Artes conceituais, referências, ícones e elementos de UI/UX editáveis (ex: `.psd`, `.ai`).
* **Áudios:** Efeitos sonoros (SFX), trilhas sonoras e dublagens (ex: `.wav`, `.ogg`, `.mp3`).

## ⚠️ Pré-requisitos

Como este repositório armazena arquivos pesados, utilizamos o **Git Large File Storage (Git LFS)**. É obrigatório ter o Git LFS instalado na sua máquina antes de clonar este repositório, caso contrário, você baixará apenas ponteiros de texto em vez dos arquivos reais.

1. Baixe e instale o Git LFS a partir do [site oficial](https://git-lfs.com/).
2. Após a instalação, abra o seu terminal e execute o comando abaixo uma única vez para configurar o LFS na sua conta de usuário:
```bash
git lfs install

```



## 🚀 Como Clonar e Sincronizar

Para obter os arquivos completos na sua máquina, siga os passos abaixo:

1. **Clone o repositório:**

Clone por HTTPs:
```bash
git clone https://github.com/SpaceCVTDevelopets/3D_Models.git

```

ou clone por SSH:
```bash
git clone git@github.com:SpaceCVTDevelopets/3D_Models.git

```

2. **Acesse a pasta clonada:**
```bash
cd SpaceCVT_Models

```


3. **Garanta que todos os arquivos pesados foram baixados:**
```bash
git lfs pull

```



Sempre que houver atualizações de outros membros da equipe, utilize `git pull` para baixar o histórico e, em seguida, `git lfs pull` para baixar os arquivos grandes correspondentes.

## 🛠️ Como Adicionar Novos Arquivos (Guia para Contribuidores)

Ao adicionar novos tipos de arquivos pesados (como uma nova extensão de modelo 3D), é importante garantir que eles sejam rastreados pelo Git LFS antes de fazer o commit.

1. Para rastrear uma nova extensão de arquivo se ele não existir no `.gitattributes` (exemplo: `.mp4`), use:
```bash
git lfs track "*.mp4"

```


2. Certifique-se de adicionar o arquivo `.gitattributes` gerado pelo comando acima no seu commit:
```bash
git add .gitattributes

```


3. Em seguida, adicione, faça o commit e o push dos seus arquivos normalmente:
```bash
git add .
git commit -m "Adiciona novos modelos e texturas da fase 1"
git push

```
