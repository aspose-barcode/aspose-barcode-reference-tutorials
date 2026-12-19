---
category: general
date: 2026-12-19
description: Como criar código de barras em C# com um tutorial de gerador de código
  de barras. Aprenda a gerar código de barras em C#, definir altura personalizada
  do código de barras e alterar a altura do código de barras facilmente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create barcode
- generate barcode c#
- barcode generator tutorial
- custom barcode height
- change barcode height
language: pt
lastmod: 2026-12-19
og_description: Como criar código de barras em C# usando um gerador simples. Este
  guia mostra como gerar código de barras em C#, definir uma altura personalizada
  para o código de barras e alterar a altura do código de barras em apenas algumas
  linhas.
og_image_alt: Screenshot of a barcode created in C# showing custom height – how to
  create barcode
og_title: Como criar código de barras em C# – tutorial completo de gerador de código
  de barras
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: How to create barcode in C# with a barcode generator tutorial. Learn
    to generate barcode C# code, set custom barcode height, and change barcode height
    easily.
  headline: How to create barcode in C# – step‑by‑step guide
  type: TechArticle
tags:
- barcode
- C#
- coding tutorial
title: Como criar código de barras em C# – guia passo a passo
url: /pt/python-java/general/how-to-create-barcode-in-c-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar código de barras em C# – guia passo a passo

Se você precisa **como criar código de barras** em uma aplicação .NET, este tutorial mostra uma solução concisa e pronta para produção. Você aprenderá como **gerar código de barras C#**, configurar uma **altura de código de barras personalizada** e **alterar a altura do código de barras** dinamicamente sem sair do seu IDE.

Criar códigos de barras não requer uma biblioteca pesada ou configuração complexa. Ao final deste guia você terá um trecho reutilizável que produz códigos de barras DataBar Omnidirectional em qualquer altura que especificar, pronto para ser salvo como arquivos PNG.

## Pré-requisitos

- .NET 6.0 ou superior (o exemplo também funciona com .NET Framework 4.7+)  
- Uma referência ao pacote NuGet **Aspose.BarCode for .NET** (ou qualquer biblioteca compatível que exponha `BarcodeGenerator`, `EncodeTypes` e `BarCodeImageFormat`).  
- Familiaridade básica com a sintaxe C# e Visual Studio (ou seu IDE preferido).

> **Dica profissional:** Se você estiver usando um SDK de código de barras diferente, os nomes das propriedades (`XDimension`, `BarHeight`) geralmente são semelhantes; basta mapeá‑los para a API correspondente.

## Etapa 1: Criar um gerador de código de barras – fundamentos de como criar código de barras

Primeiro, instancie o `BarcodeGenerator` com a simbologia desejada e a string de dados. Neste exemplo usamos o tipo **DataBar Omnidirectional**, que é ideal para aplicações de varejo e GS1‑128.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1: Create a DataBar Omnidirectional barcode generator with the desired data
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarOmniDirectional, "(01)12345678901231");
```

**Por que esta etapa é importante:** O enum `EncodeTypes` informa à biblioteca qual padrão de código de barras seguir, enquanto a string de dados `"(01)12345678901231"` codifica um identificador de produto GTIN‑14. Alterar a simbologia ou a string de dados permite reutilizar o mesmo código para QR codes, Code 128, etc.

## Etapa 2: Definir a X‑dimension – parte essencial do tutorial do gerador de código de barras

A X‑dimension (largura do módulo) controla o tamanho da barra fina. Um valor de **2 px** funciona bem na maioria dos cenários de exibição em tela.

```csharp
// Step 2: Set the X‑dimension (module width) to 2 px
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Por que você deve defini‑la:** Uma X‑dimension consistente garante que o código de barras seja lido corretamente em diferentes impressoras e scanners. Se precisar de resolução maior, aumente o valor em pixels proporcionalmente.

## Etapa 3: Gerar a primeira imagem com uma altura de código de barras personalizada

Agora aplicamos uma **altura de código de barras personalizada** de 30 px e salvamos a imagem. Isso demonstra a parte “gerar código de barras C#” do tutorial.

```csharp
// Step 3: Configure the bar height to 30 px and save the image
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 30;
barcodeGenerator.Save("YOUR_DIRECTORY/DatabarBarHeight30Pixels.png", BarCodeImageFormat.Png);
```

**Explicação:**  
- `BarHeight.Pixels` define o tamanho vertical das barras.  
- `Save` grava o arquivo PNG na pasta especificada.  
- A imagem resultante se parece com isto:

![Código de barras gerado com altura personalizada – como criar código de barras](barcode-example-30px.png "Código de barras gerado com altura personalizada – como criar código de barras")

> **Observação:** Substitua `YOUR_DIRECTORY` por um caminho absoluto ou relativo ao qual sua aplicação possa gravar.

## Etapa 4: Alterar a altura do código de barras – demonstrando a técnica de mudança de altura

