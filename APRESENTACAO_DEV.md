# Carteira de Cobrança, Leo Madeiras Mato Grosso
Briefing para o desenvolvedor

## 1. O que é
Sistema interno de gestão da carteira de cobrança (boleto, cheque, caderneta, renegociação, chargeback), com CRM de acionamentos, módulo de negociação com alçadas e painel jurídico. Usado pela equipe de cobrança e pela supervisão. Substituiu o controle em planilhas.

## 2. Arquitetura
| Peça | Descrição |
|---|---|
| `index.html` | Carteira inteira (HTML, CSS e JS em um arquivo, ~690 KB). Tema, logo e módulo de Negociação embutidos. |
| `juridico.html` | Painel jurídico, aberto em `iframe` dentro da carteira. Usa login e tema do pai. |
| API `carteira-api` | Cloudflare Worker com banco D1 `carteira-cobranca`. |
| Site | Worker de arquivos estáticos. |
| Código | Repositório `nfefesilva-prog/carteira-cobranca`. |

**Publicação:** o Cloudflare substitui o site inteiro a cada envio. Subir sempre `index.html` e `juridico.html` juntos. Hoje o envio é manual.

## 3. API e banco
- `GET /api/<tabela>` lista, `POST` faz upsert por `_uid`, `DELETE /api/<tabela>/<_uid>` apaga.
- Só tabelas da lista `TABLES` do Worker. As colunas do D1 são fixas: campo inexistente gera erro 500. Boolean vira 0/1, string vazia vira NULL.
- Tabelas: `boleto`, `cheque`, `caderneta`, `renegociacao`, `chargeback`, `cobrancas`, `jur_processos`, `jur_historico`, `jur_pagamentos`, `jur_custas`, `neg_propostas`, `neg_config`.
- Resiliência: `sbSave`/`sbDel` com 3 tentativas e fila local (`leoOutbox_v1`) se a rede cair.

## 4. Usuários e perfis
Login por nome, sem senha. Perfis: `admin`, `editor`, `cobradora`. Jurídico só para Nara, Kelly e Paulo. Indicadores, Fechamento e Configurações da Negociação só admin.

## 5. Regras de negócio que não estão óbvias no código
- Não existe "a vencer": só se trabalha o vencido.
- Total em aberto = Boleto + Cheque + Caderneta + Chargeback. Fora do total: Máquina Jurídico e saldo da Renegociação (evita duplicar).
- Juros de mora: 6% ao mês, proporcional aos dias de atraso (`calcJuros`).
- CRM: "não atendeu" e "sem contato" contam como acionados e continuam na fila do dia.
- Atribuição "MÁQUINA JURÍDICO" fica fora de cobrança, indicadores e fechamento (`ehMaqJur`).
- Filtro Ano/Mês da Visão Geral vale só para ela (`_gsF`).
- Negociação: alçada por nível (Cobradora, Supervisão, Coordenação). Fora da alçada vai para aprovação, e ninguém aprova a própria proposta. Gerar acordo cria o registro em Renegociação.

## 6. Mapa do código (`index.html`)
Dados/API: `loadAll`, `sbSave`, `sbDel`, `upsert`. Navegação: `showTab`, `MENU`. Visão Geral: `renderGestao`, `renderDashboard`. CRM: `renderCRM`, `acionarCliente`. Negociação: funções `neg*`. Tema: tokens em `<style id="tema-global">`.

## 7. Riscos e pendências (por prioridade)
1. **A API não tem autenticação.** Qualquer pessoa com a URL lê e grava os dados de devedores (LGPD). Permissões são só da interface.
2. **Segredos expostos** em arquivo antigo (chave do Supabase, segredo JWT, senhas iniciais). Trocar tudo e desligar o Supabase e o Worker `leo-juridico`.
3. **Login com nome, sobrenome e PIN de 4 dígitos**, com token assinado no Worker, bloqueio após 5 erros, troca no primeiro acesso e tela de usuários. Desenho completo já levantado, implantação em etapas para não travar ninguém.
4. Parâmetros provisórios da Negociação (alçadas, modelos de confissão e notificação) aguardando o POP de cobrança.
5. Funcionalidade de IA e Visão 360 a detalhar. Se usar a API da Anthropic, a chave fica no Worker, nunca no navegador.
6. Publicação automática pelo GitHub e separação do arquivo único em módulos (opcionais).

## 8. O que se espera do desenvolvedor
(preencher: ex. segurança da API e login primeiro, depois novas funcionalidades)

## 9. Demonstração sugerida
Importar Excel (boleto) > ver na Visão Geral > acionar no CRM > negociar > gerar acordo > conferir na Renegociação > exportar.
