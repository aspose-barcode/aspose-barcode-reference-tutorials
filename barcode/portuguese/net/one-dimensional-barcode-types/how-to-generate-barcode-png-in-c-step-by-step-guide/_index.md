---
category: general
date: 2026-12-30
description: Aprenda a gerar PNG de código de barras em C# com Aspose.BarCode. Este
  tutorial mostra como criar imagem de código de barras em C# de forma rápida e confiável.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate barcode png
- create barcode image c#
- Aspose.BarCode C#
- MicroPdf417 barcode
- PNG barcode export
language: pt
lastmod: 2026-12-30
og_description: Gere um PNG de código de barras em C# usando Aspose.BarCode. Siga
  este guia completo para criar uma imagem de código de barras em C# em minutos.
og_image_alt: Example of generate barcode PNG using C# code
og_title: Gerar código de barras PNG em C# – guia completo passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  headline: How to generate barcode PNG in C# – step‑by‑step guide
  type: TechArticle
- description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  name: How to generate barcode PNG in C# – step‑by‑step guide
  steps:
  - name: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
    text: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
  - name: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
    text: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
  - name: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
    text: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
  - name: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
    text: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
  type: HowTo
tags:
- barcode
- C#
- PNG
- Aspose
title: Como gerar PNG de código de barras em C# – guia passo a passo
url: /pt/net/one-dimensional-barcode-types/how-to-generate-barcode-png-in-c-step-by-step-guide/
---

# Como gerar barcode PNG em C# – guia passo a passo

Se você precisa **gerar barcode PNG** a partir de código C#, este guia mostra uma solução completa. Seja construindo um sistema de etiquetas de envio ou um scanner de inventário, você aprenderá como **criar barcode image C#** projetos que produzem saída PNG nítida com apenas algumas linhas de código.

Neste tutorial você vai:

* Instalar o pacote NuGet necessário.  
* Inicializar um `BarcodeGenerator` para o formato MicroPdf417.  
* Ajustar tamanho, contagem de colunas e outros parâmetros.  
* Salvar o resultado como um arquivo PNG.  
* Verificar a saída e lidar com casos de borda comuns.

As etapas funcionam com .NET 6+ e a biblioteca gratuita Aspose.BarCode for .NET, mas os conceitos se aplicam a qualquer SDK de geração de barcode que suporte exportação PNG.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* Visual Studio 2022 (ou qualquer IDE que suporte .NET 6+).  
* .NET 6 SDK instalado.  
* Acesso à internet para baixar o pacote NuGet Aspose.BarCode.  
* Permissão de escrita na pasta onde você pretende salvar o arquivo PNG.

Nenhum arquivo de configuração adicional é necessário—tudo é definido programaticamente.

## Etapa 1: Adicionar o pacote NuGet Aspose.BarCode

A primeira etapa para **gerar barcode PNG** é referenciar uma biblioteca que possa renderizar barcodes. Aspose.BarCode é uma opção madura e totalmente funcional.

```bash
dotnet add package Aspose.BarCode
```

O comando adiciona a versão estável mais recente (atualmente 23.12) ao seu arquivo de projeto. Após a restauração ser concluída, você pode acessar o namespace `Aspose.BarCode` nos seus arquivos fonte C#.

> **Dica profissional:** Se preferir uma alternativa sem custos comerciais, procure por `ZXing.Net` ou `BarcodeLib`. A API difere, mas o fluxo geral (inicializar → configurar → salvar) permanece o mesmo.

## Etapa 2: Inicializar o gerador para um barcode MicroPdf417

Agora você pode criar uma instância de `BarcodeGenerator` que **criará barcode image C#** para você. O exemplo abaixo usa o texto `"Åspóse.Barcóde©"` para demonstrar o tratamento de Unicode.

```csharp
using Aspose.BarCode.Generation;

// Step 2: Initialize the generator for a MicroPdf417 barcode with the desired text
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.MicroPdf417,
    "Åspóse.Barcóde©");
```

*Por que isso importa:* O enum `EncodeTypes.MicroPdf417` indica à biblioteca que deve usar a variante compacta do PDF417, ideal para etiquetas pequenas. O construtor também aceita os dados que você deseja codificar, tratando UTF‑8 automaticamente.

## Etapa 3: Definir a dimensão X (largura do módulo)

A dimensão X controla a largura de um único módulo de barcode (a barra mais estreita). Um valor de 2 pixels gera uma imagem legível sem tamanho de arquivo excessivo.

```csharp
// Step 3: Set the X‑dimension (module width) to 2 pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Aumentar a contagem de pixels torna o barcode maior e mais fácil de escanear em telas de baixa resolução, enquanto diminuí‑la economiza espaço. Experimente valores entre 1 e 4 para combinar com o DPI da sua impressora.

## Etapa 4: Escolher o número de colunas para o layout PDF417

MicroPdf417 pode ser renderizado em 1‑4 colunas. Mais colunas produzem um barcode mais quadrado, que pode se encaixar melhor em uma etiqueta quadrada.

```csharp
// Step 4: Choose the number of columns (1‑4) for the PDF417 layout
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 4;
```

Se precisar de um barcode mais alto, diminua a contagem de colunas. A biblioteca equilibra automaticamente as linhas para acomodar os dados codificados.

## Gerar barcode PNG com Aspose.BarCode

A etapa final é exportar o barcode para um arquivo PNG. PNG preserva bordas nítidas e suporta transparência, tornando‑o o formato preferido para web e impressão.

```csharp
using System.IO;