Para ilustrar **alterar a altura do código de barras**, simplesmente atribuímos um novo valor à mesma propriedade e chamamos `Save` novamente. Não há necessidade de recriar o gerador.

```csharp
// Step 4: Change the bar height to 60 px and save the new image
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 60;
barcodeGenerator.Save("YOUR_DIRECTORY/DatabarBarHeight60Pixels.png", BarCodeImageFormat.Png);
```

**Por que isso funciona:** A instância `BarcodeGenerator` mantém todas as demais configurações (simbologia, dados, X‑dimension). Atualizar apenas a altura é rápido e eficiente em memória, o que é útil quando você precisa de vários tamanhos para o mesmo código de produto.

A segunda imagem aparecerá mais alta, preservando a mesma largura e os mesmos dados:

![Código de barras com altura aumentada – como criar código de barras](barcode-example-60px.png "Código de barras com altura aumentada – como criar código de barras")

## Etapa 5: Encapsular a lógica em um método reutilizável (opcional)

Se você planeja gerar códigos de barras com alturas variadas ao longo do seu projeto, encapsule as etapas em um método auxiliar:

```csharp
/// <summary>
/// Generates a DataBar Omnidirectional barcode image with a custom height.
/// </summary>
/// <param name="data">The data string to encode (e.g., GTIN).</param>
/// <param name="heightPx">Desired bar height in pixels.</param>
/// <param name="outputPath">Full file path for the PNG image.</param>
public static void GenerateDatabar(string data, int heightPx, string outputPath)
{
    var generator = new BarcodeGenerator(EncodeTypes.DatabarOmniDirectional, data);
    generator.Parameters.Barcode.XDimension.Pixels = 2;      // fixed X‑dimension
    generator.Parameters.Barcode.BarHeight.Pixels = heightPx;
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

Agora você pode chamar:

```csharp
GenerateDatabar("(01)12345678901231", 30, "Bar30.png");
GenerateDatabar("(01)12345678901231", 60, "Bar60.png");
```

**Benefícios:**  
- Centraliza a configuração, reduzindo código duplicado.  
- Torna trivial **gerar código de barras C#** com qualquer altura.  
- Alinha‑se aos princípios de clean‑code ensinados em muitos recursos de **tutorial de gerador de código de barras**.

## Perguntas frequentes & casos de borda

| Pergunta | Resposta |
|----------|----------|
| *Posso usar outros formatos de imagem?* | Sim. Substitua `BarCodeImageFormat.Png` por `Jpeg`, `Bmp` ou `Gif`, conforme suportado pelo SDK. |
| *E se eu precisar de uma X‑dimension maior?* | Ajuste `XDimension.Pixels` antes de chamar `Save`. Valores maiores aumentam o tamanho geral do código de barras, o que pode ser necessário para impressoras de baixa resolução. |
| *A altura da barra tem limite?* | O SDK normalmente aceita qualquer inteiro positivo. Valores extremamente altos podem exceder a área da imagem; você também pode definir `ImageHeight` manualmente, se necessário. |
| *Como incorporo o código de barras em um PDF?* | Use uma biblioteca PDF (por exemplo, Aspose.PDF) para carregar o PNG e inseri‑lo em uma página PDF. O mesmo `BarcodeGenerator` pode exportar diretamente para o formato `Pdf`, se o SDK oferecer suporte. |
| *Posso gerar vários códigos de barras em um loop?* | Absolutamente. Crie um novo `BarcodeGenerator` por iteração ou reutilize um e altere a propriedade `EncodeText`. |

## Conclusão

Agora você sabe **como criar código de barras** em C# usando um padrão de gerador conciso. O tutorial abordou:

- Instanciar um **gerador de código de barras** para a simbologia DataBar Omnidirectional.  
- Definir uma **altura de código de barras personalizada** (30 px, 60 px) e **alterar a altura do código de barras** em tempo real.  
- Salvar a saída como arquivos PNG e, opcionalmente, encapsular a lógica em um método reutilizável.

A partir daqui você pode explorar outras simbologias, integrar as imagens em relatórios ou gerar PDFs diretamente. Os mesmos princípios se aplicam a qualquer cenário de **gerar código de barras C#**, proporcionando uma base sólida para todos os seus projetos relacionados a códigos de barras.

---

*Pronto para evoluir? Experimente gerar QR codes, adicionar filtros de cor ou incorporar o código de barras em uma view ASP.NET Core MVC. Boa codificação!*

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como criar imagem de código de barras em C# com altura ajustável](/barcode/english/python-java/general/how-to-create-barcode-image-in-c-with-adjustable-height/)
- [Como alterar a altura do código de barras em C# – Guia completo](/barcode/english/python-java/general/how-to-change-barcode-height-in-c-complete-guide/)
- [Como criar código de barras PDF417 em C# com um gerador de códigos de barras](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-in-c-with-a-barcode-generator/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}