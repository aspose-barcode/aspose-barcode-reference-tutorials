---
category: general
date: 2026-12-22
description: Aprenda como salvar o código de barras e como definir as dimensões ao
  criar um código de barras Planet com um gerador simples em Python.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: pt
lastmod: 2026-12-22
og_description: 'Como salvar código de barras rapidamente: este guia mostra como definir
  dimensões e gerar um código de barras Planet com Python.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Como salvar o código de barras e definir dimensões usando o gerador Planet
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: Como salvar o código de barras e definir dimensões usando o gerador Planet
url: /pt/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como salvar o código de barras e definir dimensões usando o gerador Planet

**Como salvar o código de barras** é uma tarefa comum sempre que você gera códigos de barras programaticamente. Neste tutorial você aprenderá **como definir dimensões** e **criar imagens de código de barras Planet** com a API Aspose.BarCode para Python, e então armazená‑las como arquivos PNG no disco.

Você percorrerá cada passo — desde a instalação do SDK até a personalização da dimensão X e, finalmente, a persistência da imagem. Ao final, terá um script completo e executável que pode ser inserido em qualquer projeto Python. Nenhuma documentação externa é necessária; o guia é autocontido e funciona com Aspose.BarCode 22.9 (a versão mais recente no momento da escrita).

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* Python 3.8 ou superior instalado.
* Uma licença válida do Aspose.BarCode para Python (ou você pode usar a chave de avaliação de 30 dias).
* Familiaridade básica com importações Python e código orientado a objetos.

Se precisar instalar o SDK, execute:

```bash
pip install aspose-barcode
```

> **Dica:** Use um ambiente virtual (`python -m venv .venv`) para manter as dependências isoladas.

## Etapa 1: Importar a biblioteca e instanciar um gerador de código de barras Planet

A primeira coisa que você faz quando deseja **criar imagens de código de barras Planet** é criar um objeto `BarcodeGenerator`. O construtor recebe dois argumentos: o tipo de código de barras (`EncodeTypes.Planet`) e os dados que você deseja codificar.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Por que isso importa:* O `BarcodeGenerator` é o objeto central que contém todas as configurações do código de barras. Ao especificar `EncodeTypes.Planet` você indica à biblioteca que deve usar a simbologia Planet, ideal para aplicações postais.

## Etapa 2: Como definir dimensões – ajustando a dimensão X (largura do módulo)

Os códigos de barras Planet calculam automaticamente a altura com base na dimensão X. Definir a dimensão X para um valor específico em pixels permite controlar o tamanho geral sem precisar calcular a altura manualmente.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Explicação:*  
* `generator.parameters.barcode.x_dimension` é um grupo de propriedades que controla a largura de um único módulo do código de barras.  
* Atribuir `4` pixels significa que cada barra (ou espaço) terá 4 px de largura. A biblioteca então escala a altura do código de barras proporcionalmente, preservando a proporção correta para os símbolos Planet.

> **Pergunta comum:** *E se eu precisar de um código de barras maior?*  
> Aumente o valor em pixels (por exemplo, `8` ou `12`). A altura será ajustada automaticamente, portanto você não precisa de lógica separada para a altura.

## Etapa 3: Como salvar o código de barras – persistindo a imagem como PNG

Agora que o gerador está configurado, você pode **salvar o código de barras** em um arquivo. O método `save` aceita um caminho de arquivo e um enum de formato de imagem.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Por que você vai querer isso:* PNG oferece compressão sem perdas, tornando o código de barras nítido para impressão ou exibição na web. Se precisar de outro formato (JPEG, BMP, TIFF), substitua `BarCodeImageFormat.Png` pelo valor enum apropriado.

### Saída esperada

Executar o script cria um arquivo chamado `PostalPlanetAutoHeight.png` dentro de `YOUR_DIRECTORY`. Abrir a imagem mostra um código de barras Planet limpo que codifica `123456`, com cada módulo de 4 px de largura e a altura calculada automaticamente.

## Exemplo completo e executável

Abaixo está o programa completo que você pode copiar‑colar em um arquivo chamado `generate_planet_barcode.py` e executar:

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

Executar `python generate_planet_barcode.py` exibe:

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

A imagem agora pode ser usada em etiquetas de correio, softwares de logística ou qualquer sistema que aceite códigos de barras Planet.

## Uso avançado (opcional)

### Alterando o formato da imagem

Se o seu fluxo de trabalho requer JPEG para entrega na web, modifique a chamada `save`:

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Adicionando borda ou cor de fundo

O objeto `parameters` do gerador oferece várias personalizações visuais:

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Essas configurações são úteis quando o código de barras precisa ser exibido em formulários coloridos.

### Tratamento de erros de forma elegante

Ao escrever código de nível de produção, envolva a operação de salvamento em um bloco try‑except para capturar erros de I/O:

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Perguntas frequentes

| Pergunta | Resposta |
|----------|----------|
| **Preciso especificar a altura manualmente?** | Não. Para códigos de barras Planet a altura é derivada da dimensão X, portanto definir `x_dimension.pixels` é suficiente. |
| **Posso codificar strings mais longas?** | A simbologia Planet suporta até 12 caracteres numéricos. Exceder esse limite gera uma `ArgumentException`. |
| **O PNG gerado é adequado para impressoras?** | Sim. PNG é sem perdas, e a resolução é determinada pela dimensão X. Aumente o valor em pixels para saída com DPI mais alto. |
| **Que outros tipos de código de barras posso gerar?** | A mesma classe `BarcodeGenerator` suporta QR, Code128, DataMatrix e muitos outros — basta mudar `EncodeTypes.Planet` para outro valor enum. |

## Conclusão

Agora você sabe **como salvar imagens de código de barras**, **como definir dimensões** e **como criar símbolos de código de barras Planet** usando a biblioteca Aspose.BarCode para Python. O script completo demonstra **o uso do gerador de código de barras** do início ao fim, e você pode estendê‑lo para outros formatos, cores ou cenários de tratamento de erros conforme necessário.

### Próximos passos

* Explore outros `EncodeTypes` para gerar códigos QR ou Code128.  
* Experimente `generator.parameters` para personalizar cores, margens e legendas de texto.  
* Integre o gerador em um serviço web Flask ou Django para criação de códigos de barras sob demanda.

Boa codificação, e aproveite os códigos de barras nítidos e imprimíveis que você pode gerar agora com apenas algumas linhas de Python!


## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}