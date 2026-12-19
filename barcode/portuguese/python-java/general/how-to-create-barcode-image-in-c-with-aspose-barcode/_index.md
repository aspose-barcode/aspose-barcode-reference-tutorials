---
category: general
date: 2026-12-19
description: Aprenda a criar imagem de código de barras em C# — gerar um código de
  barras, definir colunas, definir linhas e salvar arquivos PNG usando Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: pt
lastmod: 2026-12-19
og_description: Crie rapidamente uma imagem de código de barras em C#. Este tutorial
  mostra como gerar um código de barras, definir colunas, definir linhas e salvar
  arquivos PNG com Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Criar imagem de código de barras em C# – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Como criar imagem de código de barras em C# com Aspose.BarCode
url: /pt/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar imagem de código de barras em C# com Aspose.BarCode

Se você precisa **criar imagem de código de barras** em uma aplicação .NET, este guia mostra uma solução completa, pronta‑para‑executar. Você verá como **gerar um código de barras**, ajustar a contagem de colunas, mudar a contagem de linhas e salvar os resultados como arquivos PNG — tudo com a biblioteca Aspose.BarCode para C#.

Gerar códigos de barras é uma necessidade comum para sistemas de inventário, plataformas de bilhetagem e terminais de ponto de venda. Ao final deste tutorial você terá dois arquivos PNG (`DatabarCols4.png` e `DatabarRows3.png`) que ilustram como controlar o layout de um código de barras DataBar Expanded Stacked.

## Pré-requisitos

* .NET 6.0 SDK ou posterior (o código também funciona com .NET Framework 4.6+)
* Visual Studio 2022 ou qualquer IDE compatível com C#
* Uma referência NuGet ao **Aspose.BarCode** (a versão de avaliação gratuita funciona para desenvolvimento)

Você pode adicionar o pacote pela linha de comando:

```bash
dotnet add package Aspose.BarCode
```

> **Dica profissional:** Se você planeja gerar muitos códigos de barras em lote, reutilize uma única instância de `BarcodeGenerator` e altere apenas os parâmetros que diferem. Isso reduz alocações de memória.

## Etapa 1: Configurar a pasta de saída

Primeiro, decida onde os arquivos PNG serão gravados. O código abaixo cria o diretório se ele não existir.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Etapa 2: Criar um gerador de código de barras e gerar o código de barras base

A etapa **como gerar código de barras** usa `EncodeTypes.DatabarExpandedStacked`. Esse tipo suporta configuração de colunas e linhas, que modificaremos mais tarde.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Etapa 3: Como definir colunas – configurar 4 colunas

Um código de barras DataBar pode ser dividido em várias colunas. O padrão é 1 coluna, mas você pode alterá-lo com a propriedade `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Por que as colunas são importantes:** Mais colunas espalham os dados horizontalmente, o que pode ser útil quando o código de barras precisa caber em uma etiqueta larga ou quando dispositivos de leitura esperam um layout específico.

## Etapa 4: Como definir linhas – configurar 3 linhas

Depois de salvar a imagem ajustada por colunas, você pode mudar a contagem de linhas. A etapa **como definir linhas** demonstra isso.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Por que as linhas são importantes:** Adicionar linhas empilha o código de barras verticalmente, o que pode reduzir a largura total da imagem e melhorar a legibilidade em superfícies estreitas.

## Etapa 5: Código-fonte completo para copiar‑colar rapidamente

Abaixo está o programa completo e autônomo. Copie-o para um novo projeto de console (`dotnet new console`) e execute-o. Os dois arquivos PNG aparecerão na pasta `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Saída esperada

Executar o programa exibe mensagens no console semelhantes a:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Abra os dois arquivos PNG para ver a diferença visual:

* **DatabarCols4.png** – uma única linha dividida em quatro colunas horizontais.  
* **DatabarRows3.png** – os mesmos dados empilhados em três linhas verticais.

Ambas as imagens são **imagens de código de barras** válidas que podem ser escaneadas por qualquer leitor padrão de DataBar.

## Perguntas comuns & casos extremos

| Question | Answer |
|----------|--------|
| *Posso usar um tipo de código de barras diferente?* | Sim. Substitua `EncodeTypes.DatabarExpandedStacked` por qualquer tipo suportado (por exemplo, `EncodeTypes.Code128`). As configurações de coluna/linha se aplicam apenas às famílias DataBar. |
| *E se eu precisar de um formato de imagem diferente?* | Altere `BarCodeImageFormat.Png` para `Jpeg`, `Bmp` ou `Gif`. O método `Save` lida automaticamente com a conversão. |
| *Preciso descartar o gerador?* | `BarcodeGenerator` implementa `IDisposable`. Em um serviço de longa duração, envolva-o em um bloco `using` ou chame `Dispose()` quando terminar. |
| *Como definir o tamanho da imagem?* | Use `barcodeGenerator.Parameters.Image.Width` e `Height` antes de chamar `Save`. |
| *A versão de avaliação gratuita é suficiente para produção?* | A avaliação desativa a marca d'água e é adequada para desenvolvimento. Adquira uma licença para uso em produção. |

## Conclusão

Agora você sabe como **criar arquivos de imagem de código de barras** em C# usando Aspose.BarCode, como **gerar um código de barras**, como **definir colunas** e como **definir linhas**. O exemplo completo demonstra todo o fluxo de trabalho, desde a configuração do projeto até os arquivos PNG salvos.

Em seguida, você pode explorar:

* Adicionar cores personalizadas ao **código de barras** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Incorporar o código de barras em um PDF com Aspose.PDF
* Gerar múltiplos códigos de barras em um loop para rotulagem de inventário em massa

Boa codificação, e sinta-se à vontade para experimentar outras simbologias de códigos de barras e configurações de imagem!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como definir colunas e linhas de código de barras com C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Como gerar código de barras com tamanho personalizado e salvar imagem em C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Como criar imagem de código de barras com Aspose.Barcode em C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}