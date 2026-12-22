---
category: general
date: 2026-12-22
description: Aprenda a gerar códigos de barras em Python usando a simbologia Planet.
  Este guia passo a passo também mostra como criar códigos de barras Planet com barras
  vazias.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: pt
lastmod: 2026-12-22
og_description: Como gerar código de barras em Python usando a simbologia Planet.
  Siga este guia para criar um código de barras Planet com dimensões personalizadas
  e barras vazias.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Como gerar código de barras com um código de barras Planet em Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Como gerar código de barras com um código de barras Planet em Python
url: /pt/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como gerar código de barras com um código Planet em Python

Se você precisa saber **como gerar código de barras** em Python, este guia o conduz por todo o processo. Também mostraremos como **criar código Planet** com dimensões personalizáveis e barras vazias, e então salvar o resultado como uma imagem PNG.

Gerar códigos de barras programaticamente elimina a etapa manual de usar um editor gráfico e garante que cada leitura seja consistente. Ao final deste tutorial você será capaz de:

* Instalar a biblioteca necessária.
* Inicializar um gerador de código Planet com seus próprios dados.
* Ajustar a X‑dimension para maior detalhe.
* Renderizar o código de barras com barras vazias (não preenchidas).
* Salvar a imagem no disco e verificar o resultado.

O exemplo usa a biblioteca **Aspose.BarCode for Python via .NET**, que suporta mais de 150 simbologias de código de barras, incluindo o formato Planet, raramente usado.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

| Requisito | Motivo |
|-------------|--------|
| Python 3.9 or newer | A biblioteca tem como alvo .NET 6+, que é exposto ao Python através do `pythonnet`. |
| `pip` (Python package manager) | Para instalar o pacote Aspose.BarCode. |
| A writeable directory for the output image | O script salva um arquivo PNG neste local. |

### Instalar o pacote Aspose.BarCode

```bash
pip install aspose-barcode
```

Se você encontrar um `ImportError` sobre a falta do runtime .NET, instale o SDK .NET 6 mais recente no site da Microsoft e certifique‑se de que `dotnet` está no seu PATH.

## Como gerar código de barras – exemplo completo em Python

O script a seguir é um exemplo autocontido e executável que **cria um código Planet**, configura barras vazias e grava a imagem como `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Por que cada etapa importa**

1. **Criando o gerador** – A classe `BarcodeGenerator` é o ponto de entrada para qualquer tipo de código de barras. Ao passar `EncodeTypes.PLANET` você indica à biblioteca que use a simbologia Planet, que é ideal para serviços postais em alguns países.
2. **Definindo a X‑dimension** – A propriedade `x_dimension.pixels` controla a largura de um único módulo. Um valor de `4` produz um código de barras de alta resolução que permanece legível, ao mesmo tempo que oferece mais detalhes visuais.
3. **Renderização de barras vazias** – Definir `filled_bars` como `False` indica ao renderizador que desenhe apenas os contornos das barras. Isso é útil quando você precisa de uma aparência “vazia” para branding ou restrições de design.
4. **Salvando como PNG** – `BarCodeImageFormat.PNG` produz uma imagem sem perdas, preservando as bordas nítidas necessárias para uma leitura confiável.

### Saída esperada

Executar o script cria um arquivo semelhante ao mostrado abaixo (a imagem é um placeholder para fins de ilustração).

![Código Planet com barras vazias gerado por Python](/images/planet-empty-bars.png){: .align-center alt="Código Python gerando um código Planet salvo como PNG"}

Abra `output/PlanetEmptyBars.png` em qualquer visualizador de imagens; você deverá ver um padrão retangular de barras não preenchidas representando a sequência numérica `123456`. Ler a imagem com um leitor de código de barras que suporte Planet retornará os dados originais.

## Etapas para criar código Planet com opções personalizadas

Se você precisar ajustar ainda mais o código de barras, a API Aspose.BarCode oferece muitos parâmetros adicionais. Abaixo estão variações comuns que você pode encontrar ao **criar códigos Planet**.

### Ajustando o tamanho da imagem e a cor de fundo

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Alterando a cor de primeiro plano

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exportando para outros formatos

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Lidando com dados não numéricos

Códigos Planet aceitam apenas até seis caracteres numéricos. Tentar codificar `"ABC123"` gera uma `ArgumentException`. Valide sua entrada antes de chamar `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Armadilhas comuns e dicas profissionais

| Armadilha | Como evitar |
|---------|-----------------|
| **Runtime .NET ausente** | Instale o SDK .NET 6 mais recente e verifique se `dotnet --info` executa sem erro. |
| **Comprimento de dados incorreto** | Códigos Planet aceitam no máximo seis dígitos; tronque ou preencha a string conforme necessário. |
| **Erros de permissão de arquivo** | Certifique‑se de que o diretório onde você grava exista e que você tenha permissão de escrita. Use `os.makedirs(..., exist_ok=True)` conforme mostrado. |
| **Tamanho de imagem inesperado** | O tamanho de imagem padrão pode ser muito pequeno para impressão; defina explicitamente `image.width` e `image.height`. |
| **Flag `filled_bars` confusa** | `True` renderiza barras sólidas; `False` renderiza contornos. Verifique novamente a flag para o estilo visual que você precisa. |

**Dica profissional:** Ao gerar muitos códigos de barras em lote, reutilize uma única instância de `BarcodeGenerator` e atualize apenas a propriedade `code_text`. Isso reduz a sobrecarga de criação de objetos e acelera o processamento.

## Verificar se o código de barras funciona

Depois de salvar o PNG, você pode usar qualquer aplicativo gratuito de leitura de código de barras (por exemplo, ZXing Companion) para confirmar os dados:

1. Abra o aplicativo de scanner no seu dispositivo móvel.
2. Aponte a câmera para `PlanetEmptyBars.png` exibido no seu monitor.
3. O aplicativo deve exibir `123456` (ou quaisquer dados que você codificou).

Se o scanner relatar um erro, verifique que:

* A imagem não está comprimida (use PNG para qualidade sem perdas).
* A X‑dimension não está definida muito baixa (valores < 2 pixels podem ficar ilegíveis).
* Os dados do código de barras respeitam a regra de apenas numérico do Planet.

## Conclusão

Neste tutorial você aprendeu **como gerar código de barras** em Python e, especificamente, como **criar código Planet** com barras vazias, tamanho de módulo personalizado e saída PNG. O exemplo completo e executável demonstra cada passo necessário — desde a instalação do pacote Aspose.BarCode até a verificação da imagem final.

Você pode agora expandir esta base para:

* Gerar outras simbologias (QR, Code128, DataMatrix) trocando `EncodeTypes.PLANET`.
* Integrar a geração de códigos de barras em um serviço web ou pipeline de processamento em lote.
* Personalizar cores, tamanhos e formatos de imagem para corresponder às diretrizes da sua marca.

Feliz codificação, e que suas leituras estejam sempre perfeitas!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como criar código Planet PNG com Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Como criar código de barras com texto usando o formato Planet em Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Como criar código Planet com barras preenchidas e vazias](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}