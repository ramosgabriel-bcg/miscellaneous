# Viagem Indochina

Guia da viagem de 25/12/2026 a 24/01/2027 por Tailândia, Laos, Camboja e Vietnã: visão geral,
calendário, países e cidades, roteiro dia a dia, principais atrações, voos e transfers, hotéis e
orientações gerais. É um site estático: não tem servidor, login nem etapa de compilação.

Esta pasta contém **somente os arquivos do site**: `index.html`, `creditos.html`, `img/` (fotos em
WebP), `docs/` (comprovantes de voo **cifrados**, ver abaixo), `imagens-manifest.json`,
`CREDITOS_IMAGENS.md`, este `README.md` e `.nojekyll`. Publique apenas o conteúdo desta pasta.

## Ver no computador

Abra um terminal **dentro desta pasta** e rode:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Depois acesse <http://127.0.0.1:8000/>. Para encerrar, use Ctrl+C no terminal. Abrir o `index.html`
com dois cliques também funciona na maioria dos navegadores, mas o servidor local reproduz melhor o
comportamento de um site publicado.

Links diretos úteis: `#voos-resumo` (tabela dos voos, com localizadores e PDFs), `#dia-12`,
`#trecho-04`, `#trecho-11`, `#hotel-chiang-mai`, `#atr-kuang-si`, `#voos-bagagem`. Cada link abre a aba certa, revela o item, limpa filtros que o escondam e funciona
ao recarregar e com Voltar/Avançar.

## Onde editar os dados

Todo o conteúdo da viagem fica num único bloco, `<script id="dados-viagem">`, dentro do
`index.html`, no objeto `window.VIAGEM`. O bloco é **JSON estrito**: aspas duplas, sem vírgula
depois do último item. Um erro de sintaxe deixa a página em branco.

| Coleção | O que guarda |
|---|---|
| `meta` | título, descrição, avisos (`atencao`), notas de transporte, foto de capa (`capa`), fusos dos aeroportos (`aeroportos`) |
| `dias` | os 31 dias: resumo, períodos, notas, pendências e foto do dia (`foto`) |
| `estadias` | os 9 hotéis, com cada noite e seu status |
| `transportes` | os 11 deslocamentos (`trecho-01` a `trecho-11`) |
| `atracoes`, `atividades` | o que fazer em cada lugar e em que dia |
| `imagens`, `galeria` | registro de fotos e ordem do acervo visual |
| `comprovantes` | lista dos PDFs cifrados de cada trecho e o bloco cifrado dos localizadores |

**Status.** Passeios usam `Pago`, `Reservado`, `Programado`, `Em negociação`, `Em cotação`,
`A contratar`, `A definir` e `Livre`. "Programado" quer dizer que o passeio está no programa
anotado pelo grupo, sem afirmar que foi reservado ou pago. Traslados de aeroporto usam `Pago`,
`Contratado`, `Reservado`, `A contratar` e `A definir`.

**Voos.** Cada trecho aéreo tem `segmentos`: número do voo, companhia, origem e destino com data,
hora local e terminal (`null` quando o comprovante não mostra). Também tem `conexoes`, `evidencia`
(documento, abrangência, situação, pagamento, verificação ao vivo) e `bagagem` (somente o que o
comprovante mostra). As durações são **calculadas com os fusos** de `meta.aeroportos`, nunca
subtraindo relógios de aeroportos diferentes. Ao mudar um horário, recalcule a duração e a conexão.
Os horários seguem os comprovantes consultados em 24/12/2026. Dois mudaram em relação ao que o
grupo tinha anotado: o FD614 de 05/01 sai de Bangkok às 16:05 e pousa em Siem Reap às 17:10, e o
VN1549 de 13/01 sai de Hanói às 19:55.

## Comprovantes e localizadores, protegidos por senha

Na aba **Voos e transfers**, a tabela "Resumo dos voos" e os detalhes de cada trecho têm botões
para abrir ou baixar o PDF do comprovante e um cadeado no lugar do localizador. Os dois pedem a
**senha numérica do grupo**, uma vez em cada aparelho.

- Os 10 PDFs dos voos regionais ficam em `docs/`, cifrados com AES-256-GCM. A chave sai da senha
  por PBKDF2-SHA-256, com 600.000 iterações. Os localizadores ficam num bloco cifrado dentro do
  `index.html`. Tudo é decifrado no navegador de quem digita a senha; nada é enviado a servidor.
- A senha **não está em nenhum arquivo** desta pasta. Com "Lembrar neste aparelho", o navegador
  guarda a chave derivada, nunca a senha; o botão **Bloquear** apaga essa chave.
