# 📺 DFS Multi Price - 7 Telas

Sistema de exibição dinâmica de preços para Digital Signage (OnSign), com suporte a múltiplas telas e leitura automática de XML direto do player.

---

## 🚀 Funcionalidades

- ✅ Suporte a até **7 telas horizontais**
- ✅ Leitura automática do XML via `signage.playbackInfo()`
- ✅ Suporte a XML opcional via configuração (`xml_address`)
- ✅ Atualização automática dos preços
- ✅ Sistema de **entrada e saída de preços por tempo**
- ✅ Exibição de **itens indisponíveis**
- ✅ Customização completa de:
  - Fonte
  - Tamanho
  - Cor
  - Fundo (indisponível)
- ✅ Compatível com ambiente multi-loja (sem XML fixo)

---

## 🧠 Como funciona

O sistema busca os preços de duas formas:

### 1. Automático (principal)
Obtém o XML direto do player:

js
`signage.playbackInfo()`

2. Fallback (opcional)

Caso não exista XML no player:

xml_address

Estrutura do XML esperada
<produto>
  <id>sw0601</id>
  <nome>Produto</nome>
  <valor>10,00</valor>
  <disponivel>true</disponivel>
</produto>

Formato da lista de itens

Cada item deve seguir o formato:

ID,X,Y,FONTE,COR,ENTRADA,SAIDA
Exemplo:
sw0805,815,49,28,#FFF,2,14.5
Campos:
Campo	Descrição
ID	ID do produto no XML
X	Posição horizontal
Y	Posição vertical
FONTE	Tamanho da fonte
COR	Cor do texto
ENTRADA	Tempo (segundos) para aparecer
SAÍDA	Tempo (segundos) para desaparecer
🖥️ Múltiplas telas

O sistema distribui automaticamente os elementos:

Tela 1 → posição base  
Tela 2 → + largura  
Tela 3 → + largura * 2  
...
Configuração:
screens_horizontal
screen_width
🎬 Animação (Entrada/Saída)
Cada item possui tempo próprio
Entrada → ENTRADA
Saída → SAÍDA

✔ Sem delay acumulado
✔ Sem conflito entre itens
✔ Execução independente por item

❌ Itens indisponíveis
Quando:
<disponivel>false</disponivel>
O sistema exibe:
INDISPONÍVEL


Personalização disponível:
Fonte
Tamanho
Cor
Cor de fundo


⚙️ Configurações disponíveis (OnSign)
Configuração	Descrição
screens_horizontal	Número de telas
screen_width	Largura base
xml_address	XML opcional
text_font	Fonte principal
font_size	Tamanho padrão
font_color	Cor padrão
unavailable_text	Texto indisponível
unavailable_font_size	Tamanho indisponível
unavailable_font_color	Cor indisponível
unavailable_background	Fundo indisponível
🔄 Atualização de dados
Primeira carga: ~500ms
Atualização automática: a cada 30 segundos
Cache-bypass com timestamp (?_ts=)
🧪 Debug

Logs disponíveis no console:
XML OK
SEM XML
ERRO XML
FALHA XML


⚠️ Observações importantes
❗ Não utilizar XML fixo em ambiente multi-loja
❗ IDs devem corresponder exatamente ao XML
❗ Fonte .otf precisa estar corretamente carregada
❗ Linhas mal formatadas podem quebrar o parsing
💡 Arquitetura

Projetado para:

Multi-loja
Multi-player
Baixa manutenção
Alta performance
📌 Exemplo completo
sw0601,100,200,30,#FFF,1,10
sw0805,815,49,28,#FFF,2,14.5
🏁 Conclusão

Sistema robusto para exibição de preços em telas digitais com:

Flexibilidade
Escalabilidade
Performance
