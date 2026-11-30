---
category: general
date: 2026-11-30
description: Aprenda a criar códigos de barras postais em C# usando o BarcodeGenerator,
  definir a altura das barras e salvar imagens de códigos de barras de forma eficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create postal barcode
- set bar height
- how to generate barcode
- how to save barcode
- c# barcode generator
language: pt
lastmod: 2026-11-30
og_description: Crie código de barras postal em C# rapidamente. Este tutorial mostra
  como gerar o código de barras, definir a altura das barras e salvar os arquivos
  de código de barras com o gerador de códigos de barras em C#.
og_image_alt: Screenshot of a postal barcode created with C# barcode generator
og_title: Crie um código de barras postal em C# – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create postal barcode in C# using the BarcodeGenerator,
    set bar height, and save barcode images efficiently.
  headline: How to create postal barcode in C# with a barcode generator
  type: TechArticle
tags:
- barcode
- C#
- imaging
title: Como criar código de barras postal em C# com um gerador de códigos de barras
url: /pt/python-java/general/how-to-create-postal-barcode-in-c-with-a-barcode-generator/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar código de barras postal em C# com um gerador de códigos de barras

Se você precisa **criar código de barras postal** para um sistema de correspondência, este guia mostra o fluxo de trabalho completo. Você verá como gerar o código de barras, definir a altura das barras e salvar os arquivos PNG resultantes usando um gerador de códigos de barras em C#.

Gerar um código de barras postal não requer um serviço externo complexo. Ao final deste tutorial você terá duas imagens de código de barras — uma com altura de barra curta de 10 pixels e outra com 30 pixels — prontas para serem impressas em envelopes. Os únicos pré‑requisitos são um ambiente de desenvolvimento .NET e a biblioteca `BarcodeGenerator`.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 SDK ou posterior instalado  
* Uma IDE C# como Visual Studio 2022 (qualquer editor que suporte .NET funciona)  
* O pacote NuGet `BarcodeGenerator` (por exemplo, `Aspose.Barcode` ou equivalente)  

Você pode instalar o pacote com o seguinte comando:

```bash
dotnet add package Aspose.Barcode
```

> **Dica:** Mantenha a versão do pacote atualizada; a versão mais recente adiciona suporte a padrões postais mais novos.

## Etapa 1: Inicializar o gerador de código de barras e escolher o formato Planet

O primeiro passo é criar uma instância `BarcodeGenerator` que codifique os dados usando a **simbolologia postal Planet**. Planet é um formato comum para códigos de barras ZIP‑plus‑4 dos EUA.

```csharp
using Aspose.BarCode.Generation;

// Create a Planet barcode generator with the data to encode
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(EncodeTypes.Planet, "123456");
```

O enum `EncodeTypes.Planet` indica à biblioteca que ela deve aplicar as regras corretas de codificação para códigos de barras postais. A string `"123456"` representa o código ZIP que você deseja incorporar.

## Etapa 2: Definir a altura das barras e outras dimensões comuns

Um código de barras postal consiste em barras altas e curtas. Ajustar a altura das barras curtas permite atender a requisitos específicos de impressão. Esta etapa também configura a largura do módulo e a altura geral do código de barras.

```csharp
// Set the width of a single module (the smallest bar unit)
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;

// Set the overall height of the barcode (tall bars)
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;

// Set the short‑bar height for the postal barcode
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10;
```

* `XDimension.Pixels` controla a largura de cada linha vertical.  
* `BarHeight.Pixels` define a altura das barras altas.  
* `PostalShortBarHeight.Pixels` determina quão curtas as barras curtas aparecerão.  

Essas configurações atendem ao requisito de **definir altura das barras** para a maioria dos equipamentos de correspondência.

## Etapa 3: Como salvar o código de barras – primeira imagem com altura de barra curta 10 pixels

Agora você pode gerar o arquivo de imagem. O método `Save` grava o código de barras no sistema de arquivos usando o formato especificado.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                      BarCodeImageFormat.Png);
```

O arquivo `PostalPlanetShortBarHeight10Pixels.png` contém um código de barras postal onde as barras curtas têm 10 pixels de altura. Você pode abrir o PNG em qualquer visualizador de imagens para verificar as dimensões.

## Etapa 4: Alterar a altura da barra curta para um cenário de impressão diferente

Se a sua impressora requer um contraste visual maior, aumente a altura da barra curta. Alterar a propriedade após a primeira gravação **não** afeta a imagem já salva.

```csharp
// Update the short‑bar height to 30 pixels
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;
```

## Etapa 5: Como salvar o código de barras – segunda imagem com altura de barra curta 30 pixels

Salve o código de barras novamente para gerar uma segunda imagem que reflita a nova altura da barra curta.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                      BarCodeImageFormat.Png);
```

