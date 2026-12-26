# Agrovale — Gestão de Frota de Drones Agrícolas

Sistema do GitHub Pages (conta valeagro), para abrir no navegador
(Chrome do celular): https://valeagro.github.io/gestao-frota-drones/
Repositório: https://github.com/valeagro/gestao-frota-drones

## O que tem neste pacote
- index.html — O SISTEMA DE VERDADE (não é página de espera): Dashboard,
  Frota, Baterias & Rodízio, Almoxarifado, Manutenções, Preventiva e
  Compras, com registro de bateria por foto (câmera/galeria abrem no Chrome).
  É este arquivo que vai na raiz da branch main do repositório; o Pages
  (Settings -> Pages -> Deploy from a branch -> main -> / root) serve ele
  no link acima. Se o link mostrar só um README, o index.html ainda não
  foi subido para a raiz da main.
- README.md — este arquivo.
- supabase-schema.sql — tabelas + RLS para rodar no SQL Editor do Supabase.
- config.example.json — modelo de configuração (sem valores reais).
- .gitignore — bloqueia config.json, .env e o backup de dados.
- MIGRACAO-BANCO.md — como os dados saem do banco atual para o Supabase.
- dados-backup-*.json — cópia dos dados atuais da frota. Contém dados
  operacionais: NÃO suba este arquivo em repositório público (o .gitignore
  já bloqueia).

## Dados da versão do navegador — atenção
A versão do GitHub Pages salva no próprio aparelho (localStorage do
navegador) e NÃO sincroniza com o banco atual do sistema: o que for
digitado lá fica naquele navegador, e o banco atual segue sendo a fonte
oficial até a migração para o Supabase ser feita e testada
(MIGRACAO-BANCO.md). Publicar não move nem apaga dado nenhum.
O repositório é público (Pages grátis exige isso): os dados iniciais que
já vêm no index.html ficam visíveis para quem abrir o link. Nunca suba
backup de dados, config.json preenchido ou chave service_role.

## Foto da bateria no navegador
Botão "Bateria por foto": câmera e galeria abrem normalmente no Chrome.
A tela "Bateria Inteligente" do controle não mostra serial — selecione
qual bateria é (ou cadastre nova pelo serial da etiqueta), confira os
números na foto (ciclos, tensão, temperatura, corrente) e confirme.
A foto não é enviada nem guardada.
