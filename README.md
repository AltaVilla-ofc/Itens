# Itens - RedM VORP_INVENTORY

## 📋 Sobre

Este repositório contém os itens configurados para o sistema de inventário VORP_INVENTORY do RedM (Red Dead Redemption 2 Multiplayer).

## 🖼️ Imagens

**Total de imagens de itens:** [INSERIR QUANTIDADE AQUI]

As imagens dos itens devem estar no formato PNG e localizadas no diretório:
```
html/img/items/
```

### Formato das Imagens
- **Extensão:** `.png`
- **Tamanho recomendado:** 64x64 pixels ou 128x128 pixels
- **Nome do arquivo:** Deve corresponder ao `item` definido no arquivo de configuração

## 🌐 Traduções PT-BR

Todos os itens possuem tradução para **Português Brasileiro (PT-BR)**.

As traduções estão configuradas no arquivo:
```
locales/pt-br.lua
```

### Exemplo de Tradução:
```lua
["item_name"] = {
    label = "Nome do Item",
    description = "Descrição do item em português"
}
```

## 📁 Como Adicionar Itens no VORP_INVENTORY

### 1. Localização dos Arquivos

Os itens são configurados no seguinte caminho:
```
resources/[vorp_inventory]/database/items/
```

### 2. Estrutura de Arquivo de Item

Crie um arquivo JSON ou adicione no arquivo existente com a seguinte estrutura:

```json
{
  "item": "nome_do_item",
  "label": "Nome do Item",
  "description": "Descrição do item",
  "weight": 0.1,
  "can_remove": true,
  "type": "item_standard",
  "unique": false,
  "useable": false,
  "image": "nome_do_item.png"
}
```

### 3. Passos para Adicionar um Novo Item

1. **Adicione a imagem:**
   - Coloque a imagem PNG em `html/img/items/nome_do_item.png`

2. **Configure o item no banco de dados:**
   - Edite ou crie um arquivo em `database/items/`
   - Adicione a configuração JSON do item

3. **Adicione a tradução PT-BR:**
   - Edite o arquivo `locales/pt-br.lua`
   - Adicione a tradução seguindo o padrão:
   ```lua
   ["nome_do_item"] = {
       label = "Nome do Item",
       description = "Descrição do item"
   }
   ```

4. **Reinicie o recurso:**
   ```lua
   restart vorp_inventory
   ```

### 4. Caminho Completo no VORP_INVENTORY

```
resources/[vorp_inventory]/
├── database/
│   └── items/
│       └── [arquivo_de_itens].json
├── html/
│   └── img/
│       └── items/
│           └── [nome_do_item].png
└── locales/
    └── pt-br.lua
```

## 📝 Exemplo Completo

### Item: `bandagem`

**1. Imagem:** `html/img/items/bandagem.png`

**2. Configuração JSON:** `database/items/medical.json`
```json
{
  "item": "bandagem",
  "label": "Bandagem",
  "description": "Usada para curar ferimentos leves",
  "weight": 0.2,
  "can_remove": true,
  "type": "item_standard",
  "unique": false,
  "useable": true,
  "image": "bandagem.png"
}
```

**3. Tradução PT-BR:** `locales/pt-br.lua`
```lua
["bandagem"] = {
    label = "Bandagem",
    description = "Usada para curar ferimentos leves"
}
```

## ⚠️ Observações Importantes

- Certifique-se de que o nome do arquivo de imagem corresponde ao campo `image` no JSON
- O campo `item` no JSON deve ser único e corresponder à chave na tradução
- Após adicionar novos itens, sempre reinicie o recurso `vorp_inventory`
- Verifique se as imagens estão no formato correto (PNG) e com tamanho adequado

## 🔗 Links Úteis

- [Documentação VORP_INVENTORY](https://github.com/VORPCORE/vorp_inventory-lua)
- [Fórum RedM](https://forum.cfx.re/)

---

**Última atualização:** [DATA]
**Versão:** [VERSÃO]
