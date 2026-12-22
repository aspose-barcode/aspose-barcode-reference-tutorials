---
category: general
date: 2026-12-22
description: Como gerar imagem de código de barras usando Aspose.BarCode para .NET.
  Aprenda a criar um código de barras PDF417 com campos MacroPdf417 e salvá‑lo como
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: pt
lastmod: 2026-12-22
og_description: Como gerar imagem de código de barras e criar um PNG MacroPdf417 usando
  Aspose.BarCode para .NET. Siga este tutorial completo, passo a passo.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Como gerar imagem de código de barras com Aspose.BarCode – Guia C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Como gerar imagem de código de barras com Aspose.BarCode em C#
url: /pt/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como gerar imagem de código de barras com Aspose.BarCode em C#

Se você precisa **gerar imagem de código de barras** para um fluxo de trabalho de automação de documentos, este guia mostra os passos exatos. Você também aprenderá **como criar código de barras pdf417** que está em conformidade com a especificação MacroPdf417, tudo com um único programa C# autônomo.

Gerar uma imagem de código de barras é uma necessidade comum ao criar etiquetas de envio, sistemas de inventário ou documentos seguros. Ao final deste tutorial, você terá um aplicativo de console executável que gera um arquivo PNG contendo um símbolo MacroPdf417 totalmente configurado.

## Pré-requisitos

* .NET 6.0 SDK ou posterior instalado  
* Visual Studio 2022 (ou qualquer IDE que suporte .NET)  
* Uma licença ativa para **Aspose.BarCode for .NET** (uma avaliação gratuita funciona para desenvolvimento)

Adicione o pacote NuGet Aspose.BarCode ao seu projeto:

```bash
dotnet add package Aspose.BarCode
```

O pacote fornece a classe `BarcodeGenerator` usada ao longo deste tutorial.

## Visão geral do MacroPdf417

MacroPdf417 é uma extensão do código de barras PDF417 2‑D padrão. Ele permite dividir uma carga útil grande em vários símbolos de código de barras e, posteriormente, reagrupá-los. Os campos macro que você define—file ID, segment ID, total segment count, etc.—permitem que um scanner reconheça a relação entre os símbolos.

Aspose.BarCode expõe esses campos através do grupo de propriedades `Parameters.Barcode.Pdf417`, portanto você só precisa atribuir valores; a biblioteca cuida da codificação e do cálculo do checksum.

## Etapa 1: Como gerar imagem de código de barras – criar o gerador

O primeiro passo é criar uma instância de `BarcodeGenerator` para a simbologia **MacroPdf417** e fornecer o texto que você deseja codificar. O texto pode conter caracteres Unicode, que a biblioteca suporta nativamente.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Por que isso importa:** Instanciar o gerador com o `EncodeTypes` correto indica ao motor que os dados devem ser tratados como um símbolo MacroPdf417. A string Unicode demonstra que a biblioteca pode lidar com caracteres não‑ASCII sem etapas adicionais.

## Etapa 2: Como gerar imagem de código de barras – definir aparência básica

Um código de barras legível precisa de um tamanho de módulo e contagem de colunas adequados. A propriedade `XDimension` controla a largura de um único módulo (a menor barra ou espaço). Ajustar `Columns` influencia a forma geral e a capacidade de dados.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Dica profissional:** Um `XDimension` de 2 pontos funciona bem para PNGs exibidos na tela. Aumente o valor para saída de impressão em alta resolução.

## Etapa 3: Como criar código de barras pdf417 – definir campos específicos do MacroPdf417

MacroPdf417 requer vários campos auxiliares. Esses campos são opcionais em um PDF417 regular, mas obrigatórios para um símbolo habilitado para macro quando você pretende dividir os dados em vários códigos de barras.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Por que cada campo é importante:**  
> * `MacroPdf417FileID` identifica de forma única todo o conjunto de dados em todos os segmentos.  
> * `MacroPdf417SegmentID` informa ao decodificador qual parte da sequência este símbolo representa.  
> * `MacroPdf417SegmentsCount` permite que o scanner saiba quando coletou o conjunto completo.  
> * `MacroPdf417Checksum` adiciona capacidade de detecção de erros, especialmente útil para arquivos grandes.

Se você omitir algum desses campos, o código de barras gerado ainda será um PDF417 válido, mas não será reconhecido como um símbolo macro por leitores compatíveis.

## Etapa 4: Como gerar imagem de código de barras – salvar o arquivo PNG

Finalmente, grave o código de barras em um arquivo de imagem. Aspose.BarCode suporta PNG, JPEG, BMP, GIF e TIFF. PNG é sem perdas e ideal para processamento posterior.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

O arquivo resultante, **MacroPdf417.png**, contém um símbolo MacroPdf417 nítido e de alto contraste, pronto para impressão ou incorporação em PDFs.

## Exemplo completo e executável

Copie o código abaixo para um novo projeto de console (`dotnet new console`) e execute-o. O programa cria o PNG na pasta de saída do projeto.



## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como gerar uma imagem de código de barras PDF417 com Aspose.BarCode em .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Como gerar imagem de código de barras com MacroPdf417 em C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Como criar código de barras micro pdf417 e gerar PNG em C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}