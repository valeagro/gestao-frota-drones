# Agrovale — Gestão de Frota de Drones Agrícolas

Sistema do GitHub Pages (conta valeagro), para abrir no navegador
(Chrome do celular): https://valeagro.github.io/gestao-frota-drones/
Repositório: https://github.com/valeagro/gestao-frota-drones

Desenvolvido por Eliabe Araújo • Contato: 74 98806-6444

## Regra de paridade
Toda mudança feita no sistema principal entra também neste repositório,
para o link mostrar o mesmo sistema. Última sincronização: 01/01/2027 (telas de login e cadastro separadas — sair da conta volta sempre à tela de login, com e-mail preenchido, e há caminho de ida e volta entre "Entrar" e "Criar conta"; antes, aparelho sem conta local caía só no cadastro. Antes, no mesmo dia: sincronização automática sem janela de conexão — o login conecta ao banco igual ao ERP e cada alteração sobe na hora, celular e notebook com os mesmos dados; cadastro de modelos de drone com foto, aparecendo em catálogo, cadastro de drones, peças e filtros; requisição de compras em PDF A4 profissional com logo, tabela, totais e assinaturas, sem print de tela. Antes, 30/12/2026: correção da tela em branco ao abrir: tela de carregamento embutida com botão de recarregar se demorar, fontes sem bloquear a abertura, pacote do GitHub fora do carregamento inicial do sistema principal e proteção contra cópia local antiga; na versão do link, fundo da apresentação embutido e fontes sem bloquear. Antes, no mesmo dia: layout da home e do celular menos poluído: alerta só com os 3 itens mais críticos clicáveis e o resto atrás de "+N outros" expansível; 4 cartões principais grandes — Frota, Baterias, Pendências (ocorrências, manutenções e preventiva juntas) e Compras — com status dito uma vez e frota no agregado, sem listar drone por drone, e Almoxarifado/Relatórios compactos; no celular, barra inferior com 5 itens — Início, Frota, Baterias, Ocorrências e Menu — selos de pendência só nela e Visual/Sair só na gaveta do Menu; resumo da home, gráfico de baterias no topo, barra lateral retraível e dados/regras intactos. Antes, 27/12/2026: créditos da barra lateral sem meta de baterias e com nome e e-mail completos, sem corte; botão Atualizar banco de dados na barra lateral e em Relatórios (junto de backup/restaurar/limpar; no sistema principal envia o que ficou guardado sem internet), alertas por e-mail para o administrador Eliabe e aviso de redefinição de senha, números dos drones corrigidos para 100023, 100024, 100025 e 100026, inclusive no cadastro já salvo no aparelho; gráfico de ciclos das baterias logo abaixo do resumo escrito, no topo do dashboard; logo sem fundo branco — versão clara direto sobre o verde da sidebar e emblema sem placa no topo; selos de alerta dos menus com fonte menor e barra lateral retraível — botão hambúrguer circular branco para retrair/expandir, só ícones com a contagem do alerta quando retraída, estado salvo no aparelho, no notebook e no celular; botão de retrair/expandir, Visual e Sair da conta menores, com fonte menor; contraste do modo dark corrigido — cards das frentes, Total da Frota e baterias críticas não ficam mais com fundo claro e texto claro por cima).

## O que tem neste pacote
- index.html — O SISTEMA DE VERDADE (não é página de espera), com os
  mesmos menus do sistema principal: Dashboard Executivo (alerta com 3 itens clicáveis + "+N outros", gráfico de células dos ciclos das baterias logo abaixo do resumo, no topo, 4 cartões principais grandes e o resto compacto; no celular, barra inferior de 5 itens com selos só nela),
  Frota de Drones (catálogo de modelos com cadastro de modelo novo com
  foto, foto por modelo + componentes instalados com vida útil e
  histórico de troca), Baterias & Rodízio (registro por foto com
  leitura automática OCR e compressão anti-memória), Almoxarifado &
  Peças, Ocorrências (fluxo piloto relata → patrimônio registra e gera
  o número → manutenção investiga e faz o laudo; fotos da ocorrência
  organizadas no laudo; laudo A4 para salvar/imprimir em PDF; envio por
  WhatsApp), Manutenções & Alertas, Preventiva, Compras (requisição em
  PDF A4 profissional: cabeçalho/logo, tabela código/descrição/modelo/
  qtd/prioridade, totais e assinaturas) e Relatórios e
  alertas (CSV + WhatsApp por área, backup, restaurar dados de um menu por vez ou de todos, limpar dados). Tem ainda
  tela de apresentação com créditos ao abrir e após o login, telas separadas de login e cadastro (sair da conta volta ao login),
  login no banco (Supabase Auth) que sincroniza celular e notebook + conta local
  de reserva offline e botão Sair da conta, gerenciar frentes
  (criar, renomear e remover, com meta de 10 baterias saudáveis por
  frente) e botão Visual (claro/escuro + paletas).
  É este arquivo que vai na raiz da branch main do repositório; o Pages
  (Settings -> Pages -> Deploy from a branch -> main -> / root) serve ele
  no link acima. Se o link mostrar só um README, o index.html ainda não
  foi subido para a raiz da main.