- Os bilhetes da Emirates (trechos 1 e 11) são individuais e não estão no site.
- **Limite desta proteção:** uma senha de 4 dígitos tem só 10.000 combinações. Quem baixar os
  arquivos de um endereço público consegue testar todas em pouco tempo. A senha evita a leitura
  casual, mas não substitui um endereço privado. Os PDFs trazem nomes de passageiros e códigos de
  reserva: divulgue o endereço só para o grupo.
- Para trocar a senha ou um PDF, é preciso cifrar tudo de novo com o script de manutenção do
  projeto de trabalho, que fica fora desta pasta. **Nunca coloque aqui um PDF original**, uma
  planilha ou qualquer arquivo com dados pessoais em claro.

## Fotos e créditos

`V.imagens`, no `index.html`, é a fonte única dos dados de cada foto: arquivo, variantes de
800 px, dimensões, texto alternativo, legenda, ponto de foco, autor, licença, página de origem e
modificações. O `imagens-manifest.json`, o `CREDITOS_IMAGENS.md` e o `creditos.html` são gerados a
partir dele. Para trocar ou acrescentar uma foto:

1. Salve o arquivo em `img/` como WebP (cerca de 1600 px de largura, mais uma variante de 800 px).
2. Crie ou atualize o registro em `V.imagens` com `src`, `width`, `height`, `alt`, `titulo`, `foco` e
   os campos de crédito. Para fotos de terceiros, informe autor, licença, link da licença, página
   de origem e data da verificação.
3. Ligue a foto onde ela aparece: `cidades[].imagem`, `atracoes[].imagens`, `dias[].foto`,
   `meta.capa`, uma parada do transfer (`programa[].imagem`) e a `galeria`.
4. Gere de novo o manifesto e as páginas de créditos com o script de manutenção do projeto de
   trabalho, ou atualize os três arquivos à mão, mantendo-os iguais.

Situação dos direitos: **16 fotos** vêm do Wikimedia Commons e tiveram autor e licença conferidos
na página de cada arquivo (CC BY 2.0/4.0 ou CC BY-SA 3.0/4.0, com atribuição obrigatória). As **28 fotos do acervo anterior e
as 4 fotos enviadas pelo usuário não têm autoria nem direitos documentados**. A coleção não está
declarada liberada para publicação; veja `creditos.html`.

## Pendências reais

- **Voos:** as reservas da AirAsia (30/12, 05/01 e 21/01) têm só 7 kg de bagagem de mão por
  pessoa; quem for despachar mala precisa comprar a franquia antes. Na conexão de 05/01 em Bangkok
  Don Mueang (5h20), confirmar trânsito, imigração e despacho da bagagem. Em 17/01 os horários e
  terminais em Ho Chi Minh (SGN) não constam no comprovante, e o grupo anotou conferir a hora do
  voo no app da Vietnam Airlines. As franquias da Lao Airlines e da VietJet não aparecem nos
  comprovantes. A situação dos voos no dia não foi conferida com as companhias.
- **Traslados de aeroporto ainda a contratar:** Luang Prabang (chegada em 03/01 e saída em 05/01),
  saída de Siem Reap (08/01), Hanói e Hue (13/01), Hoi An → Danang (17/01) e saída de Phuket
  (21/01). Quatro traslados não aparecem nas anotações do grupo e estão como "a definir".
- **Passeios:** Phi Phi (20/01) ainda precisa ser contratado; a baía de Phang Nga (18/01) está
  reservada, mas não contratada; Chiang Rai (02/01) está em negociação; Doi Inthanon (01/01) e os
  passeios de Hanói (10/01) ficaram para contratar pelo GetYourGuide; a Vila do Incenso (12/01)
  ainda precisa de contratação. Em Angkor, confirmar se os US$ 132 anotados (guia + passe) são por
  pessoa e se cobrem os dois dias.
- **Transfer de 14/01:** saída às 07:00, pelas anotações do grupo. Confirmar no voucher o local da
  coleta, a capacidade para 10 pessoas com malas, o ingresso das Montanhas de Mármore e negociar o
  desembarque no hotel de Hoi An. Uma foto pública de agosto de 2024 descreve a Torre Cham de Phu
  Dien como fechada à visitação.
- **Hotel de Hanói:** as anotações falam em uma reserva negociada com o Le Premier até 13/01;
  avisar isso no check-in.
- **Fotos:** autoria e direitos das 32 fotos sem documentação.

Versão 15, atualizada em 24/12/2026; a foto das ilhas Similan entrou em 25/12/2026. Reservas, horários e regras de entrada mudam: valem sempre os
bilhetes, as confirmações e os portais oficiais.
