---
category: general
date: 2026-12-03
description: Aspose gera código QR com suporte a ECI em Python – aprenda como adicionar
  ECI e criar um código de barras QR a partir de uma string contendo texto em idiomas
  mistos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: pt
lastmod: 2026-12-03
og_description: Aspose gera código QR com ECI em Python. Este guia mostra como adicionar
  ECI, criar um código de barras QR a partir de uma string e lidar com dados em idiomas
  mistos.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose gera QR – QR multilíngue com ECI em Python
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose gerar QR: criar um código QR multilíngue com ECI em Python'
url: /pt/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: crie um código QR multilíngue com ECI em Python

Se você precisar de imagens **aspose generate qr** que contenham mais de um idioma, este guia mostra como fazer isso em apenas algumas linhas de Python. Você aprenderá a adicionar segmentos ECI (Extended Channel Identifier), combinar texto simples e codificado e, finalmente, gerar um código de barras QR a partir de uma string que exibe caracteres em inglês e russo.

Gerar códigos QR com dados em múltiplos idiomas é uma necessidade comum para etiquetas de envio internacionais, material de marketing multilíngue ou qualquer aplicação que precise incorporar texto Unicode em um único símbolo. Ao final deste tutorial você terá um script totalmente funcional que cria um código QR com suporte a ECI e entenderá por que cada etapa é importante.

## Pré-requisitos

- Python 3.8 ou mais recente instalado.
- Uma licença ativa do **Aspose.BarCode for Python via .NET** (a avaliação gratuita funciona para aprendizado).
- `pip install aspose.barcode` executado no seu ambiente virtual.
- Familiaridade básica com padrões de códigos QR (opcional, mas útil).

> **Dica profissional:** Mantenha sua versão do Aspose sempre atualizada; a versão mais recente (a partir de dezembro 2026) inclui correções de bugs para o tratamento de ECI.

## Passo 1: Importe os namespaces Aspose necessários

A primeira coisa que você faz ao **aspose generate qr** é importar as classes de geração de código de barras. Importar apenas o que você precisa mantém o script leve.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` fornece a classe `BarcodeGenerator` que realmente renderiza o símbolo.
- `ExtCodetextBuilder` permite criar segmentos **qr code with eci**, o que é essencial para dados em múltiplos idiomas.

## Passo 2: Construa o codetext estendido

Um **qr barcode from string** pode conter texto simples, texto codificado em ECI ou uma combinação de ambos. O `ExtCodetextBuilder` abstrai a sintaxe de baixo nível exigida pela especificação QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Por que usar `add_eci_codetext`?

A etapa **how to add eci** é crucial porque os códigos QR usam, por padrão, a codificação ISO‑8859‑1. Ao especificar ECI 26 você informa ao decodificador que os bytes seguintes são UTF‑8, permitindo que caracteres como “Привет” sejam interpretados corretamente. Pular essa etapa resultaria em saída corrompida na maioria dos scanners.

## Passo 3: Recupere o codetext estendido combinado

Depois que o construtor possui tanto os segmentos simples quanto os de ECI, você extrai uma única string que o gerador pode consumir.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

O valor impresso se parece com:

```
Extended codetext: HELLO[ECI26] – Привет
```

A parte entre colchetes é a representação interna do segmento ECI; você nunca precisará manipulá‑la manualmente novamente.

## Passo 4: Gere o código QR usando Aspose

Agora que você tem o **qr barcode from string**, passe‑o para `BarcodeGenerator`. Você também especifica o tipo de codificação (`QR`) e, opcionalmente, define dimensões da imagem ou nível de correção de erro.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### O que o código faz

- `EncodeTypes.QR` indica ao Aspose que deve usar a simbologia QR.
- `error_correction = H` maximiza a redundância, o que ajuda quando o QR contém dados multilíngues.
- O método `save` grava um arquivo PNG que pode ser aberto em qualquer visualizador de imagens.

## Passo 5: Verifique o resultado

Abra `qr_extended.png` com um scanner de smartphone ou um decodificador QR online que suporte ECI (por exemplo, a demonstração online do ZXing). Você deverá ver:

```
HELLO – Привет
```

Tanto a palavra em inglês **HELLO** quanto a saudação russa **Привет** aparecem corretamente, confirmando que o **qr code with eci** foi gerado com sucesso.

## Problemas comuns e como evitá‑los

| Problema | Causa | Solução |
|----------|-------|---------|
| Texto russo corrompido | Valor de ECI ausente ou incorreto | Use `add_eci_codetext(26, ...)` para UTF‑8 |
| Leitor não consegue ler o código | Nível de correção de erro baixo | Defina `error_correction` para `Q` ou `H` |
| Arquivo não salvo | Diretório inexistente | Crie a pasta de destino (`os.makedirs("output", exist_ok=True)`) antes de salvar |
| Erro de importação do Aspose | Versão do pacote incorreta | Atualize com `pip install --upgrade aspose.barcode` |

## Expandindo o exemplo

Você pode adicionar mais segmentos de idioma chamando `add_eci_codetext` repetidamente:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Cada chamada adiciona outro segmento ECI, permitindo criar um **mixed language qr** verdadeiramente que contém inglês, russo, japonês e chinês em um único símbolo.

## Script completo para copiar‑e‑colar rapidamente

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Execute o script com `python generate_qr.py`. A imagem de saída será localizada na pasta `output`.

## Conclusão

Agora você sabe como **aspose generate qr** códigos que combinam segmentos simples e codificados em ECI, possibilitando um **qr barcode from string** que contém conteúdo em múltiplos idiomas. Usando `ExtCodetextBuilder` e o método `add_eci_codetext`, você pode criar de forma confiável um **qr code with eci** para qualquer texto Unicode que precisar.

Em seguida, explore outros recursos do Aspose, como cores personalizadas, inserção de logotipo ou geração em lote de códigos QR a partir de dados CSV. Esses tópicos ampliam naturalmente os conceitos abordados aqui e permitem que você construa soluções robustas e multilíngues de códigos de barras para ambientes de produção.

---


## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Como gerar imagem de código QR em Python com Aspose.Barcode – Guia completo](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Gerar códigos QR com texto ECI misto](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Como gerar código de barras com ECI usando Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}