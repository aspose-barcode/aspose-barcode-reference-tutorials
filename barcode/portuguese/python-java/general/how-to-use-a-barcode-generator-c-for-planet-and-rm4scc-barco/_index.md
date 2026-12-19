---
category: general
date: 2026-12-19
description: Aprenda como definir a altura do código de barras com um gerador de códigos
  de barras em C# e gerar imagens de códigos de barras Planet. Guia completo passo
  a passo com código completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: pt
lastmod: 2026-12-19
og_description: O gerador de código de barras C# permite gerar imagens de código de
  barras Planet e controlar a altura das barras. Siga este guia para definir alturas
  exatas e salvar arquivos PNG.
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: Gerador de códigos de barras C# – criar códigos de barras Planet e RM4SCC
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: Como usar um gerador de código de barras C# para códigos de barras Planet e
  RM4SCC
url: /pt/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como usar um barcode generator C# para códigos Planet e RM4SCC

Se você precisa de um **barcode generator C#** que permite gerar imagens de código de barras Planet e controlar a altura exata das barras, este tutorial mostra exatamente como fazer. Você verá tanto técnicas de dimensionamento automático quanto de altura fixa, além do raciocínio por trás de cada configuração.

Um barcode generator C# é útil para aplicações postais, sistemas de inventário e qualquer cenário em que você precise incorporar dados legíveis por máquina em um documento. Ao final deste guia você poderá:

* Gerar códigos de barras Planet e RM4SCC programaticamente.  
* Escolher entre cálculo automático de altura e uma altura personalizada de 100 px.  
* Salvar os resultados como arquivos PNG prontos para impressão ou uso na web.

Nenhuma documentação externa é necessária — tudo o que você precisa está incluído nos trechos de código abaixo.

## Pré-requisitos

* .NET 6.0 ou superior (o exemplo também funciona com .NET Framework 4.7+).  
* Visual Studio 2022 ou qualquer IDE C# de sua preferência.  
* O pacote NuGet **Aspose.BarCode for .NET** (a biblioteca de barcode generator C# mais amplamente usada).  

```bash
dotnet add package Aspose.BarCode
```

> **Dica profissional:** Use a versão estável mais recente do Aspose.BarCode para se beneficiar de correções de bugs e novas simbologias de código de barras.

## Etapa 1: Configurar o projeto e importar namespaces

Crie um novo aplicativo console e adicione as diretivas `using` necessárias. Esta etapa estabelece o ambiente para o **barcode generator C#**.

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

O namespace `Aspose.BarCode.Generation` contém a classe `BarcodeGenerator`, o núcleo da API do **barcode generator C#**.

## Etapa 2: Gerar um código de barras Planet com altura automática

Quando você não especifica uma altura, a biblioteca calcula um tamanho ideal com base na dimensão X. Esta é a maneira mais rápida de **gerar planet barcode** imagens.

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**Por que funciona:** A propriedade `BarHeight` permanece com seu valor padrão (`-1`), o que indica ao motor que calcule a altura que melhor se adapta à simbologia escolhida e à dimensão X.

## Etapa 3: Gerar um código de barras RM4SCC com altura automática

RM4SCC é o código de barras postal finlandês. A mesma abordagem de altura automática se aplica.

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

Agora você tem dois arquivos PNG nos quais a biblioteca escolheu a melhor altura de barra para cada simbologia.

## Etapa 4: Como definir a altura do código de barras – 100 px fixos para Planet

Se você precisa de um layout visual preciso, deve responder **como definir a altura do código de barras**. A propriedade `BarHeight.Pixels` permite travar a altura.

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

Definir `BarHeight.Pixels` substitui o cálculo automático, garantindo que as barras renderizadas tenham exatamente 100 px de altura, independentemente da dimensão X.

## Etapa 5: Como definir a altura do código de barras – 100 px fixos para RM4SCC

A mesma propriedade funciona para RM4SCC. Isso demonstra que **como definir a altura do código de barras** é consistente entre as simbologias.

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### Saída esperada

| Nome do arquivo | Descrição |
|-----------------|-----------|
| `PlanetAutoHeight.png` | Código de barras Planet com altura calculada automaticamente. |
| `RM4SCCAutoHeight.png` | Código de barras RM4SCC com altura automática. |
| `PlanetHeight100.png` | Código de barras Planet forçado a altura de barra de 100 px. |
| `RM4SCCHeight100.png` | Código de barras RM4SCC forçado a altura de barra de 100 px. |

Abra qualquer um dos arquivos PNG em um visualizador de imagens; você verá que as imagens de altura fixa têm barras mais altas, enquanto as versões automáticas mantêm as proporções padrão.

## Etapa 6: Variações comuns e casos de borda

### Alterando DPI para impressão de alta resolução
Se sua saída final for um PDF pronto para impressão, aumente a resolução da imagem antes de salvar:

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### Usando outros formatos de imagem
O enum `BarCodeImageFormat` suporta `Jpeg`, `Bmp`, `Gif` e `Tiff`. Escolha o formato que corresponde ao seu fluxo de trabalho posterior.

### Tratamento de entrada inválida
O gerador lança `ArgumentException` quando a string de dados não atende aos requisitos da simbologia. Envolva as chamadas em `try / catch` para fornecer mensagens de erro amigáveis.

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## Etapa 7: Dicas avançadas para uma implementação robusta de barcode generator C#

- **Dimensão X consistente:** Mantenha o valor `XDimension.Pixels` o mesmo em todos os códigos de barras em um único documento para evitar tremores visuais.  
- **Personalização de cor:** Use `ForegroundColor` e `BackgroundColor` se precisar de barras que não sejam pretas.  
- **Geração em lote:** Percorra uma coleção de strings de dados para criar um lote de arquivos PNG — ideal para etiquetas de correspondência.

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## Conclusão

Agora você tem um exemplo completo de **barcode generator C#** que mostra tanto como **gerar planet barcode** imagens quanto **como definir a altura do código de barras** para controle preciso do layout. Ajustando `BarHeight.Pixels` você pode alternar entre dimensionamento automático e uma altura fixa de 100 px para qualquer simbologia suportada.

Em seguida, explore outros recursos do Aspose.BarCode, como:

* Adicionar texto legível por humanos abaixo do código de barras.  
* Exportar diretamente para PDF para etiquetas de envio imprimíveis.  
* Usar o enum `EncodeTypes` para gerar QR codes, Code‑128, DataMatrix e mais.

Experimente diferentes dimensões X, cores e formatos de saída para adaptar o **barcode generator C#** aos requisitos exatos do seu projeto. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como definir largura e gerar um código de barras Planet em C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Exemplo de barcode generator em C# – definir largura e altura](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [Como salvar imagens de código de barras com Barcode Generator C# – guia passo a passo](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}