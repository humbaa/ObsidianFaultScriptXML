# Obsidian Fault Script — Configuração para Notepad++

Este repositório reúne a configuração completa de suporte à linguagem **Obsidian Fault Script** (extensão `.ofs`) para o **Notepad++**. O pacote integra três definições XML complementares que cobrem o realce de sintaxe em tema escuro (`UserLang` v2.1), a listagem hierárquica de contêineres e funções (`functionList`) e o preenchimento automático com dicas de parâmetros e tipos de retorno (`AutoComplete`).

---

## 1. Arquitetura dos Três Arquivos de Configuração

O suporte à linguagem no Notepad++ é dividido em três arquivos XML independentes, cada um responsável por uma camada específica de edição e navegação de código. Juntos, eles garantem consistência visual, reconhecimento estrutural e assistência de digitação sensível a maiúsculas e minúsculas (`caseIgnored="no"` / `ignoreCase="no"`).

| Componente | Elemento Raiz | Identificador / Escopo | Função no Notepad++ |
| :--- | :--- | :--- | :--- |
| **Sintaxe Obsidian Fault** | `<UserLang name="Obsidian Fault Script" ext="ofs" udlVersion="2.1">` | Extensão `.ofs` | Realce léxico, dobramento de código, operadores e paleta escura |
| **Parser de Sintaxe** | `<functionList><parser id="ofs_syntax">` | `displayName="Obsidian Fault Script"` | Extração de blocos (`classRange`) e funções (`function`) na lista de símbolos |
| **Scripting Obsidian Fault** | `<AutoComplete language="Obsidian Fault Script">` | `additionalWordChar="._#$"` | Sugestão de palavras-chave, módulos e assinaturas com `<Overload>` e `<Param>` |

---

## 2. Realce de Sintaxe e Tema Escuro (`UserLang` v2.1)

A definição UDL 2.1 configura o analisador léxico da linguagem com diferenciação entre maiúsculas e minúsculas (`caseIgnored="no"`), dobramento de comentários habilitado (`allowFoldOfComments="yes"`), sem dobramento compacto (`foldCompact="no"`) e separador decimal padrão (`decimalSeparator="0"`). Nenhum dos oito grupos de palavras-chave utiliza correspondência por prefixo (`Prefix Keywords1..8="no"`).

### 2.1 Regras Léxicas, Comentários e Operadores

O analisador reconhece comentários de linha e de bloco, literais numéricos hexadecimais, cadeias de caracteres com escape e um conjunto abrangente de operadores aritméticos, lógicos, bit a bit e de fluxo. O dobramento de blocos de código (`Folders in code1`) é controlado por chaves (`{` e `}`), enquanto o dobramento de comentários (`Folders in comment`) utiliza `/*` e `*/`.

