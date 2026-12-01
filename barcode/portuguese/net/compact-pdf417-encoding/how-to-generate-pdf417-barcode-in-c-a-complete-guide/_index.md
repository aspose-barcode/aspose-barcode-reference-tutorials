---
category: general
date: 2026-11-30
description: Aprenda a gerar código de barras PDF417 em C# e reduzir o tamanho do
  código de barras. Este tutorial passo a passo mostra como definir o tamanho do código
  de barras e salvar a imagem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: pt
lastmod: 2026-11-30
og_description: Gere código de barras PDF417 em C# rapidamente. Siga este guia para
  aprender como gerar a imagem do código de barras, reduzir o tamanho do código de
  barras e definir o tamanho do código de barras para resultados ideais.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Gerar código de barras PDF417 em C# – guia completo passo a passo
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Como gerar código de barras PDF417 em C# – um guia completo
url: /pt/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como gerar código de barras PDF417 em C# – um guia completo

Se você precisa **gerar código de barras PDF417** para um bilhete móvel, cartão de identidade ou etiqueta de inventário, este tutorial mostra exatamente como fazer isso. Você verá como gerar uma imagem de código de barras, reduzir seu tamanho e definir as dimensões exatas do código de barras com apenas algumas linhas de código C#.

Nas seções a seguir, você aprenderá como configurar o gerador de código de barras, ajustar as dimensões dos módulos, escolher a contagem de colunas, habilitar o modo compacto e, finalmente, salvar o resultado como um arquivo PNG. Nenhuma ferramenta externa é necessária — apenas a biblioteca Aspose.BarCode for .NET (ou qualquer API compatível) e um ambiente de desenvolvimento .NET.

---

## O que você precisará

* .NET 6.0 ou posterior (o código funciona com .NET Core e .NET Framework)
* Uma referência ao pacote NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Familiaridade básica com a sintaxe C# e Visual Studio (ou sua IDE preferida)

Esses pré-requisitos garantem que o código compile sem configuração adicional.

---

## Gerar código de barras PDF417 com C# (etapa principal)

O primeiro passo é criar uma instância de `BarcodeGenerator` e especificar o tipo `EncodeTypes.Pdf417`. Isso informa à biblioteca qual simbologia usar.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Por que isso importa*: Instanciar o gerador com `EncodeTypes.Pdf417` seleciona automaticamente as regras de codificação corretas para PDF417, que é um código de barras linear empilhado capaz de armazenar grandes quantidades de dados.

---

## Como definir o tamanho do código de barras – ajustando as dimensões do módulo

O tamanho visual de um código de barras é determinado pela **dimensão do módulo (X)**, que define a largura do menor elemento. Você pode controlá‑la em pixels:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Definir `XDimension.Pixels` como **2** produz um código de barras compacto, porém legível. Valores maiores aumentam a largura total, enquanto valores menores deixam o código de barras mais apertado. Ajuste esse valor para corresponder ao DPI da impressora ou à resolução da tela.

---

## Como gerar a imagem do código de barras – escolhendo colunas e formato

PDF417 permite especificar o número de colunas, o que influencia o equilíbrio entre altura e largura do código de barras. Menos colunas produzem um código de barras mais alto; mais colunas o tornam mais largo.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Depois de configurar as colunas, você pode gerar a imagem em qualquer formato suportado (PNG, JPEG, BMP, etc.). PNG é sem perdas e funciona bem na maioria dos cenários de UI.

---

## Como reduzir o tamanho do código de barras – habilitando o modo compacto

Quando você precisa de uma pegada menor, habilite o **modo compacto** truncando o código de barras. Isso remove preenchimento desnecessário e reduz o tamanho final da imagem sem comprometer a integridade dos dados.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Dica*: O modo compacto é especialmente útil para aplicativos móveis onde o espaço da tela é limitado.

---

## Salvando o código de barras gerado – etapa final

Por fim, escreva o código de barras em um arquivo. O método `Save` aceita um caminho de arquivo e um enum de formato de imagem.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Ao executar o programa, `CompactPdf417.png` conterá um código de barras PDF417 nítido que respeita as configurações de tamanho que você definiu.

---

## Exemplo completo e executável

Juntando todas as peças, obtém‑se um programa autônomo que você pode copiar, colar e executar:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Saída esperada**: O console imprime o caminho do arquivo, e a imagem PNG exibe um código de barras PDF417 compacto que codifica a string `"Åspóse.Barcóde©"`.

---

## Perguntas comuns e tratamento de casos extremos

| Pergunta | Resposta |
|----------|----------|
| *E se os dados contiverem mais caracteres do que um único símbolo PDF417 pode armazenar?* | PDF417 divide automaticamente os dados em várias linhas. Você pode aumentar `Columns` ou deixar a biblioteca lidar com o overflow de linhas. |
| *Posso mudar o nível de correção de erro?* | Sim. Use `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Níveis mais altos aumentam a redundância, mas também o tamanho. |
| *Como gerar um código de barras com fundo transparente?* | Defina `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` antes de chamar `Save`. |
| *Unicode é suportado?* | Absolutamente. O exemplo usa caracteres como `Å` e `©`. A biblioteca os codifica usando UTF‑8 internamente. |
| *E se eu precisar de JPEG em vez de PNG?* | Substitua `BarCodeImageFormat.Png` por `BarCodeImageFormat.Jpeg`. Ajuste a qualidade via `barcodeGenerator.Parameters.Image.JpegQuality`. |

---

## Melhores práticas e dicas de desempenho

* **Reutilize o gerador** se precisar criar muitos códigos de barras em um loop — altere apenas a propriedade `CodeText` em vez de recriar o objeto.
* **Cache os valores de XDimension** ao gerar códigos de barras para o mesmo DPI da impressora, evitando recalcular o tamanho.
* **Valide os dados de entrada** antes da codificação; PDF417 lança uma exceção para strings nulas ou vazias.
* **Libere os objetos** quando terminar (por exemplo, envolva o gerador em um bloco `using`) para liberar recursos nativos prontamente.

---

## Próximos passos

Agora que você sabe **como gerar a imagem do código de barras**, **como reduzir o tamanho do código de barras** e **como definir o tamanho do código de barras**, pode explorar tópicos relacionados:

* **Incorporar o código de barras em um PDF** – use Aspose.PDF para colocar o PNG diretamente em uma página do documento.
* **Escanear códigos de barras PDF417** – integre o `BarcodeReader` da Aspose.BarCode para decodificar a imagem que você acabou de criar.
* **Geração dinâmica de códigos de barras em ASP.NET Core** – retorne o PNG como resposta HTTP para renderização em tempo real.

---

## Conclusão

Agora você tem um método completo e pronto para produção para **gerar código de barras PDF417** em C#. Ao configurar as dimensões do módulo, a contagem de colunas e o modo compacto, você controla **como definir o tamanho do código de barras** e **como reduzir o tamanho do código de barras**, enquanto a chamada `Save` demonstra **como gerar a imagem do código de barras** no formato PNG. Experimente diferentes configurações, integre o código em seus próprios serviços e aproveite a geração confiável de códigos de barras sem ferramentas externas.

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como gerar código de barras PDF417 em C# e definir o tamanho do código de barras](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Como gerar código de barras PDF417 em C# – guia passo a passo](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Como gerar código de barras micro PDF417 em C# – guia passo a passo](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}