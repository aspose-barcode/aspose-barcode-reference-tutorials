---
category: general
date: 2026-11-30
description: Aprenda como criar um código de barras micro PDF417 em C# e gerar a imagem
  do código de barras em C# com um exemplo completo e executável.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: pt
lastmod: 2026-11-30
og_description: Crie código de barras micro PDF417 em C# e gere a imagem do código
  de barras em C# com este tutorial completo, que inclui o código-fonte completo e
  dicas de boas práticas.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Crie código de barras micro PDF417 em C# – guia passo a passo
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Como criar um código de barras micro PDF417 em C# e gerar uma imagem de código
  de barras
url: /pt/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar código de barras micro PDF417 em C# e gerar uma imagem de código de barras

Se você precisa **criar código de barras micro PDF417** em uma aplicação .NET, este guia mostra exatamente como fazer isso e como **criar imagem de código de barras C#** que podem ser usadas em relatórios, etiquetas ou aplicativos móveis. Você verá um exemplo completo, pronto‑para‑executar, entenderá por que cada configuração importa e aprenderá a adaptar o código para diferentes requisitos.

O tutorial aborda:

* Configuração da biblioteca geradora de códigos de barras  
* Configuração da X‑dimension e contagem de colunas para um símbolo Micro PDF417  
* Salvamento do resultado como arquivo PNG  
* Dicas para lidar com caracteres Unicode e dimensionamento da imagem  

Nenhuma documentação externa é necessária — basta copiar o código, executá‑lo e você terá uma imagem de código de barras no disco.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 ou superior (o código também funciona com .NET Framework 4.7+)  
* Uma referência a uma biblioteca de geração de códigos de barras que suporte Micro PDF417, como **Aspose.BarCode for .NET** ou **GroupDocs.Barcode**. O exemplo usa o namespace Aspose, mas as chamadas de API são semelhantes em outras bibliotecas.  
* Uma IDE ou editor com o qual você se sinta confortável (Visual Studio, Rider ou VS Code)

## Etapa 1: Instalar a biblioteca de códigos de barras

Adicione o pacote NuGet ao seu projeto:

```bash
dotnet add package Aspose.BarCode
```

O pacote fornece a classe `BarcodeGenerator`, a enumeração `EncodeTypes` e o enum `BarCodeImageFormat` usados posteriormente.

## Etapa 2: Inicializar o gerador e escolher o formato Micro PDF417

Criar um **código de barras Micro PDF417** começa com o construtor `BarcodeGenerator`. Você passa o valor da enumeração `EncodeTypes.MicroPdf417` e o texto que deseja codificar.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Por que isso importa*: `EncodeTypes.MicroPdf417` indica à biblioteca que ela deve produzir a versão compacta do PDF417, ideal para etiquetas pequenas ou telas móveis. A string de dados pode conter caracteres Unicode; o gerador seleciona automaticamente o modo de codificação apropriado.

## Etapa 3: Definir a X‑dimension (largura do módulo) em pixels

A X‑dimension controla quão largo cada módulo do código de barras aparece. Um valor de 2 pixels produz uma imagem clara e legível, mantendo o tamanho geral pequeno.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Dica**: Se precisar de um código de barras maior para impressão em cartaz, aumente esse valor para 4 ou 5 pixels. Reduzir abaixo de 1 pixel pode tornar o código de barras ilegível na maioria dos scanners.

## Etapa 4: Escolher o número de colunas

Micro PDF417 permite especificar quantas colunas o símbolo deve ter. Quatro colunas equilibram legibilidade e compacidade para a maioria dos casos de uso.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Caso extremo**: Ao codificar strings muito longas, a biblioteca pode aumentar automaticamente a contagem de colunas. Você pode sobrescrever esse comportamento definindo também `Rows` se precisar de um layout fixo.

## Etapa 5: Salvar o código de barras como imagem PNG

Por fim, grave o código de barras em um arquivo. PNG preserva as bordas nítidas necessárias para a leitura confiável.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Depois de executar o programa, você encontrará `MicroPdf417.png` na sua área de trabalho. Abrir o arquivo exibirá um símbolo Micro PDF417 limpo que codifica o texto Unicode original.

## Exemplo completo, executável

Juntando todas as peças, aqui está o arquivo‑fonte completo que você pode copiar para um novo projeto de console:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Saída esperada

Executar o programa imprime uma linha de confirmação:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Abrir o PNG exibe um código de barras Micro PDF417 compacto que codifica a string `Åspóse.Barcóde©`.

## Perguntas comuns e como lidar com elas

| Pergunta | Resposta |
|----------|----------|
| **Posso gerar outros formatos de imagem?** | Sim. Substitua `BarCodeImageFormat.Png` por `Jpeg`, `Bmp` ou `Gif` conforme suas necessidades posteriores. |
| **E se o código de barras ficar muito pequeno em telas de alta DPI?** | Aumente `XDimension.Pixels` ou defina `generator.Parameters.Barcode.YDimension.Pixels` para controlar o dimensionamento vertical. |
| **Preciso definir a correção de erro manualmente?** | Micro PDF417 usa correção de erro incorporada; a biblioteca escolhe automaticamente o nível ideal com base no comprimento dos seus dados. |
| **Como incorporar o PNG em um relatório PDF?** | Use uma biblioteca PDF (por exemplo, iText7) para adicionar o fluxo de imagem retornado por `generator.GenerateBarCodeImage()` em vez de salvar no disco primeiro. |
| **O texto Unicode é seguro para todos os scanners?** | A maioria dos scanners modernos suporta UTF‑8 em PDF417. Se encontrar problemas de compatibilidade, substitua caracteres especiais por equivalentes ASCII antes da codificação. |

## Dica profissional: reutilizar o gerador para processamento em lote

Se precisar criar muitos códigos de barras (por exemplo, para um catálogo de produtos), instancie o `BarcodeGenerator` uma única vez, modifique `generator.CodeText` para cada item e chame `Save` repetidamente. Isso evita a sobrecarga de recriar o objeto e acelera trabalhos em lote.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Conclusão

Agora você sabe como **criar código de barras micro PDF417** em C# e **criar imagem de código de barras C#** pronta para impressão, incorporação ou distribuição digital. O exemplo demonstra as etapas essenciais — inicializar o gerador, configurar X‑dimension e colunas e salvar uma imagem PNG — além de abordar variações comuns, como diferentes formatos de imagem, dimensionamento e processamento em lote.

### O que explorar a seguir

* **Escaneie o código de barras** com um SDK móvel (por exemplo, ZXing.Net) para verificar a legibilidade.  
* **Gere outros símbolos 2‑D** como QR Code ou Data Matrix usando a mesma classe `BarcodeGenerator`.  
* **Personalize cores** definindo `generator.Parameters.Barcode.ForeColor` e `BackColor`.  
* **Integre com ASP.NET Core** para servir imagens de códigos de barras sob demanda via um endpoint de API.

Sinta‑se à vontade para experimentar as configurações, substituir o texto de exemplo e incorporar o código em seus próprios projetos. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como criar código de barras micro PDF417 e convertê-lo para PNG em C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Criar PNG de código de barras em C# – guia completo para GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Como criar código de barras micro PDF417 em C# – guia passo a passo](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}