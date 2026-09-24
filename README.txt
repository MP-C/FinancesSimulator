FinSim v4 — Comparador automóvel
================================

Ficheiros
- finsim.html — painel principal com cartão Comparador automóvel.
- planeamentoAutomovel.html — simulador de custos de veículos.
- Os restantes módulos do FinSim v3 mantêm-se incluídos.

Comparador automóvel
- Compara 100% elétrico, híbrido plug-in, híbrido convencional, gasolina e gasóleo.
- Campos editáveis para preço de compra, consumo, combustível/eletricidade, carregamento doméstico/público, seguro, manutenção, pneus, IUC/impostos, inspeção, estacionamento/portagens/outros, entrada, taxa de financiamento e valor residual.
- Calcula custos médios mensais, custo do primeiro ano, custo económico total no horizonte e evolução anual.
- Gráfico de linhas com custo acumulado ao longo do período.
- Exportação Excel com folhas Resumo, Evolução anual e Pressupostos.
- Parâmetros guardados em localStorage na chave finsim.car.v1, incluída na cópia de segurança central.

Metodologia e limitações
- O custo económico total considera o preço integral de aquisição + custos operacionais + juros do financiamento - valor de revenda estimado. O capital financiado não é somado novamente como custo, evitando dupla contagem.
- A depreciação é linear entre o preço de compra e o valor residual definido pelo utilizador.
- O financiamento é estimado por prestação constante e taxa anual nominal/12; apenas os juros entram no custo económico. A entrada é apresentada separadamente como necessidade de capital inicial.
- Valores iniciais são exemplos editáveis, não preços de mercado. Confirmar propostas reais, consumos, seguros, IUC, manutenção e valor de revenda.
- Incentivos fiscais ou benefícios legais não são presumidos automaticamente.
- Chart.js e SheetJS são carregados por CDN; é necessária ligação à Internet para gráfico e exportação Excel.

Instalação
Colocar todos os ficheiros HTML na mesma pasta e publicar a pasta no Cloudflare Pages ou noutro servidor web. Abrir finsim.html.


Correção v4.1 — Comparador automóvel:
- Resultados e gráfico deixam de depender do carregamento de Chart.js; gráfico em SVG nativo.
- Corrigida a fórmula de custo total: preço de compra + custos operacionais + juros - valor de revenda.
- Depreciação é apresentada na tabela anual, mas não é somada novamente ao custo total acumulado.
- Tabela anual discrimina manutenção, pneus, IUC e inspeção.