- README.md — este arquivo.
- supabase-schema.sql — tabelas + RLS para rodar no SQL Editor do Supabase
  (inclui ocorrências, fotos, componentes e frentes).
- config.example.json — modelo de configuração (sem valores reais).
- .gitignore — bloqueia config.json, .env e o backup de dados.
- MIGRACAO-BANCO.md — como os dados saem do banco atual para o Supabase.
- dados-backup-*.json — cópia dos dados atuais da frota. Contém dados
  operacionais: NÃO suba este arquivo em repositório público (o .gitignore
  já bloqueia).

## Dados e sincronização entre aparelhos
A versão do GitHub Pages salva no aparelho (localStorage, inclusive as
fotos comprimidas) para funcionar offline E sincroniza com o banco
Supabase: cada alteração sobe sozinha na mesma hora e os outros
aparelhos buscam ao abrir, ao voltar para a aba, de 20 em 20 segundos
ou no botão Atualizar banco de dados. Não há janela de conexão: o
próprio login (e-mail e senha, Supabase Auth) conecta o aparelho ao
banco, igual ao ERP, e a sessão renova sozinha — entrou uma vez,
sincroniza para sempre sem pedir senha de novo. Aparelho que entrou só
pela conta local mostra um aviso fixo no topo com o botão "Entrar e
conectar"; sem entrar, o status avisa "só neste aparelho" e nada sobe. Se os dois
aparelhos alterarem sem sincronizar, o sistema pergunta qual versão
vale e guarda cópia reserva da versão local — nunca sobrescreve em
silêncio. Primeira entrada depois desta atualização: abre primeiro no
aparelho com as alterações mais recentes e entra com e-mail e senha
(ele envia a versão dele para o banco); só depois entra no outro
aparelho, que busca a versão nova sozinho. O banco do sistema principal
(Space) continua separado do Supabase (MIGRACAO-BANCO.md); publicar
não move nem apaga dado nenhum.
O repositório é público (Pages grátis exige isso): os dados iniciais que
já vêm no index.html ficam visíveis para quem abrir o link. Nunca suba
backup de dados, config.json preenchido ou chave service_role.

## Limites honestos desta versão (sem servidor)
- O login sincroniza pelo Supabase Auth; a conta local do aparelho
  (senha só como hash) é a reserva para entrar sem internet. Sem
  entrar com e-mail e senha, os dados ficam só no aparelho. Envio de e-mail de
  alerta continua dependendo de provedor — os alertas ficam listados
  em Relatórios.
- A prévia de laudo com IA do sistema principal não roda aqui; o laudo
  é montado só com os dados registrados, para revisão do gestor.
- O PDF do laudo sai pela impressão do navegador (Salvar como PDF),
  com as fotos organizadas por categoria.

## Foto da bateria no navegador
No menu Baterias & Rodízio, botão "Bateria por foto": câmera e galeria
abrem normalmente no Chrome, a foto é comprimida antes de processar
(sem erro de pouca memória) e a tela "Bateria Inteligente" é lida
automaticamente (OCR local), preenchendo ciclos, tensão, temperatura e
corrente para conferência antes de salvar. A tela não mostra serial —
selecione qual bateria é (ou cadastre nova pelo serial da etiqueta).
A foto da bateria não é enviada nem guardada.