Agora você tem dois arquivos PNG, cada um demonstrando uma configuração diferente de altura de barra curta. Ambas as imagens estão prontas para inclusão em etiquetas de correspondência ou trabalhos de impressão em massa.

![Código de barras postal criado com gerador de códigos de barras C#](postal-barcode-example.png "Criar código de barras postal em C# – exemplo de saída")

*A captura de tela acima mostra o código de barras gerado na Etapa 3.*

## Por que cada configuração importa

* **Largura do módulo (`XDimension`)** – Determina a largura geral do código de barras. Módulos muito estreitos podem não ser lidos de forma confiável; módulos muito largos aumentam o tamanho da etiqueta.  
* **Altura da barra alta (`BarHeight`)** – Controla a altura máxima. A maioria dos padrões postais exige pelo menos 0,5 polegadas para as barras altas.  
* **Altura da barra curta (`PostalShortBarHeight`)** – O contraste entre barras altas e curtas é crítico para scanners ópticos. Ajuste esse valor para corresponder ao DPI da sua impressora.  

Entender esses parâmetros ajuda a atender às especificações do USPS ou de outras autoridades postais sem processamento adicional.

## Casos extremos e variações comuns

| Situação | Ajuste |
|-----------|------------|
| **Simbolologia postal diferente** (ex.: **POSTNET**) | Substitua `EncodeTypes.Planet` por `EncodeTypes.Postnet`. |
| **Saída de resolução mais alta** | Aumente `XDimension.Pixels` e `BarHeight.Pixels` proporcionalmente. |
| **Salvar como SVG para dimensionamento vetorial** | Use `BarCodeImageFormat.Svg` na chamada `Save`. |
| **Gerar múltiplos códigos de barras em um loop** | Reutilize a mesma instância `BarcodeGenerator` e altere apenas a propriedade `CodeText` antes de cada `Save`. |

Essas variações ilustram como o mesmo **c# barcode generator** pode atender a diversos fluxos de trabalho de correspondência.

## Exemplo completo e executável

Copie o programa a seguir para um novo projeto de console e veja todo o processo em ação.

```csharp
using System;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize generator for Planet format
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.Planet, "123456");

        // 2️⃣ Configure dimensions
        generator.Parameters.Barcode.XDimension.Pixels = 4;          // Module width
        generator.Parameters.Barcode.BarHeight.Pixels = 50;        // Tall bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10; // Short bar = 10px

        // 3️⃣ Save first image (short‑bar height 10 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 10 px.");

        // 4️⃣ Change short‑bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;

        // 5️⃣ Save second image (short‑bar height 30 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 30 px.");
    }
}
```

Executar este programa produz as duas imagens PNG mostradas anteriormente. Nenhuma configuração adicional é necessária.

## Conclusão

Agora você sabe como **criar código de barras postal** em C# usando um gerador de códigos de barras, **definir a altura das barras** e **salvar imagens de código de barras** no formato PNG. O exemplo cobre os parâmetros essenciais, demonstra duas alturas de barra curta diferentes e destaca como adaptar o código para outros padrões postais ou formatos de saída.

Próximos passos que você pode explorar incluem:

* Integrar os códigos de barras gerados em um fluxo de trabalho de correspondência automatizado  
* Usar `BarCodeImageFormat.Svg` para gráficos vetoriais escaláveis  
* Adicionar lógica de tratamento de erros para códigos ZIP inválidos  

Experimente as configurações para combinar com o DPI da sua impressora e as especificações do serviço postal. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui código completo e funcional com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to create postal barcode images in C# using Aspose.BarCode](/barcode/english/python-java/general/how-to-create-postal-barcode-images-in-c-using-aspose-barcod/)
- [How to create postal barcode in C# with custom size and PNG output](/barcode/english/python-java/general/how-to-create-postal-barcode-in-c-with-custom-size-and-png-o/)
- [Create Postal Barcode Images – Change Barcode Height Easily](/barcode/english/python-java/general/create-postal-barcode-images-change-barcode-height-easily/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}