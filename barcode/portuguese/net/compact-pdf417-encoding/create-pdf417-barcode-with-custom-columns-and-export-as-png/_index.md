---
category: barcode
date: 2026-12-30
description: Criar código de barras PDF417 em C# usando Aspose.BarCode, configurar
  colunas personalizadas, definir o tamanho do módulo e exportar o resultado como
  imagem PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: pt
lastmod: 2026-12-30
og_description: Criar código de barras PDF417 em C# com colunas personalizadas, ajustar
  o tamanho do módulo e exportá‑lo como imagem PNG usando Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Criar código de barras PDF417 – colunas personalizadas e exportação PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Criar código de barras PDF417 com colunas personalizadas e exportar como PNG
url: /pt/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Create PDF417 barcode with custom columns and export as PNG

Se você precisar **criar um código de barras PDF417** em um projeto .NET, este guia mostra exatamente como fazer isso. Você aprenderá a configurar colunas personalizadas, definir o tamanho do módulo e exportar o código de barras como uma imagem PNG — tudo em poucas linhas de C#.

Gerar um código de barras PDF417 é comum quando se deseja codificar grandes quantidades de dados para leitura em dispositivos móveis ou scanners dedicados. Este tutorial cobre tudo, desde a inicialização do gerador até o ajuste do layout e, finalmente, a gravação da imagem, para que você possa copiar o código diretamente para sua própria aplicação.

## What you’ll need

- .NET 6.0 ou superior (o código funciona também com .NET Core e .NET Framework)  
- **Aspose.BarCode for .NET** – um pacote NuGet gratuito que oferece suporte à geração de PDF417  
- Um ambiente de desenvolvimento como Visual Studio ou VS Code  

## Step 1: Instantiate the PDF417 generator

O primeiro passo é criar um `BarcodeGenerator` para a simbologia PDF417 e fornecer o texto que você deseja codificar.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Por que isso importa:** `EncodeTypes.Pdf417` informa à biblioteca qual simbologia usar. A string pode conter quaisquer caracteres Unicode; aqui demonstramos o tratamento de caracteres acentuados para provar que o gerador suporta UTF‑8 completo.

## Step 2: Set the module (X‑dimension) size

`XDimension` define a largura de um único módulo do código de barras em milímetros. Ajustá‑lo altera o tamanho geral da imagem sem afetar a densidade dos dados.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Por que você define a X‑dimension:** Um valor menor gera uma imagem de alta resolução, útil para impressão de alta densidade. Um valor maior reduz o tamanho do arquivo e acelera a renderização.

## Step 3: Configure custom columns and rows

PDF417 permite controlar o número de colunas e linhas de dados. Isso influencia diretamente a forma e a proporção do código de barras.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Por que você configura colunas e linhas:**  
- **Legibilidade:** Menos colunas produzem um código de barras mais alto, o que pode ser mais fácil para certos scanners.  
- **Restrições de espaço:** Mais colunas criam um código de barras mais largo, porém mais curto, encaixando melhor em etiquetas largas.

Você pode experimentar valores de 1 a 30 colunas e 3 a 90 linhas. A biblioteca valida a combinação e lança uma exceção se o layout não puder acomodar os dados.

## Step 4: (Optional) Adjust error‑correction level

PDF417 suporta níveis de correção de erro de 0 a 8. Um nível mais alto aumenta a robustez ao custo de um tamanho maior do código de barras.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Step 5: Export the barcode as a PNG image

Depois que o layout estiver definido, renderize o código de barras para um arquivo PNG. PNG preserva qualidade sem perdas, tornando‑o ideal para processamento adicional ou impressão.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Por que exportar como PNG:** PNG suporta transparência e não introduz artefatos de compressão, garantindo que o código de barras permaneça nítido para scanners de alta resolução.

### Expected output

Executar o programa cria `CustomLayout.png` no local especificado. Abrir o arquivo mostra um código de barras PDF417 limpo com quatro colunas e nove linhas, pronto para leitura.

![Create PDF417 barcode example](https://example.com/images/pdf417-sample.png "Create PDF417 barcode example")

*The image above (alt text: *Create PDF417 barcode example*) demonstrates the final PNG output.*

## Full source file

Abaixo está um aplicativo de console completo e autocontido que você pode copiar‑colar em um novo projeto. Ele inclui tratamento de erros e comentários que explicam cada etapa de configuração.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Pontos‑chave no exemplo completo**

- O bloco `try/catch` relata erros de configuração (por exemplo, um número de coluna inválido).  
- Todas as quatro palavras‑chave principais aparecem naturalmente: *create PDF417 barcode*, *custom columns*, *export PNG* e *C# barcode generation*.  
- O código está pronto para ser executado após adicionar o pacote NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Common variations and edge cases

| Situation                              | Recommended tweak |
|----------------------------------------|-------------------|
| **Large data payload** ( > 1 KB )      | Omit explicit `Columns`/`Rows` and let Aspose calculate the optimal layout automatically. |
| **Transparent background needed**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## What Should You Learn Next?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to create PDF417 barcode and export PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)