// Define output directory and file name
string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
Directory.CreateDirectory(outputDir);               // Ensure the folder exists
string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

// Step 5: Save the generated barcode as a PNG image
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to: {outputPath}");
```

O enum `BarCodeImageFormat.Png` garante compressão sem perdas, essencial para escaneamento confiável.

### Saída esperada

Após executar o programa, você deverá ver um arquivo chamado `MicroPdf417.png` que se parece com o placeholder abaixo:

![Generate barcode PNG example](placeholder.png){alt="Exemplo de geração de barcode PNG usando código C#"}

Abra o arquivo em qualquer visualizador de imagens para confirmar que o barcode está nítido e que o texto codificado corresponde a `"Åspóse.Barcóde©"`.

## Etapa 6: Verificar o barcode programaticamente (opcional)

Se quiser confirmar automaticamente que o PNG salvo pode ser decodificado, você pode usar o `BarcodeReader` da mesma biblioteca:

```csharp
using Aspose.BarCode.BarCodeRecognition;

// Load the saved PNG and attempt to decode
using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
if (reader.Read())
{
    Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
}
else
{
    Console.WriteLine("Failed to decode the barcode.");
}
```

Executar este trecho deve imprimir o texto original, provando que o processo de **gerar barcode PNG** foi bem‑sucedido de ponta a ponta.

## Lidando com casos de borda comuns

| Situação                               | O que observar                                              | Correção recomendada |
|----------------------------------------|------------------------------------------------------------|----------------------|
| Caracteres Unicode estão corrompidos   | A entrada contém caracteres fora do BMP (por exemplo, emojis). | Certifique‑se de que o arquivo fonte está salvo como UTF‑8 e defina `barcodeGenerator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8;`. |
| Arquivo PNG está vazio ou corrompido   | A pasta de destino não existe ou você não tem permissão de gravação. | Chame `Directory.CreateDirectory(Path.GetDirectoryName(outputPath));` antes de `Save`. |
| Barcode é pequeno demais para escanear | Dimensão X definida como 1 pixel em uma impressora de baixa resolução. | Aumente `XDimension.Pixels` para 3 ou 4, ou troque para um formato de alta resolução como TIFF. |
| Muitas colunas causam “Data exceeds capacity” | Você selecionou 4 colunas para uma string de dados muito longa. | Reduza a contagem de colunas ou divida os dados em vários barcodes. |

Ao antecipar esses cenários, você pode tornar sua solução **create barcode image C#** robusta em ambientes de produção.

## Dicas profissionais para uma implementação pronta para produção

1. **Cache o gerador** – Se você gerar muitos barcodes com as mesmas configurações, reutilize uma única instância de `BarcodeGenerator` para reduzir a alocação de memória.  
2. **Use I/O assíncrono** – Substitua `Save` por `SaveAsync` (disponível em versões mais recentes) para evitar bloquear threads de UI em aplicativos desktop ou web.  
3. **Comprimir PNG ainda mais** – Passe um objeto `PngOptions` com `CompressionLevel = 9` para arquivos menores sem perda visual.  
4. **Validar o comprimento da entrada** – MicroPdf417 suporta até 1.500 caracteres. Corte ou divida strings mais longas antes da codificação.

## Exemplo completo funcionando

Abaixo está um aplicativo console autocontido que reúne todas as etapas. Copie o código para um novo `.csproj` e execute‑o; ele gerará `MicroPdf417.png` na pasta `Barcodes` do seu projeto.

```csharp
using System;
using System.IO;
using System.Text;
using Aspose.BarCode.Generation;
using Aspose.BarCode.BarCodeRecognition;

class Program
{
    static void Main()
    {
        // 1️⃣ Define output path and ensure the directory exists
        string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
        Directory.CreateDirectory(outputDir);
        string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

        // 2️⃣ Initialize generator with Unicode text
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
        generator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8; // guarantee proper encoding

        // 3️⃣ Configure size and layout
        generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
        generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

        // 4️⃣ Save as PNG
        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to: {outputPath}");

        // 5️⃣ Optional verification
        using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
        if (reader.Read())
        {
            Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
        }
        else
        {
            Console.WriteLine("Failed to decode the generated barcode.");
        }
    }
}
```

Executar o programa produz o arquivo PNG e imprime o texto decodificado, confirmando que o fluxo de **gerar barcode PNG** funciona perfeitamente.

## Conclusão

Agora você sabe como **gerar barcode PNG** em C# e como **criar barcode image C#** soluções que são confiáveis, configuráveis e prontas para produção. Ao instalar o Aspose.BarCode, inicializar o gerador, ajustar dimensões, selecionar o layout de colunas e salvar como PNG, você obtém um barcode de alta qualidade com código mínimo.

**Próximos passos que você pode explorar**

* Criar barcode image C# para outras simbologias como QR, Code128 ou DataMatrix.  
* Integrar a geração de PNG em um ASP.NET

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como criar barcode micro pdf417 e gerar PNG em C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)
- [Gerar barcode PDF417 como PNG em C# – guia passo a passo](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Criar barcode image e salvar formato PNG em C# com Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)