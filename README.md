# seguranca-dados-pequenas-empresas

Segundo cérebro (Google NotebookLM) sobre **segurança de dados para
pequenas empresas**, alimentado por 5 fontes confiáveis e usado para
gerar materiais de estudo e responder perguntas com citação de fonte.
Projeto do Bootcamp DIO — Desafio "Segundo Cérebro com NotebookLM".

## Tema e Objetivo
Quero aprender como uma pequena empresa pode proteger os dados do negócio
e dos clientes contra ataques, identificando brechas antes que um invasor
as explore.

## Fontes Utilizadas
1. **LGPD – Lei nº 13.709/2018 (Planalto)** — fonte primária e oficial; é
   a lei que rege o tratamento de dados no Brasil, a base jurídica do tema.
   https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
2. **Cartilha de Segurança da Informação (Fecomercio)** — material voltado
   ao comércio e às pequenas empresas, alinhado ao meu público-alvo.
   https://fecomercio.com.br/wp-content/uploads/2026/10/cartilha_da_seguran_a_da_informa_o_conselho_de_tecnologia_da_informa_o.pdf
3. **fsa-protege (guia autoral)** — guia prático que eu criei em trabalho
   acadêmico; foca no fator humano (phishing, engenharia social, senhas),
   princípios que se aplicam a qualquer funcionário.
   https://silvaherbert95-hss.github.io/fsa-protege/#inicio
4. **Vídeo – depoimento de ataque com funcionário cooptado** — caso real e
   verificado; mostra o fator humano e o prejuízo milionário que gerou.
   https://www.youtube.com/watch?v=5kd0SaLuxgc
5. **G1 – ataque hacker ao TJMG** — veículo confiável; caso real recente,
   com consequência concreta (vazamento de processos sigilosos).
   https://g1.globo.com/mg/minas-gerais/noticia/2026/12/02/processos-sigilosos-podem-estar-entre-arquivos-capturados-em-ataque-hacker-ao-tjmg-aponta-relatorio.ghtml

### Critérios para aceitar uma fonte
- **Credibilidade** — tem autoridade reconhecida (lei, órgão, veículo sério)?
- **Relevância / não-redundância** — agrega algo novo ou repete o que outra já cobre?
- **Processável pela ferramenta** — a IA consegue ler (ex.: vídeo com transcrição)?
- **Diversidade de ângulo** — cobre teoria, prática e caso real?
- **Verificação** — confirmei que a fonte é real e verdadeira?

## Diretriz dada ao Notebook
> Você é um assistente especialista em segurança de dados para pequenas
> empresas, baseado apenas nas fontes deste notebook. Cobre a lei (LGPD),
> as boas práticas e o fator humano. Público: dono ou funcionário sem
> conhecimento técnico — linguagem simples. Responda só com base nas
> fontes, cite de qual fonte veio cada resposta, use os casos reais como
> exemplo e aponte a obrigação legal quando a LGPD for relevante.

## Perguntas e Respostas

**P1 — Incidente por funcionário corrompido e defesa legal**
Pergunta: *"O que devo fazer, caso aconteça um incidente, quais as
proteções legais que preciso tomar com base na lei, pra mostrar que um
funcionário meu foi corrompido e não a empresa?"*
Resposta: (1) contenção — revogar credenciais, preservar provas (logs,
câmeras), registrar B.O.; (2) defesa na LGPD — excludente por culpa de
terceiro (Art. 43, III), prestação de contas (Art. 6º, X), dosimetria
(Art. 52); (3) comunicar a ANPD (Art. 48), justa causa e direito de
regresso (Art. 42, §4º).
*Fontes citadas: LGPD, vídeo do depoimento, fsa-protege, Cartilha Fecomercio.*

![Pergunta 1](pergunta_1_incidente_e_lgpd.png)

**P2 — Prevenção contra infecção da rede por funcionários**
Pergunta: *"Quais as medidas que devo executar na empresa pra que não
aconteça de um funcionário infectar a rede?"*
Resposta: (1) bloqueios técnicos — proibir instalação de programas,
bloquear sites de risco, restringir pen drives, antivírus/firewall/
antispam atualizados; (2) fator humano — treinamento anti-phishing, senha
forte + 2FA, encerrar sessão; (3) regulamento interno com aviso de
monitoramento.
*Fontes citadas: Cartilha Fecomercio, fsa-protege.*

![Pergunta 2](pergunta_2_prevencao_infeccao_rede.png)

**P3 — Deveres da empresa no tratamento de dados (LGPD)**
Pergunta: *"Com base na LGPD, quais são os deveres da minha empresa no
tratamento dos dados?"*
Resposta: respeitar os princípios do Art. 6º; ter base legal (Art. 7º);
atender os direitos do titular em até 15 dias (Art. 18); manter registro
das operações (Art. 37); indicar um Encarregado/DPO (Art. 41); segurança
desde a concepção (Art. 46/47); comunicar incidentes à ANPD (Art. 48);
programa de governança (Art. 50).
*Fonte citada: LGPD.*

![Pergunta 3](pergunta_3_deveres_empresa_lgpd.png)

## Materiais Gerados (Estúdio do NotebookLM)
- **Mapa mental** — organizou o tema em 5 pilares a partir das 5 fontes:
   ![Mapa mental](NotebookLM_Mind_Map.png)
- **Apresentação executiva "Escudo Corporativo para PMEs"** — [apresentacao-pmes.pdf](apresentacao-pmes.pdf)

## Link do Notebook
https://notebook.google.com/notebook/01106881-a451-462b-9921-af2acfc5cd16
