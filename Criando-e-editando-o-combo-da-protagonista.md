Para cada ataque do combo, tem que criar um scriptable object do tipo "**Combo Element**".

Nele, você pode configurar:

1. **Timeout**: Tempo até o a personagem resetar o combo
2. **Duration**: Tempo que leva para o golpe cobrir toda a sua área de efeito
3. **Combo window start**: Tempo em que um input de "atacar" do jogador indica que ele quer continuar o combo (só efetuado quando duration acabar)
4. **Combo window end**: Tempo em que inputs de "atacar" do jogador param de ser contabilizados para continuar o combo
5. **Damage**: quanto dano esse ataque dá
6. **Goes right to left**: Se o golpe irá da direita para  a esquerda ou ao contrário

Esse scriptable object deve ser adicionado no component "**PlayerAttackingState**", encontrado no objeto "**Player Action States**", dentro de Player.
No campo "**Combo Sequence**", você deve adicionar os assets de Combo Elements (scriptable objects criados) na ordem de execução deles.

**TO-DO:** Adicionar prints ilustrando o processo