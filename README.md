# MotoControl — Meu Consumo

Aplicativo pessoal em português para controle de abastecimentos e autonomia estimada da Honda Falcon NX400, ano 2000.

## Publicar atualização
Envie os arquivos atualizados para a raiz do repositório GitHub e confirme as alterações. O GitHub Pages publicará a nova versão automaticamente.

## Recursos
- Autonomia acumulada estimada com consumo configurável (padrão 20 km/l).
- Alertas: verde acima de 60 km; amarelo de 36 a 60 km; vermelho abaixo de 36 km.
- Gráficos dos últimos 10 abastecimentos: litros, valor pago e preço por litro.
- Relatório mensal com seletor de mês/ano e gráfico dos últimos 12 meses.
- Histórico, edição, exclusão, CSV e backup/restauração JSON.
- Armazenamento local IndexedDB e cache PWA.

## Importante
Os dados ficam no navegador/aparelho. Faça backup regularmente. A autonomia é estimada e não substitui a verificação física do combustível.

- Cabeçalho com a identificação da Honda Falcon NX400 ao lado do nome do aplicativo.
- Gráficos com datas nos eixos e detalhes do abastecimento ao tocar/clicar nas barras.
- Total gasto no ano selecionado no relatório financeiro.

- Painel de quilometragem: total acumulado, km registrados nesta semana e neste mês.
- Custo médio por quilômetro calculado pelo gasto total com combustível dividido pelos quilômetros registrados.
- O resumo semanal/mensal atribui cada intervalo de km à data do abastecimento em que foi informado; por isso é uma referência aproximada, não um diário de percurso.

## Manutenção (versão 3.0)
- Controle de troca de óleo por quilometragem acumulada, com data, quantidade, tipo, intervalo previsto, custo opcional e observações.
- Próxima troca = km acumulados no lançamento + intervalo informado; restante recalculado conforme novos abastecimentos.
- Outras manutenções registram data, serviço, local, valor, observações e km acumulados no momento do serviço; dias e km decorridos são atualizados automaticamente.
- Investimento em manutenção soma os custos informados de óleo e demais serviços.
- Os dados permanecem no IndexedDB local e são incluídos no backup JSON.
- Alertas de óleo são indicadores de acompanhamento; respeite o manual do fabricante e as condições de uso.
