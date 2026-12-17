# Cardápio digital — Nojoud Restaurante Árabe

Cardápio para celular, acessado pelo QR code das mesas. Site estático, sem dependências externas.

## Como mudar preços e pratos

Tudo fica no `menu.json`. Cada prato tem este formato:

```json
{
  "nome": "Humus",
  "foto": "humus",
  "desc": "Pasta de grão-de-bico. Acompanha pão.",
  "precos": [["", "34,90"]],
  "veg": "sim"
}
```

- `foto`: nome do arquivo em `img/`, sem o `.jpg` (só letras minúsculas, números e hífen).
- `precos`: lista de `["rótulo", "preço"]`. Com um preço só, deixe o rótulo vazio. Use sempre o formato `00,00`.
- `veg`: `vegano`, `sim` (vegetariano), `opcao` (tem opção vegetariana) ou `troca` (dá para trocar). Opcional.
- `encomenda`: `true` para pratos sob encomenda. Opcional.
- Na seção de bebidas (`"lista": true`) não precisa de foto.

Depois de mudar, atualize também o campo `atualizado` no topo do arquivo.

## Pedido pelo WhatsApp

O cliente escolhe os pratos, abre "Ver pedido" e o WhatsApp abre com a mensagem pronta (itens, sabores, total, nome e se vai de Uber Moto ou vem buscar). Nada passa por servidor: quem envia é o próprio cliente. O Uber Moto é chamado e pago pelo cliente, então o site não pede endereço.

- **Desligar tudo:** em `info`, mude `"pedido_whatsapp"` para `false`. O cardápio volta a ser só leitura.
- `escolhas` (opcional): o que o cliente precisa escolher no prato. Exemplo: `{"nome": "Sabor", "opcoes": ["Carne", "Frango"]}`.
  - `"preco": 0` mostra a escolha só para o primeiro preço do prato (`1` é o segundo, e assim por diante).
  - `"texto": true`, no lugar de `opcoes`, abre um campo para escrever.
- `troca` (opcional): texto de uma troca que o cliente pode marcar, como `"Trocar a kafta por falafel"`.
- Opção nova sem tradução em `opcoes`, no `i18n.json`, aparece em português.
- A mensagem sai sempre em português. O cliente consegue editar o texto antes de enviar, então **confira o total** ao receber.

## Horário e dias fechados

Em `info.horarios` fica o horário normal de cada dia da semana (`"12:00 – 16:00"` ou `"Fechado"`).

Para fechar num dia específico (feriado, limpeza, férias), adicione em `info.excecoes`:

```json
"excecoes": [
  { "data": "2026-11-23", "texto": "Fechado para limpeza" }
]
```

A data é no formato `AAAA-MM-DD`. O aviso aparece só na semana daquela data e some sozinho depois que ela passa.

## Idiomas (português, inglês e árabe)

O botão com o globo, na barra de busca, troca o idioma. A escolha fica salva no celular da pessoa, e também dá para abrir direto num idioma com `?lang=en` ou `?lang=ar` no fim do link.

- O português vem do `menu.json`. Preços, fotos e horários vêm sempre de lá.
- As traduções ficam no `i18n.json`, em `en` e `ar`:
  - `ui`: textos da página (botões, horário, contato…);
  - `secoes`: nome de cada seção, pelo `id`;
  - `itens`: cada prato pelo nome da `foto` (bebidas, pelo `nome` em português), com `nome`, `desc`, `rotulos` (os rótulos dos preços, na mesma ordem) e `obs`.
- **Prato novo sem tradução aparece em português** nos outros idiomas. Nada quebra.
- Em árabe a página inteira espelha (lê da direita para a esquerda). Pratos com nome de pessoa (Kamel, Deyala…) ficam com o nome em letras latinas.

## Estrutura

```
index.html     página
css/style.css  visual
js/app.js      monta o cardápio a partir do menu.json
menu.json      pratos e preços
i18n.json      traduções (inglês e árabe)
img/           fotos, logo e arabesco
fonts/         fontes (SIL Open Font License)
```
