# Manual de instalação e teste de ar-condicionado split

27 de dez. de 2026 · @Artur Rezende

Este manual orienta a instalação de um split com gás R32 e especifica uma página que diz se ele está funcionando bem. O modelo de referência é o **Britânia BAC12000IFM15**.

## Segurança

⚠️ Há 220 V, alta pressão e gás inflamável (R32, classe A2L). A Britânia reserva o manual de instalação a profissionais capacitados. Faça o trabalho acompanhado de um técnico.

- Desligue o disjuntor antes de mexer na parte elétrica.
- Ventile o local e não use chama nem solda com gás no sistema.
- Use óculos e luvas ao manusear gás.

## Instalação

Os limites abaixo vêm do manual Britânia para 9.000 e 12.000 BTU/h R32. Confirme que é o manual que acompanha o seu aparelho.

| Item | Valor |
|------|-------|
| Tubo de líquido | 1/4", aperto 15 a 20 N·m |
| Tubo de gás (sucção) | 3/8", aperto 30 a 35 N·m |
| Comprimento | recomendado acima de 2 m, máximo 15 m |
| Desnível máximo | 10 m |
| Carga de fábrica | cobre até 5 m |
| Gás adicional | 15 g por metro acima de 5 m |
| Cabo de força | mínimo 3 × 1,0 mm² |
| Cabo de interligação | mínimo 4 × 1,0 mm² |

### Passo a passo

1. Fixe a evaporadora nivelada e a condensadora em local ventilado, respeitando os recuos do manual.
2. Passe os tubos isolados, o cabo e o dreno em declive contínuo. Se a evaporadora ficar acima da condensadora, faça o sifão.
3. Corte o cobre, escareie com a boca para baixo, coloque a porca e só então faça o flange.
4. Aperte as porcas com torquímetro.
5. Ligue o cabo de interligação conforme a numeração dos bornes, com aterramento e disjuntor exclusivo dimensionado pelo eletricista.
6. Com as válvulas da condensadora fechadas, teste a estanqueidade com nitrogênio e espuma nas conexões. A pressão é a indicada no manual; nunca use ar comprimido.
7. Alivie o nitrogênio e faça vácuo até menos de 500 mícrons. Isole a bomba e observe por 10 a 15 minutos.
8. Feche o registro do manifold. Abra um pouco a válvula do tubo fino para pressurizar a linha, desconecte a mangueira e então abra as duas válvulas por completo.
9. Recoloque as tampas e teste vazamentos novamente.

## Medições

Meça em modo frio, 16 °C e ventilação máxima, com filtros limpos, após 15 a 20 minutos. Em aparelho inverter, use o modo de teste (refrigeração forçada) se o manual tiver.

| Leitura | Onde medir | Instrumento |
|---------|-----------|-------------|
| Pressão de sucção (psi) | válvula de serviço do tubo grosso | manifold próprio para R32 |
| Temperatura do tubo de sucção | tubo grosso, junto à válvula | termômetro de contato, isolado do ar |
| Ar de retorno | entrada da evaporadora | termômetro |
| Ar insuflado | saída da evaporadora | termômetro |
| Corrente (A) | um só fio de fase | alicate amperímetro |
| Temperatura externa | à sombra, perto da condensadora | termômetro |

## Página: campos

Uma única página, em português, que funcione no celular. Ao escolher um modelo salvo, os dados do aparelho são preenchidos e continuam editáveis.

| Campo | Tipo | Padrão (BAC12000IFM15) |
|-------|------|------------------------|
| Modelo | lista + "novo modelo" | BAC12000IFM15 |
| Gás | lista: R32, R410A, R22 | R32 |
| Capacidade (BTU/h) | número | 12000 |
| Tensão (V) | número | 220 |
| Corrente nominal (A) | número | 6,0 |
| Carga de fábrica (g) | número | 370 |
| Comprimento padrão (m) | número | 5 |
| Grama por metro extra | número | 15 |
| Comprimento e desnível máximos (m) | número | 15 e 10 |
| Faixa de pressão de sucção (psi) | mínimo e máximo | 110 e 135 |
| Comprimento e desnível instalados (m) | número | vazio |
| Pressão de sucção lida (psi) | número | vazio |
| Temperaturas: tubo, retorno, insuflamento, externa (°C) | número | vazio |
| Corrente lida (A) | número | vazio |
| Filtros limpos, modo frio, 15 minutos ou mais | caixas de marcar | desmarcadas |

