# Itens, objetos e interações

Proposta de 30/12/2026 • [Simular no celular](https://dupuqub.github.io/poketo/mocks/interacoes.html) • [Fonte do mock](../mocks/interacoes.html)

## Edição no Dev Mode • estudo visual

![Seis telas de edição no celular](../mocks/editor-interacoes.png)

Na camada Atores, C abre a ficha sobre o mapa. A e D nas linhas indicam o comando **durante o jogo**. No editor, A abre a opção destacada, B volta sem aplicar. Toque direto faz a mesma escolha. “Só esta” limita a edição à árvore selecionada. Para criar outra resposta, escolher Adicionar ação e depois um verbo pronto. O editor apresenta apenas os campos daquele verbo.

As telas 1–3 mostram um percurso. A 4 é outro caminho a partir da 2. A 5 mostra o catálogo de itens com uma mudança de força ainda em prévia. A 6 mostra como escolher um destino direto no mapa. A placa e os marcadores são representações provisórias. Prancha estática em pé, com os sprites do cartucho e a paleta do editor.

**Primeiro teste com duas pessoas.** Uma pessoa escolhe uma árvore, coloca três maçãs nela e passa o telefone. A outra colhe uma, rega e corta a árvore. Devolve o telefone. A primeira muda só aquela árvore para dar cerejas e testa de novo. Nenhuma das duas precisa digitar, conhecer IDs ou montar eventos. Se configurar a árvore for mais trabalhoso que desenhar o pomar, simplificar a ficha antes de acrescentar recursos.

## O que aproveitar

Em Adventure (formato 8), uma floresta é uma pintura em buildings. As três cenas do arquivo distribuído têm actors vazios. Uma porta desenhada já deixa passar. O ator porta, colocado separadamente, é que dá destino à célula. Em [sim.js](../engine/sim.js), a chegada andando dispara a viagem no passo seguinte e a chegada pela viagem não causa retorno. Preservar portas antigas e esse detalhe.

[cells.js](../engine/cells.js) já troca árvore por toco e recalcula o bloqueio padrão sem apagar um bloqueio manual diferente. O save 2 lembra a troca por cena e célula, além de things por ID. Ainda falta lembrar uma árvore *que continua árvore* com uma fruta a menos. O seletor de itens também falta. [A arte pronta](../art/adventure/previas/README.md) inclui 64 ícones e 16 cultivos. A previsão antiga de bater com A passa para **D**. Manter L/R para trocar o item em jogo. No editor continuam zoom e, com D, desfazer/refazer.

## Quem decide o quê

| Entrada em jogo | Quem oferece | Alvo | Exemplo |
|---|---|---|---|
| A | O objeto | Célula à frente | Ler, falar, colher, abrir, alternar |
| D | O item selecionado | Conforme o uso | Machado à frente, poção em si, espada no alcance |
| Automática | A regra do lugar | Quem entrou, ficou ou saiu | Porta, placa de pressão, espinhos |

A pode mudar o mundo e transferir conteúdo para a mochila. Não debita recursos do jogador. Uma porta pode verificar se tenho uma chave com A. Se a chave for consumida, usar D. D pode ser gratuito, como uma lupa. Examinar com A mostra a descrição comum, analisar com lupa pode revelar um segredo.

**A em jogo.** Mostrar a ação antes do toque. Zero opções, sem indicação. Uma, executar direto. Várias, abrir lista curta, já focada na preferida. A confirma, B volta. Não inserir Examinar automaticamente em tudo. Uma árvore com apenas Colher continua simples. Revalidar ao confirmar. Não repetir A segurado.

**D em jogo.** O item declara alvo, verbo, força e ritmo. O alvo responde ao verbo. Uma árvore aceita cortar, uma pedra aceita minerar. Machado melhor muda a força sem editar cada árvore. Se um item oferecer dois usos válidos, escolher na ficha do item qual é o principal e mostrar o escolhido antes do uso. Jamais beber uma poção porque um alvo à frente falhou. Apenas ferramentas contínuas repetem, com intervalo em passos. Soltar, trocar item, abrir menu ou mudar alvo encerra a sequência. Uma pressão curta deve chegar à simulação mesmo entre dois steps.

**Automática.** Detectar mudança de célula concluída, não sobreposição de sprites. Saída da anterior, entrada na nova, depois permanência em intervalos definidos. Uma porta só aceita entrada andando. Uma placa mede ocupação, inclusive depois de carregar ou viajar. Recalcular seu sinal sem repetir prêmios. Duas caixas mantêm a placa ativa até sair a última. Para o primeiro teste basta o herói. Máximo de uma viagem por passo. Destino ausente, apagado ou bloqueado não move o jogador.

## Construir uma vez e variar no mapa

1. **Tipo** no catálogo do cartucho. Árvore oferece Cortar por padrão. Criar uma variante Macieira com Colher e Regar. Pintar um pomar com o mesmo pincel de hoje. Nada de cadastrar cada tronco.
2. **Exceção local** na ficha da célula. Na camada Atores, C sobre uma peça sem ator abre a ficha dela. Com ator e peça, mostrar os dois por nome. C continua balde em Construções. Editar “Só esta” por padrão. “Todas deste tipo” explicita o alcance e quantidade antes de aplicar. Restaurar padrão remove a exceção. Copiar leva a configuração, nunca o progresso.
3. **Partida** guarda só diferenças. Mostrar na ficha “Inicial 3 · Agora 1”. Alterar o inicial não repõe frutos já colhidos. Para testar de novo, oferecer “Testar daqui” numa cópia descartável do mundo com o alvo no estado inicial. Voltar restaura a partida e mantém as edições. Uma confirmação na ficha equivale a um desfazer.

A ficha é uma lista de frases montadas com ícones e escolhas curtas. Começar com “Ao colher → dar 1 maçã”, “Ao cortar → virar toco”, “Ao pisar → abrir portão”. Exibir somente campos relevantes. Para apontar um portão, reutilizar a escolha no mapa da porta. Guardar o ID, avisar se o vínculo quebrar, permitir reapontar. Sem editor de scripts na primeira versão.

## Uma árvore, várias respostas

| Ação | Disponível quando | Efeito de teste |
|---|---|---|
| A · Examinar | Árvore de pé | Mostrar frutos e umidade |
| A · Colher | Há fruto e cabe na mochila | Transferir um fruto e baixar o estoque local |
| D · Regar | Seca e há água | Molhar e baixar uma carga |
| D · Analisar | Lupa equipada | Revelar condição para voltar a produzir |
| D · Cortar | Integridade positiva | Subtrair força. No zero, virar toco e entregar uma tora uma vez |

Proposta para o primeiro teste: frutos restantes se perdem no corte, com aviso antes do golpe final. Regar não cria frutos imediatamente. Só o cultivo futuro define a reposição. Árvore sem regra de colheita não ganha maçãs. Pedra usa a mesma regra de dano com minerar e desaparece. Um baú transfere conteúdo uma única vez. Uma alavanca alterna um sinal persistente. Placa fornece sinal enquanto ocupada. Um portão ligado a várias fontes abre se alguma está ativa. Adiar o fechamento enquanto a passagem estiver ocupada.

## Dados mínimos propostos

Exemplo de dados do cartucho, ainda fora do formato aceito. Chaves internas ficam ocultas no celular.

```json
{
  "items": {
    "axe": {"icon":"items/2","use":{"verb":"chop","target":"front","power":1,"repeatSteps":9}},
    "apple": {"icon":"items/25","stack":20},
    "log": {"icon":"items/49","stack":20}
  },
  "objects": {
    "appleTree": {
      "piece":"tree",
      "direct":["harvest","examine"],
      "harvest":{"item":"apple","stock":3,"quantity":1},
      "chop":{"hp":7,"replace":"stump","give":{"log":1}},
      "water":{"capacity":1}
    }
  }
}
```

- Inventário por item e quantidade, ordem de atalhos e seleção no save. Estoque inicial no projeto só para novas partidas. Separar instâncias quando ferramentas tiverem desgaste individual. Ícone não define comportamento. Pedra na mochila é um item, rocha no chão é objeto. Colocar um item cria objeto apenas por uso explícito em célula válida.
- Associar tipo e exceções esparsas por cena/célula. Usar ator com ID para alvos ligados, móveis ou independentes da peça. Se coexistirem, reunir opções com nome do alvo. Não multiplicar atores para representar vegetação.
- Guardar dano, frutos retirados e umidade em estado esparso com identidade da peça e variante. Restantes = máximo entre zero e estoque inicial menos retirados. Guardar transformação final em world.cells e descartar estado vivo. Estender a limpeza de forgetReplaced também às exceções e ao estado parcial. Apagar e repintar a mesma peça exige invalidar no ato da edição, pois comparar só o desenho final não detecta isso.
- Em cada step resolver intenção → alvo → condições → efeitos → aplicar juntos. Exemplo: mochila cheia no último golpe impede entrega **e** transformação, sem custo. Falha informa o motivo. Não repetir recompensa ao carregar. Usar a mesma consulta para a indicação de ação e a execução. Com o menu aberto suspender o mundo e consumir o toque de confirmação antes de retomar.
- Migrar projetos 8 e saves 2 com campos ausentes vazios, preservar mudanças antigas. Não reescrever cartuchos ao abrir. Incluir catálogos e vínculos na exportação do projeto, excluir inventário corrente. Validar referências sem travar o resto do mapa.

## Ordem de implementação

Cada linha deve terminar jogável no Adventure. Testar em pé e deitado, por toque e pelos botões. Os mocks antecipam decisões de interface, sem alterar o jogo.

| Etapa | Entrega | Teste para passar |
|---|---|---|
| 1 · Colher | Ficha local, estoque, A, contagem na mochila, save parcial | Duas árvores iguais, só uma dá maçãs. Colher, sair e voltar sem duplicar. Desfazer edição não desfaz partida |
| 2 · Usar | Barra L/R, D, machado, picareta, poção, dano e troca da peça | 7 golpes de força 1 ou 4 de força 2. Ferramenta errada não gasta. Poção cheia não consome e segurar não bebe duas |
| 3 · Combinar | Colher, examinar e regar na mesma árvore. Variantes, copiar e teste descartável | Trocar maçã por cereja só em uma, depois pintar dez. Conferir escopo e cancelamento |
| 4 · Ligar | Extrair evento da porta existente, placa, alavanca e portão | Ida e volta sem ciclo. Sair da placa desativa. Apagar destino não prende. Carregar sobre placa restaura sinal |
| 5 · Expandir | Baú, chave, análise, cultivo e depois combate | Validar transferência atômica, crescimento por passos e alcance separadamente |

Antes de integrar, cobrir a simulação pura em Node, migração, exportação e edição durante caminhada. No celular verificar se a barra não esconde o alvo e se uma pessoa consegue ensinar a outra apenas passando o aparelho. Medir quantos toques são necessários para mudar o fruto e jogar de novo.

**Decisões para experimentar no mock:** lista de A quando há duas opções, barra com três atalhos visíveis, aviso de perda no corte e escopo local como padrão. Valores, custos e tempos são exemplos ajustáveis. O mock isola a árvore e a lógica da placa. Não simula armazenamento, movimento contínuo nem o editor completo.