* **Comentários**: Comentários de linha iniciam com `//` (`00//`) e comentários de bloco são delimitados por `/*` (`03/*`) e `*/` (`04*/`).
* **Números**: Suporte explícito a prefixos hexadecimais `0x` e `0X`, com dígitos extras `A–F` e `a–f`.
* **Delimitadores de Texto**: Cadeias com aspas duplas (`"`) e aspas simples (`'`), ambos com barra invertida (`\`) configurada como caractere de escape (`01\` e `04\`). Os delimitadores `Delimiters3` a `Delimiters8` permanecem vazios.
* **Operadores (`Operators1`)**: `+`, `-`, `*`, `/`, `%`, `=`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `&`, `|`, `^`, `~`, `<<`, `>>`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `++`, `--`, `->`, `=>`, `?`, `:`, `.`, `,`, `;`, `(`, `)`, `[`, `]`, `{`, `}`.

### 2.2 Categorização das Palavras-Chave

As palavras-chave da linguagem estão distribuídas em cinco grupos ativos (`Keywords1` a `Keywords5`), separando controle de fluxo, declarações estruturais, tipos, primitivas de baixo nível e módulos da biblioteca padrão. Os grupos `Keywords6` a `Keywords8` não são utilizados.

| Grupo | Categoria Funcional | Termos Configurados |
| :--- | :--- | :--- |
| **Keywords1** | Controle de fluxo, laços e tratamento de falhas | `core`, `vein`, `if`, `else`, `while`, `cycle`, `mine`, `in`, `match`, `assay`, `case`, `default`, `return`, `break`, `continue`, `shatter`, `erode`, `throw`, `quake`, `tremor`, `seismic`, `catch`, `anchor`, `seal` |
| **Keywords2** | Estrutura, módulos, diretivas e ABI/FFI | `forge`, `fog`, `const`, `basalt`, `bast`, `shard`, `monolith`, `impl`, `inlay`, `namespace`, `grotto`, `strata`, `layout`, `intent`, `mineral`, `grain`, `bearing`, `settle`, `attach`, `#attach`, `$attach`, `extern`, `rift`, `bind`, `abi`, `as` |
| **Keywords3** | Tipos primitivos, compostos e literais | `stone`, `ingot`, `crystal`, `f32`, `flux`, `obsidian`, `rune`, `bool`, `molten`, `u8`, `glyph`, `u16`, `u32`, `u64`, `i8`, `i32`, `void`, `dull`, `Array`, `Map`, `Conduit`, `Clasp`, `true`, `false`, `null` |
| **Keywords4** | Modificadores, intrínsecas `fault_*` e runtime `ofs_*` | `fracture`, `abyss`, `fractal`, `bedrock`, `tectonic`, `quartz`, `stratum`, `claim`, `caprock`, `geode`, `plume`, `echo`, `fault_addr`, `fault_call`, `fault_step`, `fault_memcpy`, `fault_memset`, `fault_cut`, `fault_patch`, `fault_weave`, `fault_count`, `fault_fence`, `fault_trap`, `fault_prefetch`, `fault_unreachable`, `fault_vload`, `fault_vstore`, `fault_atomic_load`, `fault_atomic_store`, `fault_atomic_add`, `fault_atomic_cas`, `ofs_alloc`, `ofs_free`, `ofs_array_len`, `ofs_array_push`, `ofs_array_pop`, `ofs_array_get`, `ofs_array_set`, `ofs_stone_to_obsidian`, `ofs_crystal_to_obsidian`, `ofs_obsidian_to_crystal`, `ofs_str_len`, `ofs_str_eq`, `ofs_str_contains`, `ofs_str_substr`, `ofs_str_char_at` |
| **Keywords5** | Módulos e subsistemas integrados | `io`, `math`, `string`, `strbuf`, `utf8`, `sort`, `hashmap`, `textmap`, `map`, `json`, `sieve`, `random`, `chrono`, `fs`, `process`, `net`, `http`, `tls`, `webserver`, `window`, `ofswin`, `canvas`, `raster`, `ttf`, `icons`, `wav`, `audio_desktop`, `audio_android`, `png`, `zip`, `sha256`, `sqlite`, `gpu`, `gpu3d`, `gltf`, `odl`, `oes`, `oll` |

### 2.3 Paleta de Cores (Tema Escuro `#0F172A`)

Todos os estilos ativos compartilham o fundo escuro `#0F172A`, preservando contraste elevado para leitura prolongada de código `.ofs`. Estilos não utilizados (`KEYWORDS6`–`KEYWORDS8`, `FOLDER IN CODE2` e `DELIMITERS3`–`DELIMITERS8`) mantêm o padrão `#000000` sobre `#FFFFFF`.

| Estilo | Cor do Texto (`fgColor`) | Fundo (`bgColor`) | Estilo de Fonte (`fontStyle`) |
| :--- | :--- | :--- | :--- |
| `DEFAULT` | `#E2E8F0` | `#0F172A` | Normal (`0`) |
| `COMMENTS` / `LINE COMMENTS` / `FOLDER IN COMMENT` | `#6A9955` | `#0F172A` | Itálico (`2`) |
| `NUMBERS` | `#B5CEA8` | `#0F172A` | Normal (`0`) |
| `KEYWORDS1` | `#C586C0` | `#0F172A` | Negrito (`1`) |
| `KEYWORDS2` | `#569CD6` | `#0F172A` | Negrito (`1`) |
| `KEYWORDS3` | `#4EC9B0` | `#0F172A` | Normal (`0`) |
| `KEYWORDS4` | `#DCDCAA` | `#0F172A` | Normal (`0`) |
| `KEYWORDS5` | `#9CDCFE` | `#0F172A` | Normal (`0`) |
| `OPERATORS` | `#D4D4D4` | `#0F172A` | Normal (`0`) |
| `FOLDER IN CODE1` | `#FFD700` | `#0F172A` | Negrito (`1`) |
| `DELIMITERS1` / `DELIMITERS2` | `#CE9178` | `#0F172A` | Normal (`0`) |

---

## 3. Parser de Estrutura e Lista de Funções (`functionList`)

O arquivo de parser define o analisador `id="ofs_syntax"` (`displayName="Obsidian Fault Script"`), permitindo que o painel *Function List* do Notepad++ exiba a árvore de blocos e funções do arquivo atual. Comentários de linha (`//...`) e de bloco (`/*...*/`) são filtrados antes da extração pela expressão `commentExpr="(?s:/\*.*?\*/)|(?m-s://.*?$)"`.

O parser reconhece dois níveis de símbolos no código-fonte:

1. **Contêineres (`classRange`)**: Blocos delimitados por `{` e `}` iniciados por `monolith`, `impl`, `inlay`, `namespace` ou `grotto`, seguidos de identificador e lista opcional de parâmetros entre parênteses `(...)`.
2. **Funções e Métodos (`function`)**: Declarações iniciadas por `vein` ou `core`, com modificadores opcionais `fracture` ou `abyss`, seguidas de identificador e lista de parâmetros `(...)` — tanto no escopo global quanto aninhadas dentro de um `classRange`.

---

## 4. Autocompletar e Assinaturas (`AutoComplete`)

A configuração `<AutoComplete language="Obsidian Fault Script">` habilita sugestões de palavras-chave, módulos e dicas de assinatura em tempo real. O ambiente define `ignoreCase="no"`, delimitadores de chamada `startFunc="("` e `stopFunc=")"`, separador `paramSeparator=","`, terminador `terminal=";"` e caracteres adicionais de identificador `additionalWordChar="._#$"`, permitindo o reconhecimento direto de diretivas como `#attach` e `$attach` e chamadas qualificadas por ponto.

### 4.1 Subsistemas de Áudio (`audio.*` e `wav.*`)

O autocompletar documenta 11 funções para controle de reprodução e mixer no namespace `audio` e 3 funções de gerenciamento de buffers PCM/WAV no namespace `wav`.

| Função | Parâmetros | Retorno |
| :--- | :--- | :--- |
| `audio.backend()` | — | `obsidian` |
| `audio.open()` | — | `bool` |
| `audio.close()` | — | `void` |
| `audio.pump()` | — | `void` |
| `audio.pause()` | — | `void` |
| `audio.resume()` | — | `void` |
| `audio.play(ch, s, loop)` | `ch: stone`, `s: stone`, `loop: bool` | `void` |
| `audio.playing(ch)` | `ch: stone` | `bool` |
| `audio.stop(ch)` | `ch: stone` | `void` |
| `audio.set_master(pct)` | `pct: stone` | `void` |
| `audio.set_volume(ch, pct)` | `ch: stone`, `pct: stone` | `void` |
| `wav.load(path)` | `path: obsidian` | `stone` |
| `wav.from_pcm(p, frames, ch, rate)` | `p: stone`, `frames: stone`, `ch: stone`, `rate: stone` | `stone` |
| `wav.free(id)` | `id: stone` | `void` |

### 4.2 Rede HTTP, Janela e Canvas (`http.*`, `ofswin.*`, `canvas.*`)

Para rede e interface gráfica, o arquivo de autocompletar inclui assinaturas tipadas para requisições HTTP e entradas diretas para o ciclo de vida de janela e desenho em tela.

* **HTTP (`http.*`)**: `http.get(ip: obsidian, port: stone, host: obsidian, path: obsidian) -> HttpResponse` e `http.extract_body(response_text: obsidian) -> obsidian`.
* **Janela (`ofswin.*`)**: Entradas registradas sem sobrecarga explícita para `ofswin.open`, `ofswin.close`, `ofswin.is_open`, `ofswin.now_ms`, `ofswin.poll`, `ofswin.present` e `ofswin.sleep_ms`.
* **Canvas (`canvas.*`)**: Entradas registradas para `canvas.create`, `canvas.destroy`, `canvas.draw_text` e `canvas.fill_rect`.

### 4.3 Primitivas de Baixo Nível (`fault_*`) e Utilitários de Runtime (`ofs_*`, `echo`)

O conjunto `fault_*` expõe manipulação direta de ponteiros, chamadas por endereço, cópia/preenchimento de memória e operações atômicas, enquanto `ofs_*` cobre alocação, vetores genéricos `Array<T>`, conversões entre `stone`, `crystal` e `obsidian`, e manipulação de strings. A função variádica `echo(args...: any) -> void` também possui assinatura registrada.

| Função | Parâmetros | Retorno |
| :--- | :--- | :--- |
| `fault_addr(nome)` | `nome: vein` | `stone` |
| `fault_call(endereco, args...)` | `endereco: stone`, `args...: any` | `stone` |
| `fault_step(p, n)` | `p: *T`, `n: stone` | `*T` |
| `fault_memcpy(dst, src, len)` | `dst: *u8`, `src: *u8`, `len: stone` | `void` |
| `fault_memset(dst, val, len)` | `dst: *u8`, `val: u8`, `len: stone` | `void` |
| `fault_atomic_load(p)` | `p: *stone` | `stone` |
| `fault_atomic_store(p, v)` | `p: *stone`, `v: stone` | `void` |
| `fault_atomic_add(p, v)` | `p: *stone`, `v: stone` | `stone` |
| `fault_atomic_cas(p, esperado, novo)` | `p: *stone`, `esperado: stone`, `novo: stone` | `bool` |
| `ofs_alloc(size)` | `size: stone` | `*stone` |
| `ofs_free(ptr)` | `ptr: *stone` | `void` |
| `ofs_array_len(arr)` | `arr: Array<T>` | `stone` |
| `ofs_array_push(arr, val)` | `arr: Array<T>`, `val: T` | `void` |
| `ofs_array_pop(arr)` | `arr: Array<T>` | `T` |
| `ofs_array_get(arr, idx)` | `arr: Array<T>`, `idx: stone` | `T` |
| `ofs_array_set(arr, idx, val)` | `arr: Array<T>`, `idx: stone`, `val: T` | `void` |
| `ofs_stone_to_obsidian(val)` | `val: stone` | `obsidian` |
| `ofs_crystal_to_obsidian(val)` | `val: crystal` | `obsidian` |
| `ofs_obsidian_to_crystal(s)` | `s: obsidian` | `crystal` |
| `ofs_str_len(s)` | `s: obsidian` | `stone` |
| `ofs_str_eq(a, b)` | `a: obsidian`, `b: obsidian` | `bool` |
| `ofs_str_contains(s, sub)` | `s: obsidian`, `sub: obsidian` | `bool` |
| `ofs_str_substr(s, start, len)` | `s: obsidian`, `start: stone`, `len: stone` | `obsidian` |
| `ofs_str_char_at(s, idx)` | `s: obsidian`, `idx: stone` | `stone` |

---

## 5. Como Aplicar os Arquivos no Notepad++

Para ativar o suporte completo a arquivos `.ofs`, cada uma das três definições XML deve ser vinculada ao respectivo recurso do Notepad++:

1. **Realce de Sintaxe (`UserLang`)**: Importar a definição `<UserLang name="Obsidian Fault Script" ext="ofs" udlVersion="2.1">` como linguagem definida pelo usuário para habilitar cores, operadores e dobramento de chaves/comentários.
2. **Lista de Funções (`functionList`)**: Registrar o parser `id="ofs_syntax"` (`displayName="Obsidian Fault Script"`) na configuração de lista de funções e associá-lo à linguagem definida pelo usuário.
3. **Autocompletar (`AutoComplete`)**: Vincular a definição `<AutoComplete language="Obsidian Fault Script">` ao recurso de autocompletar correspondente ao nome da linguagem para ativar sugestões de palavras-chave e dicas de sobrecarga ao digitar `(`.
