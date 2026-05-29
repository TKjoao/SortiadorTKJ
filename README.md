# SortiadorTKJ
# 🎲 Sorteador Matrix 

Sistema de sorteio de nomes com visual inspirado em Matrix, desenvolvido em HTML, CSS e JavaScript, com leitura de planilhas Excel e controle automático para impedir sorteios repetidos.

![Status](https://img.shields.io/badge/status-funcional-success)
![HTML](https://img.shields.io/badge/HTML-5-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)
![Excel](https://img.shields.io/badge/Excel-XLSX-green)

---

# 📋 Funcionalidades

✅ Leitura de planilhas Excel (.xls, .xlsx e .xlsm)

✅ Sorteio visual com animação estilo Matrix

✅ Exibição do nome em caixa alta

✅ Efeito de confete ao anunciar o vencedor

✅ Lista de ganhadores em tempo real

✅ Impede que um mesmo nome seja sorteado duas vezes

✅ Remoção automática do nome da lista de participantes

✅ Download manual da planilha atualizada

✅ Funciona 100% offline

✅ Responsivo para desktop e dispositivos móveis

---

# 🖥️ Demonstração

Ao carregar uma planilha:

```text
JOÃO
MARIA
CARLOS
ANA
PEDRO
```

Após os sorteios:

```text
🏆 GANHADORES

1. MARIA
2. JOÃO
3. ANA
```

Planilha atualizada:

```text
CARLOS
PEDRO
```

Os nomes já sorteados não poderão ser sorteados novamente.

---

# 📁 Estrutura do Projeto

```text
Projeto/
│
├── index.html
├── xlsx.full.min.js
├── confetti.browser.min.js
└── NOME.xlsx
```

---

# 📊 Formato da Planilha

Os nomes devem estar na primeira coluna da planilha.

Exemplo:

| A |
|---|
| João |
| Maria |
| Carlos |
| Ana |

Não é necessário possuir cabeçalho.

---

# 🚀 Como Utilizar

## 1. Baixe o projeto

Clone o repositório:

```bash
git clone https://github.com/seuusuario/sorteador-matrix.git
```

ou baixe o ZIP.

---

## 2. Adicione sua planilha

Coloque sua planilha na mesma pasta do projeto.

Exemplo:

```text
NOME.xlsx
```

---

## 3. Abra o sistema

Abra:

```text
index.html
```

diretamente no navegador.

---

## 4. Carregue a planilha

Clique em:

```text
📁 SELECIONAR PLANILHA
```

e escolha o arquivo Excel.

---

## 5. Realize o sorteio

Clique em:

```text
🎲 SORTEAR NOME
```

O sistema irá:

- Animar os nomes
- Escolher um vencedor
- Adicionar o vencedor à lista de ganhadores
- Remover o vencedor da lista de participantes

---

## 6. Salve a lista atualizada

Ao final dos sorteios clique em:

```text
💾 BAIXAR PLANILHA
```

Será gerado:

```text
planilha_restante.xlsx
```

contendo apenas os participantes que ainda não foram sorteados.

---

# 🔒 Garantia de Não Repetição

Após cada sorteio:

```javascript
nomes.splice(indiceVencedor, 1);
```

O participante é removido da lista principal.

Dessa forma:

- Não existe repetição
- Não existe reentrada automática
- O mesmo nome nunca será sorteado novamente durante a sessão

---

# 🛠 Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript
- SheetJS (XLSX)
- Canvas API
- Canvas Confetti

---

# 📦 Dependências

## XLSX

Responsável pela leitura das planilhas Excel.

```html
<script src="xlsx.full.min.js"></script>
```

---

## Canvas Confetti

Responsável pelos efeitos visuais de comemoração.

```html
<script src="confetti.browser.min.js"></script>
```

---

# 📱 Compatibilidade

| Navegador | Suporte |
|------------|----------|
| Google Chrome | ✅ |
| Microsoft Edge | ✅ |
| Firefox | ✅ |
| Opera | ✅ |

---

# 📄 Licença

Este projeto foi desenvolvido para uso interno e eventos corporativos.

Uso livre para fins educacionais e empresariais.

---

# 👨‍💻 Autor

Desenvolvido por **João Takamori**.

Projeto criado para sorteios corporativos da **Flex do Brasil**.
