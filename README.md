# Unpolish

Skill para Claude que tira a cara de IA de textos em português. Ela reescreve legenda, post, e-mail ou roteiro até soar como gente, sem mudar nenhum fato, e dá uma nota de 0 a 50 para o resultado.

*English: Unpolish is a Claude skill that rewrites Portuguese (mainly Brazilian) text so it stops reading like AI output. It keeps every fact, scores the result from 0 to 50, and rewrites again when the score is below 35. It builds on [humanizer](https://github.com/blader/humanizer) and [stop-slop](https://github.com/hardikpandya/stop-slop), both MIT.*

**Antes:**
> No mundo acelerado de hoje, a inteligência artificial não é apenas uma ferramenta: é uma verdadeira revolução que vai transformar a forma como trabalhamos.

**Depois:**
> Uso IA todo dia para escrever roteiro. Economizo umas duas horas.

## Por que existe

As duas melhores skills desse tipo foram escritas para inglês. Em português os vícios mudam de cara: "vale ressaltar", "potencializar", "não se trata de X, mas de Y", travessão a cada frase. A Unpolish junta as regras das duas, troca os exemplos por expressões que aparecem em texto brasileiro e mantém a nota de cinco critérios da stop-slop.

## Instalação

### Claude Code

```text
/plugin marketplace add guilherme-ads/unpolish
/plugin install unpolish@unpolish
```

Se preferir o Skills CLI:

```bash
npx skills add guilherme-ads/unpolish --global --agent claude-code
```

Tire o `--global` para instalar só no projeto atual.

### Claude.ai e Claude Desktop

1. Baixe este repositório como ZIP (**Code → Download ZIP**).
2. No Claude, abra **Personalizar → Skills** (Customize → Skills).
3. Clique em **+**, depois **Criar skill → Enviar uma skill**, e escolha o ZIP.
4. Ative a skill na lista.

Passo a passo oficial: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Outros agentes

Copie o `SKILL.md` para a pasta de skills do seu agente, ou cole o conteúdo nas instruções do projeto.

## Como usar

No Claude Code, chame pelo nome:

```
/unpolish

[cole o texto aqui]
```

Em qualquer lugar, dá para pedir em português comum: "passa esse texto no unpolish", "tira a cara de IA dessa legenda", "humaniza esse e-mail".

Para um arquivo, diga o caminho: "passa o unpolish em posts/lancamento.md". A skill edita o arquivo e resume o que mudou.

Se quiser só o diagnóstico, peça "só avalia". Você recebe a nota de cada critério e a lista de vícios, sem reescrita.

## O que ela corrige

- **Pigarro e enfeite:** aberturas como "No mundo de hoje", muletas como "vale ressaltar", palavras infladas como "revolucionário" e "alavancar", sobras de chatbot como "Espero ter ajudado".
- **Estruturas clichês:** "Não é só X, é Y", listas do tipo "Sem X. Sem Y. Sem Z.", pergunta retórica seguida da resposta, trios por hábito, voz passiva.
- **Forma:** travessão, negrito e emoji usados como enfeite, frases todas do mesmo tamanho.

Texto que já é informal fica como está. Citações e as gírias do autor também.

## Nota

Cada critério vale de 1 a 10:

| Critério | Pergunta |
|---|---|
| Direção | Vai direto ao ponto? |
| Ritmo | As frases variam de forma natural? |
| Confiança | Afirma sem rodeio nem exagero? |
| Autenticidade | Parece uma pessoa específica escrevendo? |
| Densidade | Cada frase traz informação? |

Abaixo de 35, a skill reescreve antes de entregar.

## Estrutura

```
unpolish/
├── SKILL.md                 # instruções da skill
├── .claude-plugin/          # manifesto para instalar como plugin
├── README.md
├── CHANGELOG.md
├── THIRD_PARTY_NOTICES.md   # licenças das skills de origem
└── LICENSE
```

## Créditos

A Unpolish é derivada de duas skills abertas:

- [humanizer](https://github.com/blader/humanizer), de Siqi Chen (blader). Licença MIT.
- [stop-slop](https://github.com/hardikpandya/stop-slop), de [Hardik Pandya](https://hvpandya.com). Licença MIT. A nota de cinco critérios vem daqui.

Parte dos padrões vem da página [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), que os editores da Wikipédia usam para achar texto gerado por IA. As licenças originais estão em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
