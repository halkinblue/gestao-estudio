# Gestão do Estúdio

Sistema de gestão para estúdios, academias e studios de treino: vendas, planos, clientes, estoque, agenda, cobrança pelo WhatsApp, relatórios e rede de unidades. Roda no Windows, com banco de dados incluído, e pode ser usado no celular pelo Wi-Fi.

**Versão atual: 1.14.0**

## Baixar e instalar

1. Baixe o **Instalar-Gestao-do-Estudio.exe** na [página da versão mais recente](https://github.com/halkinblue/gestao-estudio/releases/latest).
2. Dê dois cliques. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**.
3. Siga as telas: nome do negócio, administrador, serviços e backup.

**Já usa o sistema?** Rode o instalador novo normalmente: ele atualiza e mantém todos os dados. A partir da 1.7.0, o próprio sistema avisa quando houver versão nova e atualiza com o botão **Atualizar agora**.

## Novidades da versão 1.14.0

- Débito automático pelo Mercado Pago, em dois modos: gratuito (só marca na ficha que o aluno paga no automático) e integrado pela API (o sistema cria a assinatura no cartão do aluno, manda o link, confere a cada 30 minutos e marca sozinho o que foi pago, quitando a pendência ou renovando o plano).
- Pausar, reativar e cancelar o débito pela ficha; ao cancelar uma assinatura, o sistema pergunta se cancela também o débito.
- Nova tela Integrações (administrador): chave do Mercado Pago com teste de conexão, Pix fixo, configuração do WhatsApp e informações de atualização.
- Forma de pagamento "Mercado Pago (automático)".
- Ajuda com o passo a passo para pegar a chave de acesso do Mercado Pago.

## Novidades da versão 1.13.0

- Avaliação física na ficha do aluno: peso, altura, % de gordura (digitado), massa magra e massa gorda em kg, IMC, 10 circunferências e fotos de frente, lado e costas, com gráficos de evolução.
- PDF de evolução com a logo, tabela antes × agora com a diferença, gráficos e fotos lado a lado.
- Anamnese com PAR-Q (7 perguntas) e perguntas extras que o administrador edita. Resposta "sim" gera aviso na ficha e ao montar o treino.
- Termo de responsabilidade com texto editável: imprimir para assinar no papel ou assinar com o dedo no celular/tablet.
- Horários fixos: grade semanal com vagas por horário, definida pelo administrador ou professor, e os alunos de cada horário na Agenda.
- Cobrança com Pix fixo (código QR e copia e cola, sem taxa) nos pagamentos pendentes, e "Baixar PDF" no recibo e na cobrança.
- Avaliação, anamnese e fotos são vistas só pelo administrador e pelo professor.

## Novidades da versão 1.12.1

- O aviso de versão nova aparece sozinho: o sistema confere ao ligar, a cada 6 horas e quando o administrador abre o Início.
- Botão **"⟳ Verificar atualizações"** no rodapé do menu, para conferir na hora.
- Quem está na 1.11.0 ou 1.12.0: para o primeiro aviso aparecer, clique uma vez em "Verificar atualizações" (a partir da 1.12.1) ou abra `http://localhost:3210/api/atualizacao?conferir=1` logado como administrador e volte ao Início.

## Novidades da versão 1.12.0

- O sistema **começa sempre limpo**: não existem mais dados de exemplo. Cada estúdio cadastra os próprios clientes, serviços e produtos.
- **42 exercícios novos** com animação e dica de execução, entre eles adutora, cadeira flexora, panturrilha sentado, hack, agachamento sumô, supino declinado, voador, puxada triângulo, remada cavalinho, rosca Scott, tríceps testa e tríceps corda. Agora são 87. Exercícios que o estúdio já tinha cadastrado com o mesmo nome não são duplicados: só ganham a animação.
- Primeira **atualização leve**: quem já tem a 1.11.0 atualiza pelo "Atualizar agora" em poucos segundos.

## Novidades da versão 1.11.0

- **Ajuda dentro do sistema:** item "Ajuda" no menu, com busca, passo a passo de cada tela e perguntas comuns. Em toda tela, o botão **?** abre a explicação dela. Vendedor e professor veem só o que podem fazer.
- **Serviços** (planos mensais e serviços avulsos) separados de **Produtos e estoque**.
- **Unidade de medida** nos produtos (unidade, quilo, grama, litro, mililitro, metro, caixa, pacote, par, dose); tamanho e cor são opcionais.
- **Excluir** serviço ou produto: se nunca foi vendido, é apagado; se já foi, sai das listas e o histórico continua.
- **Atualizações leves:** a partir desta versão, o "Atualizar agora" baixa só o que mudou e volta em segundos. Se a versão nova não ligar, o sistema volta sozinho para a anterior.
- Correção: o botão "Atualizar agora" não respondia ao clique.

## Novidades da versão 1.10.0

- **Como fazer cada exercício:** os exercícios que vêm com o sistema agora têm animação e uma dica de execução. Toque em "ver como fazer" no treino.
- **Vídeo do YouTube:** cole o link no exercício e o vídeo toca dentro do sistema.
- **Seu próprio vídeo:** o administrador pode anexar um GIF, foto ou vídeo curto (até 5 MB) gravado no estúdio. Ele aparece no lugar da animação padrão e entra no backup.
- O treino enviado pelo WhatsApp leva o link do vídeo.

As animações padrão foram feitas a partir das fotos do [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (domínio público).

## Novidades da versão 1.9.0

- **Treinos:** monte o treino de cada aluno com divisões (A, B, C…), séries, repetições, carga, descanso e observação. Imprima ou envie pelo WhatsApp.
- **Modelos de treino:** um treino pronto para copiar para vários alunos.
- **Perfil Professor:** monta e altera treinos. Para apagar um treino ou mudar a lista de exercícios, faz um pedido ao administrador.
- **Pedidos ao administrador:** só o administrador vê, aprova ou recusa. Tudo fica registrado na Auditoria.
- Correção: impressão de páginas do sistema não sai mais espremida.

## Novidades da versão 1.8.0

- **Manter conectado** neste aparelho por 30 dias: o login não cai mais quando o computador reinicia.
- **Aparelhos conectados:** veja e desconecte celulares e computadores na tela Usuários.
- **Aviso de endereço mudado:** quando o endereço do computador na rede muda, o sistema avisa e ensina a fixá-lo no roteador.
- **Desligar o sistema** pelo próprio sistema (administrador).

## Correções da versão 1.7.1

- A instalação não fica mais parada na etapa "Preparando o banco de dados".
- O sistema liga sem abrir janelas de comando.
- Se uma instalação for interrompida, rodar o instalador de novo continua de onde parou.

## Novidades da versão 1.7.0

- **Agenda e turmas:** vagas por turma, dias da semana, presença e faltas, remarcação e avisos prontos para o WhatsApp do aluno.
- **Pedidos pelo WhatsApp:** cole a mensagem do cliente e o sistema entende o pedido (planos e produtos), calcula o valor e prepara a resposta com a chave PIX. A venda é concluída na tela Nova venda, já preenchida.
- **Leitura com inteligência artificial (opcional):** com uma chave do Google Gemini, entende frases mais soltas. Os valores são sempre calculados pelo sistema.
- **Atualização automática** com um clique, com conferência de segurança do arquivo.

## Principais recursos

- Planos mensal a anual com desconto, Dupla, desconto na hora e parcelamento em até 12x com juros da maquininha
- Estoque com tamanho e cor, entrada de mercadoria e aviso de estoque baixo
- Início com os números do dia e lista "Para cobrar" com cobrança pelo WhatsApp
- Recibos para imprimir ou enviar pelo WhatsApp
- Treinos dos alunos com modelos, perfil Professor e pedidos ao administrador
- Relatórios, despesas e lucro, rede de unidades (matriz e filiais)
- Backup criptografado no Google Drive e mudança de computador pelo instalador
- Modo noturno, logo e cores do negócio, uso no celular com ícone na tela inicial

## Histórico de versões

As versões e seus instaladores ficam na página [Releases](https://github.com/halkinblue/gestao-estudio/releases).