Aceitar vírgula ou ponto decimal. Guardar os modelos cadastrados no navegador.

## Cálculos e tabelas de gás

- Superaquecimento = temperatura do tubo − temperatura de saturação na pressão lida
- Diferença de ar (ΔT) = retorno − insuflamento
- Corrente (%) = corrente lida ÷ corrente nominal × 100
- Gás adicional (g) = máximo(0; comprimento instalado − padrão) × grama por metro
- Carga total (g) = carga de fábrica + gás adicional

A temperatura de saturação sai da tabela abaixo, com interpolação linear entre as linhas. As pressões são manométricas (psi), do vapor saturado, calculadas com a biblioteca CoolProp. Pressão fora da tabela deve mostrar erro.

| °C | R32 | R410A | R22 |
|-----|------|-------|------|
| -20 | 44,2 | 43,2 | 20,9 |
| -15 | 56,1 | 54,9 | 28,3 |
| -10 | 69,8 | 68,4 | 36,8 |
| -5 | 85,5 | 83,7 | 46,5 |
| 0 | 103,2 | 101,1 | 57,5 |
| 5 | 123,3 | 120,6 | 70,0 |
| 10 | 145,8 | 142,6 | 84,1 |
| 15 | 171,1 | 167,2 | 99,8 |
| 20 | 199,2 | 194,6 | 117,3 |
| 25 | 230,4 | 224,9 | 136,7 |
| 30 | 264,9 | 258,5 | 158,2 |

## Regras do OK ou não

As faixas são referências de campo, não valores do fabricante. A página deve deixar todas editáveis.

| Item | OK | Atenção | Não OK |
|------|-----|---------|--------|
| Pressão de sucção | dentro da faixa do modelo | até 10 psi fora | mais de 10 psi fora |
| Superaquecimento (°C) | 5 a 8 | 3 a menos de 5, ou acima de 8 até 11 | menos de 3 ou mais de 11 |
| ΔT (°C) | 10 a 14 | 8 a menos de 10, ou acima de 14 até 16 | menos de 8 ou mais de 16 |
| Corrente (% da nominal) | 60 a 100 | menos de 60, ou acima de 100 até 110 | mais de 110 |
| Comprimento e desnível | dentro dos máximos | comprimento de 2 m ou menos | acima do máximo |

Faixas iniciais de pressão: R32 de 110 a 135 psi, R410A de 110 a 140, R22 de 60 a 75.

### Resultado final, nesta ordem

1. **INCONCLUSIVO**: falta leitura ou alguma caixa de preparo não foi marcada.
2. **NÃO OK**: algum item está Não OK.
3. **OK COM RESSALVAS**: algum item está em Atenção.
4. **OK**: todos os itens estão OK.

## Diagnóstico provável

| Pressão | Superaquecimento | Mostrar |
|---------|------------------|---------|
| baixa | alto | possível falta de gás, vazamento ou restrição |
| baixa | baixo | pouco fluxo de ar: filtro, serpentina ou ventilador |
| alta | baixo | possível excesso de gás |
| alta | alto | carga térmica alta ou modo de teste não ativado |

Alta e baixa se referem à faixa do modelo. Superaquecimento alto é acima de 8 °C e baixo é abaixo de 5 °C. O resultado OK não confirma o peso exato do gás, o que só a recarga por balança garante.

## Casos de teste

Todos com R32, dados padrão do BAC12000IFM15, 4 m de tubo, 2 m de desnível, externa 30 °C e caixas marcadas.

| Pressão | Tubo | Retorno / insuflado | Corrente | Superaquecimento | Resultado esperado |
|---------|------|---------------------|----------|------------------|--------------------|
| 125 psi | 12 °C | 26 / 14 °C | 5,2 A | 6,6 °C | OK |
| 90 psi | 12 °C | 26 / 20 °C | 3,0 A | 15,7 °C | NÃO OK, possível falta de gás |
| 150 psi | 11,5 °C | 26 / 15 °C | 6,8 A | 0,7 °C | NÃO OK, possível excesso de gás |
