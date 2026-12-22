---
category: barcode
date: 2026-12-22
description: Gere código de barras PDF417 em C# e aprenda como criar uma imagem PNG
  com layout personalizado — guia rápido para geração de códigos de barras.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: pt
lastmod: 2026-12-22
og_description: Gere código de barras PDF417 em C# e aprenda como criar uma imagem
  PNG com layout personalizado. Siga o exemplo completo para obter um arquivo de código
  de barras pronto para uso.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Gerar código de barras PDF417 e criar PNG de código de barras em C# – guia
  passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Gerar código de barras PDF417 e criar PNG de código de barras em C#
url: /pt/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Gerar código de barras PDF417 e criar PNG de código de barras em C#

Se você precisa **gerar código de barras PDF417** para um cartão de embarque, ingresso ou etiqueta de inventário, este guia mostra exatamente como fazer isso em C#. Nas primeiras linhas você verá um exemplo completo e executável que cria um código de barras PDF417 e o salva como uma imagem PNG. Você também aprenderá **como criar PDF417** com um layout personalizado para que o código de barras se ajuste ao tamanho exato que você requer.

Este tutorial cobre tudo o que você precisa:

* O pacote NuGet necessário e os namespaces.  
* Código passo a passo que inicializa o gerador, configura colunas, linhas e correção de erros, e grava o arquivo PNG.  
* Dicas para lidar com strings de dados grandes, ajustar a resolução da imagem e incorporar o código de barras em um documento PDF.

Nenhuma experiência prévia com bibliotecas de códigos de barras é necessária — apenas um ambiente básico de desenvolvimento .NET.

## Pré-requisitos

* .NET 6.0 SDK ou posterior (o código também funciona com .NET Core 3.1+).  
* Visual Studio 2022, VS Code ou qualquer IDE compatível com C#.  
* O pacote NuGet **Aspose.BarCode for .NET** (ou qualquer biblioteca que exponha um `BarcodeGenerator` com `EncodeTypes.Pdf417`). Instale-o com:

```bash
dotnet add package Aspose.BarCode
```

## Etapa 1: Inicializar o gerador de código de barras PDF417

A primeira linha cria uma instância de `BarcodeGenerator`, indica à biblioteca para usar a simbologia PDF417 e fornece os dados que você deseja codificar.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Por que isso importa** – `EncodeTypes.Pdf417` seleciona o padrão 2‑D PDF417, que pode armazenar até 1 800 caracteres. O construtor também valida o comprimento dos dados, de modo que você receba uma exceção imediatamente se a string for muito longa.

## Etapa 2: Configurar um layout personalizado (colunas, linhas e correção de erro)

PDF417 permite controlar o número de colunas e linhas, o que influencia diretamente a largura e a altura do código de barras. Ajustar esses valores ajuda a encaixar o código de barras em um tamanho de etiqueta pré‑definido.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Por que você pode mudar essas configurações**  

* **Columns** afetam o tamanho horizontal; menos colunas tornam o código de barras mais estreito.  
* **Rows** afetam o tamanho vertical; mais linhas aumentam a altura, mas melhoram a legibilidade em scanners de baixa resolução.  
* **ErrorLevel** adiciona dados redundantes, útil quando o código de barras pode ser danificado ou impresso em mídia de baixa qualidade.

## Etapa 3: Salvar o código de barras como imagem PNG

PNG é sem perdas, tornando‑o ideal para impressão e exibição em tela. O método `Save` grava a imagem gerada no disco.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**O que você verá** – Um arquivo chamado `CustomPdf417.png` aparece na pasta do seu projeto. Ao abri‑lo, você verá um código de barras PDF417 limpo que codifica a URL que você forneceu.

## Exemplo completo e executável

Crie um novo projeto de console (`dotnet new console`), substitua o `Program.cs` gerado pelo código abaixo e execute-o. O programa cria o arquivo PNG na mesma pasta do executável.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Saída esperada no console**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Abra o arquivo PNG com qualquer visualizador de imagens para verificar se o código de barras foi gerado corretamente.

## Manipulando strings de dados grandes

PDF417 pode codificar até 1 800 caracteres, mas as configurações padrão de colunas/linhas podem não ser suficientes para strings muito longas. Se você receber um `ArgumentException` sobre linhas insuficientes, deixe a biblioteca calcular o tamanho ideal:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Definir `AutoSize` como `true` permite que o Aspose escolha automaticamente a combinação de colunas/linhas que se ajusta aos dados, eliminando a necessidade de ajustes manuais.

## Incorporando o código de barras em um PDF (opcional)

Se você precisar do código de barras dentro de um relatório PDF, pode salvá‑lo em um `MemoryStream` e adicioná‑lo a um documento Aspose.PDF sem gravar um arquivo intermediário:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Essa abordagem mantém tudo na memória, o que é mais rápido para serviços web que geram PDFs sob demanda.

## Armadilhas comuns e como evitá‑las

| Problema                              | Causa                                   | Solução |
|---------------------------------------|----------------------------------------|---------|
| Código de barras aparece borrado ao imprimir | PNG salvo com DPI baixo                | Defina `generator.Parameters.ImageResolution = 300;` antes de `Save`. |
| Scanner não consegue ler o código de barras | Correção de erro insuficiente          | Aumente `ErrorLevel` (0‑8). |
| Exceção “File‑not‑found”               | Caminho de saída inválido               | Use `Path.Combine(Directory.GetCurrentDirectory(), ...)` ou forneça um caminho absoluto. |
| Dados truncados                        | Dados excedem 1 800 caracteres          | Divida os dados em vários códigos de barras ou troque para uma simbologia de maior capacidade (ex.: QR). |

## Dica profissional: Adicionar texto legível por humanos

Se você quiser que o valor codificado apareça abaixo do código de barras, habilite a legenda:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

O texto será renderizado automaticamente ao salvar a imagem.

## Conclusão

Agora você sabe como **gerar código de barras PDF417** em C# e **criar arquivos PNG de código de barras** com um layout personalizado. O exemplo completo cobre inicialização, configuração de layout, ajuste de correção de erro, resolução de imagem e gravação de arquivo. Seções opcionais

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to Generate PDF417 Barcode with Aspose – Complete Guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to generate PDF417 barcode in C# – compact example](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}