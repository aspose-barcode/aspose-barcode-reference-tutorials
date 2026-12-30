---
category: general
date: 2026-12-30
description: O tutorial de gerador de código de barras em Python mostra como gerar
  um código de barras Planet, criar barras vazias e salvar a imagem do código de barras
  como PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: pt
lastmod: 2026-12-30
og_description: Gerador de código de barras Python permite gerar um código de barras
  Planet, configurar barras vazias e salvar a imagem do código de barras. Siga este
  tutorial passo a passo para dominar a criação de códigos de barras em Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Gerador de código de barras Python – guia completo para criar um código
  de barras Planet
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Gerador de código de barras Python: gerar um código de barras Planet'
url: /pt/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Gerador de código de barras python: gerar um código de barras Planet

Se você precisa **gerar um código de barras Planet** a partir de código Python, **barcode generator python** facilita isso. Este tutorial mostra exatamente **como gerar código de barras planet** com barras vazias e como **barcode image save** o resultado como um arquivo PNG.

Você aprenderá a:

* Instalar a biblioteca Aspose.BarCode para Python.
* Criar um **planet barcode** usando o gerador.
* Ajustar a largura da barra e mudar para barras vazias (não preenchidas).
* Salvar a imagem do código de barras com o método **barcode image save**.
* Expandir o exemplo para diferentes tamanhos, formatos ou dados personalizados.

O guia assume conhecimento básico de Python e um ambiente de desenvolvimento funcional (Python 3.8+ recomendado).

---

## Pré-requisitos

| Requisito | Por que é importante |
|-------------|----------------|
| Python 3.8 ou mais recente | O pacote Aspose.BarCode para Python tem como alvo Python 3.8+. |
| `pip` (gerenciador de pacotes Python) | Necessário para instalar a biblioteca de código de barras. |
| Permissão de escrita em uma pasta onde o PNG será armazenado | A etapa **barcode image save** grava um arquivo no disco. |

Se você atende a esses pré-requisitos, está pronto para começar.

---

## Passo 1 – instalar a biblioteca de código de barras

A maneira mais confiável de obter **barcode generator python** é via PyPI. Execute o seguinte comando no seu terminal:

```bash
pip install aspose-barcode
```

O pacote `aspose-barcode` inclui a classe `BarcodeGenerator` usada ao longo deste tutorial. Após a instalação, você pode importar os símbolos necessários:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Dica profissional:** Use um ambiente virtual (`python -m venv venv`) para manter as dependências isoladas de outros projetos.

---

## Passo 2 – criar código de barras planet com barcode generator python

Agora que a biblioteca está disponível, instancie o gerador com o formato **planet barcode** e os dados que você deseja codificar:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* indica ao gerador que ele deve usar a simbologia Planet, que é comumente usada por serviços postais. O segundo argumento é a string de dados brutos; você pode substituir `"123456"` por qualquer string numérica que atenda às especificações do Planet.

---

## Passo 3 – como criar código de barras vazio – configurar barras vazias (não preenchidas)

Um código de barras Planet típico imprime barras sólidas, mas muitos sistemas postais exigem **barras vazias** (barras que não são preenchidas). A linha a seguir alterna esse comportamento:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Definir `filled_bars` como `False` instrui o renderizador a desenhar apenas os contornos de cada barra, deixando o interior transparente. Este é o núcleo de **como criar código de barras vazio** no formato Planet.

---

## Passo 4 – definir a largura da barra (pixels) para melhor legibilidade

Você pode controlar o peso visual de cada barra usando a propriedade `x_dimension`. Um valor de `4` pixels funciona bem para a maioria das telas:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Se precisar de uma aparência mais fina ou mais grossa, ajuste o valor inteiro conforme necessário. Números maiores produzem barras mais espessas, o que pode ser útil ao imprimir em impressoras de baixa resolução.

---

## Passo 5 – barcode image save – exportar o código de barras para PNG

Por fim, grave a imagem gerada no disco. O método **barcode image save** aceita o caminho de destino e o formato de imagem desejado:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Certifique‑se de que o diretório `output` exista antes de executar o script, ou o Python lançará um `FileNotFoundError`. Você pode criar a pasta programaticamente:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

O arquivo PNG resultante contém um código de barras Planet com barras vazias que se parece com isto (apenas ilustrativo):

![exemplo de saída do barcode generator python mostrando código de barras Planet vazio PNG](https://example.com/planet-empty.png "Código de barras Planet vazio gerado por barcode generator python")

*Texto alternativo: exemplo de saída do barcode generator python mostrando código de barras Planet vazio PNG.*

---

## Exemplo completo funcionando

Juntando tudo, aqui está um script completo e executável que demonstra **como gerar código de barras planet**, **criar código de barras planet** com barras vazias e **barcode image save** o resultado:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Executar `python full_example.py` cria `output/PostalPlanetEmptyBars.png`. Abra o arquivo com qualquer visualizador de imagens para verificar se o código de barras foi renderizado corretamente.

---

## Perguntas comuns e tratamento de casos extremos

| Pergunta | Resposta |
|----------|----------|
| **Posso gerar um código de barras Planet preenchido?** | Defina `filled=True` (ou omita a linha) para usar barras sólidas. |
| **Quais formatos são suportados para `barcode image save`?** | Aspose.BarCode suporta PNG, JPEG, BMP, GIF, TIFF e SVG. Altere `BarCodeImageFormat.PNG` para outro valor do enum. |
| **E se meus dados contiverem caracteres não numéricos?** | O código de barras Planet aceita apenas dados numéricos. Inserir letras gerará um erro de validação. |
| **Como altero o tamanho da imagem sem afetar a largura da barra?** | Ajuste as propriedades `generator.parameters.image.width` e `height`; as barras serão escaladas proporcionalmente. |
| **Existe uma maneira de adicionar uma legenda legível por humanos?** | Use `generator.parameters.caption.visible = True` e defina `generator.parameters.caption.text = "Seu texto"` antes de salvar. |

---

## Dicas para uso em produção

* **Cache o gerador** se precisar criar muitos códigos de barras com as mesmas configurações; reutilizar a instância reduz a sobrecarga.
* **Valide a entrada** antes de chamar `generate_planet_barcode` para evitar exceções em tempo de execução.
* **Processamento em lote**: faça um loop sobre uma lista de strings de dados e grave cada PNG em um arquivo com nome exclusivo.
* **Desempenho**: para lotes grandes, considere
## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Complete barcode generator tutorial for creating a Planet barcode in Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)