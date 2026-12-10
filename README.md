# 📸 Polaroid HD — ED-PRINT

Sistema web, em um único arquivo HTML, para montar e imprimir **polaroids em folha A4** com qualidade máxima. Feito para o dia a dia da **ED-PRINT**: enquadramento livre, legendas, adesivos, molduras coloridas e **linhas guia vermelhas** para cortar na guilhotina.

A foto original entra no PDF **sem recompressão**, então não perde qualidade em nenhum tamanho. Tudo roda **direto no navegador**, sem instalar nada e sem enviar fotos para a internet.

---

## ✨ Funcionalidades

### 1 · Fotos e modelo
- Várias fotos de uma vez, com **número de cópias** de cada uma.
- **Modelos prontos em folha A4:**
  | Modelo | Tamanho |
  |---|---|
  | 4 por folha | 9,5 × 14 cm |
  | 6 por folha | 6,79 × 10 cm |
  | 9 por folha | 6,11 × 9 cm |
  | 12 por folha | 5 × 7 cm |
  | Instax Mini | 5,4 × 8,6 cm |
- **Cor da moldura:** branca, creme, preta, rosa, azul ou menta.
- **Linha cinza de corte** em volta de cada polaroid (opcional).
- **Linhas guia vermelhas para a guilhotina:** marcas nas margens da folha, alinhadas com a borda de cada polaroid e indo até a borda do papel.

### 2 · Enquadramento
- **Arraste a foto** para escolher o corte, para ninguém ficar cortado.
- **Zoom** pela roda do mouse ou pelo controle deslizante.
- Opção **"Foto inteira, sem cortar"**.

### 3 · Personalizar
- **Legenda** com escolha de fonte, cor e tamanho.
- Fontes do sistema (Arial, Georgia, Times New Roman, Courier New, Comic Sans MS, Brush Script MT, Segoe Script) ou **fonte própria** (.ttf, .otf, .woff).
- **Adesivos PNG** que podem ser arrastados e redimensionados sobre a foto.

### 4 · Criar formato novo
- Defina nome, largura e altura (cm), janela da foto, colunas e linhas.
- Deixe janela, colunas e linhas em branco e o sistema **calcula sozinho** (janela proporcional e o máximo que cabe na folha A4).
- Os formatos criados **ficam salvos no navegador**.

### 5 · Catálogo para o cliente
- **Catálogo completo em PDF** com todos os modelos, incluindo os criados por você.
- **Só o modelo atual em PNG**, para mandar rapidinho pelo WhatsApp.
- Cada página mostra o modelo, a quantidade por folha, o tamanho, o formato e a área da foto.

### Gerar PDF
- Gera o arquivo `polaroids.pdf` em A4, pronto para imprimir e cortar.

---

## 🚀 Como usar

1. Baixe o arquivo `Polaroid HD.html` (ou clone o repositório):
   ```bash
   git clone https://github.com/eduardohro/Polaroid_HD---ED-PRINT.git
   ```
2. Abra no navegador (Chrome, Edge ou Firefox).
3. Adicione as fotos, escolha o modelo e a cor da moldura.
4. Ajuste o enquadramento, a legenda e os adesivos.
5. Clique em **Gerar PDF**.

> 🖨️ Na hora de imprimir, use **tamanho real / 100%** (sem "ajustar à página") para as medidas e as linhas guia saírem certas.

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro, **sem bibliotecas externas**
- Gerador de PDF próprio, que insere a foto original direto no arquivo (sem perder qualidade)
- `localStorage` para guardar os formatos personalizados

## 📁 Estrutura

```
Polaroid_HD---ED-PRINT/
├── Polaroid HD.html
└── README.md
```

## 👤 Autor

**Eduardo** — Engenheiro de Software · [@eduardohro](https://github.com/eduardohro)

Desenvolvido para uso na **ED-PRINT**.
