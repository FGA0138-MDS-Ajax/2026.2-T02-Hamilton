# Sprint 7 - Ajustes finais e apresentação

## 1. Dados

| Título   | Valor                   |
| -------- | ----------------------- |
| Sprint   | 7                       |
| Objetivo | Ajustes finais pós-inspeção, pipeline de CI, responsividade e preparação para apresentação (R22 e R23) |
| Período  | 19/11/2026 a 25/11/2026 |

## 2. Planejamentos e resultados

A Sprint 7 foi dedicada aos ajustes finais e correções decorrentes da inspeção de qualidade de 16/11/2026, à configuração do pipeline automatizado de integração contínua (CI no GitHub Actions) e à consolidação da documentação técnica e relatórios no MkDocs (R22 e R23). A equipe corrigiu os defeitos apontados na inspeção, aprimorou a responsividade da aplicação em dispositivos móveis e finalizou a documentação para a entrega do produto. Conforme a Ata de Reunião 08 (25/11/2026), as correções e os preparativos para a apresentação final foram concluídos com sucesso.

## 3. Requisitos Implementados

O valor esperado de conclusão de cada requisito é de **70%**.

| Requisito | Nome                                              | Taxa de Conclusão |
| --------- | ------------------------------------------------- | ----------------- |
| R22       | Teste e documentação (Débito Técnico – Sprint 6)  | 100%              |
| R23       | Ajustes finais e apresentação                     | 100%              |
| Média     | -                                                 | 100%              |

## 4. Avaliação da qualidade do Software

| Funcionalidade         | Densidade de Defeitos | Valor máximo de defeitos esperado |
| ---------------------- | --------------------- | --------------------------------- |
| Correções pós-inspeção | 0                     | 0,2                               |

**Defeitos encontrados:** nenhum. Os erros apontados na inspeção de qualidade de 16/11/2026 (falha de ausência de template na rejeição de leitura inválida e ajustes em permissões) foram corrigidos e revalidados. A suíte completa de testes foi executada localmente e no pipeline de CI com 100% de aprovação. A densidade é calculada como nº de testes que falharam ÷ nº de testes da funcionalidade; como nenhum teste falhou, o valor é 0.

Usamos os seguintes testes para os cálculos (executados na pasta `colecture/`):

```bash
python manage.py test
```

## 5. Cobertura dos testes

Foram testados **2 dos 2 requisitos da sprint** (1 planejado e 1 débito técnico), resultando em uma cobertura de **100%** dos requisitos testados com um valor mínimo de 100%.

**Critério de cobertura:** um requisito é considerado testado quando está associado a um caso de teste do [roteiro de testes](../visao/testes.md#roteiro-de-testes) cujos testes foram executados e aprovados (resultado previsto igual ao realizado). A cobertura é calculada pela métrica [M3](../visao/metricas.md) (requisitos testados ÷ requisitos implementados).

| Requisito | Caso de teste |
| --------- | ------------- |
| R22 (débito técnico – Sprint 6) | CI automatizada (`.github/workflows/ci.yml`) e suíte de testes por app |
| R23       | [CT07](../visao/testes.md#ct07), suíte de regressão e inspeção visual responsiva |

## 6. Entregas

**Feature: Pipeline de CI e documentação**

- **O que foi feito:** Configuração do workflow do GitHub Actions para execução automatizada da suíte de testes do Django a cada push ou pull request e consolidação da documentação de entregas das sprints no MkDocs.
- **Arquivos/apps:** `.github/workflows/...`, `forums/tests.py`, `docs/sprints/...`
- **Requisito:** R22, R23

**Feature: Ajustes pós-inspeção e responsividade**

- **O que foi feito:** Inclusão das tags de gêneros nos cartões de recomendação de livros e correção de estilos responsivos para títulos e descrições longas em telas móveis nas páginas de busca e fórum.
- **Arquivos/apps:** `main/views.py`, `main/templates/search.html`, `main/static/...`, `communities/static/...`
- **Requisito:** R23

## 7. Análise dos resultados

Comparação dos valores registrados neste relatório com as metas do [plano GQM](../visao/metricas.md):

| Métrica | Meta | Resultado | Situação |
| ------- | ---- | --------- | -------- |
| M1 – Taxa de conclusão | No mínimo 70% | 100% (R22 e R23 concluídos) | Atingida |
| M2 – Densidade de defeitos | No máximo 0,2 | 0 | Atingida |
| M3 – Cobertura de requisitos | 100% | 100% (2 de 2 requisitos testados) | Atingida |

Nenhum [critério de replanejamento](../visao/projeto.md#criterios-de-replanejamento) foi acionado. Com o fechamento da Sprint 7, 100% dos requisitos do produto foram implementados, testados e validados para apresentação final.

