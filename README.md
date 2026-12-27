# Agrovale — Gestão de Frota de Drones Agrícolas

Sistema do GitHub Pages (conta valeagro), para abrir no navegador
(Chrome do celular): https://valeagro.github.io/gestao-frota-drones/
Repositório: https://github.com/valeagro/gestao-frota-drones

Desenvolvido por Eliabe Araújo • Contato: 74 98806-6444

## Regra de paridade
Toda mudança feita no sistema principal entra também neste repositório,
para o link mostrar o mesmo sistema. Última sincronização: 27/12/2026 (créditos da barra lateral sem meta de baterias e com nome e e-mail completos, sem corte; botão Atualizar banco de dados na barra lateral e em Relatórios (junto de backup/restaurar/limpar; no sistema principal envia o que ficou guardado sem internet), alertas por e-mail para o administrador Eliabe e aviso de redefinição de senha, números dos drones corrigidos para 100023, 100024, 100025 e 100026, inclusive no cadastro já salvo no aparelho; gráfico de ciclos das baterias logo abaixo do resumo escrito, no topo do dashboard; logo sem fundo branco — versão clara direto sobre o verde da sidebar e emblema sem placa no topo; selos de alerta dos menus com fonte menor e barra lateral retraível — botão hambúrguer circular branco para retrair/expandir, só ícones com a contagem do alerta quando retraída, estado salvo no aparelho, no notebook e no celular; botão de retrair/expandir, Visual e Sair da conta menores, com fonte menor; contraste do modo dark corrigido — cards das frentes, Total da Frota e baterias críticas não ficam mais com fundo claro e texto claro por cima).

## O que tem neste pacote
- index.html — O SISTEMA DE VERDADE (não é página de espera), com os
  mesmos menus do sistema principal: Dashboard Executivo (resumo escrito + gráfico de células dos ciclos das baterias logo abaixo dele, no topo, e os cartões por área depois),
  Frota de Drones (foto por modelo + componentes instalados com vida
  útil e histórico de troca), Baterias & Rodízio (registro por foto com
  leitura automática OCR e compressão anti-memória), Almoxarifado &
  Peças, Ocorrências (fluxo piloto relata → patrimônio registra e gera
  o número → manutenção investiga e faz o laudo; fotos da ocorrência
  organizadas no laudo; laudo A4 para salvar/imprimir em PDF; envio por
  WhatsApp), Manutenções & Alertas, Preventiva, Compras e Relatórios e
  alertas (CSV + WhatsApp por área, backup, restaurar dados de um menu por vez ou de todos, limpar dados). Tem ainda
  tela de apresentação com créditos ao abrir e após o login, login com
  conta local do aparelho e botão Sair da conta, gerenciar frentes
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

## Dados da versão do navegador — atenção
A versão do GitHub Pages salva no próprio aparelho (localStorage do
navegador, inclusive as fotos das ocorrências comprimidas e a conta de
login local) e NÃO sincroniza com o banco atual do sistema: o que for
digitado lá fica naquele navegador, e o banco atual segue sendo a fonte
oficial até a migração para o Supabase ser feita e testada
(MIGRACAO-BANCO.md). Publicar não move nem apaga dado nenhum.
O repositório é público (Pages grátis exige isso): os dados iniciais que
já vêm no index.html ficam visíveis para quem abrir o link. Nunca suba
backup de dados, config.json preenchido ou chave service_role.

## Limites honestos desta versão (sem servidor)
- Login é uma trava local do aparelho (senha guardada só como hash);
  não há redefinição de senha por e-mail nem envio de e-mail de alerta
  sem conectar um provedor — os alertas ficam listados em Relatórios.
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
