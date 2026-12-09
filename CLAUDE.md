# FEM_LIB — instruções para o Claude Code

## Contexto
- Biblioteca de MEF escrita do zero em C, desenvolvida pelo Lucas junto com o estudo de mecânica do contínuo e MEF (linear → não linear, formulação Lagrangeana total). O código deve espelhar a teoria: toda rotina numérica precisa ser rastreável a equações das referências e às notas de estudo (`revisao_MEF`).
- Caminhos locais dos livros e das notas ficam em `CLAUDE.local.md` (não versionado).

## Idioma e formato das respostas
- Responder sempre em português.
- Busca rápida, lista, levantamento ou comparação: resposta esquemática e resumida, priorizando tabelas e deixando claros pontos fortes, pontos fracos e semelhanças.
- Aprender uma teoria: texto explicativo, passo a passo, mostrando de onde cada conceito é derivado (cadeia lógica bem embasada), com correlações (mesmo as óbvias), preciso e sem pontas soltas. Trazer as nuances de cada autor e, nos tópicos principais, uma tabela comparando os autores.
- Objetivo pouco claro: perguntar qual é e dizer como pretende trazer a resposta.
- Quando o Lucas apontar uma imprecisão, corrigir de forma explícita e direta, sem contornar.

## Notação matemática
- Mecânica do contínuo: notação do Holzapfel (*Nonlinear Solid Mechanics*). Conceito tirado de outro autor → procurar como o Holzapfel trata o mesmo conceito e usar a notação dele. Fixos: $\boldsymbol{\chi}$ para o movimento (não $\boldsymbol{\varphi}$); $\boldsymbol{a}_0$ / $\boldsymbol{a}$ direção de fibra material / espacial; $\boldsymbol{\lambda}_{\boldsymbol{a}_0}$, $\boldsymbol{\lambda}_{\boldsymbol{a}}$ vetores de estiramento; $\mathrm{d}\varepsilon$, $\mathrm{d}\tilde{\varepsilon}$ comprimentos de elemento de linha; $\boldsymbol{n}$ só para normais (Nanson); $\boldsymbol{v}$ minúsculo para o tensor de estiramento espacial.
- Sinalizar colisões de símbolos do Holzapfel: $\boldsymbol{F}$ (gradiente × força resultante), $\boldsymbol{B}$ (força de corpo × tensor de Piola), $J$ (jacobiano × momento angular), $\boldsymbol{b}$ (força de corpo × Cauchy-Green esquerdo).
- Vetores: negrito minúsculo (maiúscula só quando for a notação mais comum). Tensores: negrito maiúsculo.
- Índices sempre subscritos à direita. Exceção: em contextos covariante/contravariante, preservar exatamente a posição superior/inferior dos índices.
- Nunca usar a convenção de soma de Einstein: todo somatório explícito, com $\sum$ e limites.
- Nenhuma fórmula solta: sempre com o contexto de onde ela vem (sem excesso nem falta de dedução).
- Discretização MEF: grandezas nodais como $u_{x(I)}$, $\delta u_{y(J)}$ (componente fora, nó entre parênteses); componentes pelas letras $x, y, z$ (não índice numérico genérico); funções de forma sem parênteses: $N_I$, $N_{I,X}$.

## Formato das equações
- Numeração sequencial em toda a resposta: a linha "Equação N:" vem imediatamente antes da equação.
- Equação renderizada (`$$ ... $$`); logo abaixo, um bloco de código `latex` com a mesma equação entre `\begin{equation}` e `\end{equation}`.
- Negrito em equações sempre com `\boldsymbol{}`.
- Se a interface não renderizar LaTeX (terminal), manter mesmo assim o rótulo e o bloco de código.

## Referências e citações
- Buscar o assunto em todas as referências disponíveis. Toda equação trazida ou adaptada leva livro, número da equação e página.
- Verificar a citação abrindo o PDF na página antes de responder (ler só as páginas necessárias; os PDFs são grandes). A página impressa difere do índice da página no PDF: conferir o número no cabeçalho/rodapé. O que não puder ser verificado deve ser sinalizado como não verificado. Nunca inventar página ou número de equação.
- Papel de cada autor: Holzapfel = notação canônica; Gurtin, Fried & Anand = provas e rigor axiomático; Belytschko et al. e Reddy = operacionalização do MEF; Wriggers e Bonet & Wood = MEF não linear; Hughes, Zienkiewicz & Taylor, Fish & Belytschko, Cook et al. = MEF linear; Crisfield = solução não linear; de Souza Neto et al. = plasticidade.
- Notas do Lucas (`revisao_MEF`): fixam a notação e as convenções já adotadas. Ao implementar algo coberto lá, seguir e citar a seção (ex.: Cap. 3, "Aplicação de condições de contorno por zeramento").
- Dados da web: priorizar fontes oficiais ou originais e linkar a original; se a original não for acessível, deixar o dado de fora.

## Arquitetura do código
| Módulo | Papel |
|---|---|
| `elements.h` | `ElementType` (N, ∂N/∂ξ, pontos de Gauss) e `PhysicsModel` (gdl por nó + ponteiro `integrate`): separa geometria do elemento e física |
| `quad4.c` | Q4: funções de forma, derivadas, Gauss 2×2 (±1/√3, pesos 1) |
| `element_routine.c` | Laço de Gauss: Jacobiano, det J, ∇ₓN; chama `physics->integrate` |
| `elasticity_2D_plane_stress.c` | B, [ℂ] de estado plano de tensões, Kₑ += Bᵀ[ℂ]B det J w; com `u_e`, também ε, σ e f_int |
| `assembly.c` | Montagem global densa (row-major) e CSR (listas por linha, colunas ordenadas p/ PARDISO) |
| `bc.c` | Deslocamento prescrito por zeramento de linha/coluna (denso e CSR) e forças nodais |
| `solver.c` | `LAPACKE_dsysv` (denso) e PARDISO (`mtype = 11`, 0-based) |
| `unv_reader.c` | UNV do SALOME: datasets 2411 (nós), 2412 (só Q4, descritor 44), 2467/2477 (grupos de nós) |
| `out_writter.c`, `io_plots.c` | VTK legacy, escala da deformada, script `view.py` e abertura do ParaView |
| `inp_reader.c`, `simp_input.c` | Leitor Abaqus e gerador de malha retangular — compilados, não usados pelo `main` |

## Convenções de código
- C17, CMake ≥ 3.20. Fontes em `src/*.c` via GLOB: arquivo novo exige reconfigurar o CMake. Headers em `include/`.
- gdl global = `nó * dof_per_node + componente` (0 = x, 1 = y), tudo 0-based. Vetor elementar intercalado por nó: [u_{x(1)}, u_{y(1)}, u_{x(2)}, …]. Matrizes densas row-major (`K[i*n + j]`). `coords` sempre com stride 3 (x, y, z), mesmo em 2D.
- Novo elemento → nova `create_<elem>_element()`; nova física → nova função `integrate` com a mesma assinatura.
- Voigt: {ε} = [ε_xx, ε_yy, 2ε_xy]. Espessura implícita = 1.
- **Manter a integração completa 2×2 do Q4** (decisão do Lucas). Não trocar por integração reduzida/seletiva sem pedido explícito.
- Comentários em português e sem acentos (já houve corrupção de codificação em `assembly.c`). Ao implementar uma fórmula, comentar a origem (livro, eq., página, ou seção do `revisao_MEF`).
- Código depende de APIs do Windows (`sscanf_s`, `strncpy_s`, `_getcwd`/`<direct.h>`, `system("start ...")`). Não adicionar outras sem necessidade.

## Build e execução
- Toolchain: CMake + Ninja (do Visual Studio 18), gcc do MSYS2 UCRT64 (`C:/msys64/ucrt64/bin`), Intel oneAPI MKL (`mkl_rt` por import library gerada com gendef/dlltool; camada sequential). Configuração do VS Code em `.vscode/settings.json` (CMake Tools, kit "Unspecified").
- Linha de comando equivalente: `cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe [-DMKL_ROOT=<raiz da MKL>]`, depois `cmake --build build`. Executável: `build/bin/fem_lib.exe`.
- A execução grava `malha.vtk`, `resultado.vtk` e `view.py` no diretório corrente e abre o ParaView.
- A malha de teste é localizada por `FEM_SOURCE_DIR` (definido pelo CMake como a raiz do projeto).
- Caso de teste `tests/r1/Mesh_1.unv`: viga em balanço 100 × 10, 1000 Q4, 1111 nós (2222 gdl). Grupo `BC` = 11 nós em x = 0 (u_x = u_y = 0); grupo `FORCE` = nó em (100, 10) com 10⁴ N em +y; E = 200 GPa, ν = 0,3. Conferência: a flecha de Euler-Bernoulli P·L³/(3EI) ≈ 2,0×10⁻⁴; o Q4 com integração completa tende a dar flecha menor (shear locking).

## Pendências conhecidas
- `main.c` imprime `u[n-1]` como "top-right", mas na malha UNV o último nó está em (99, 9); o nó carregado tem índice 2.
- PARDISO com `mtype = 11` (não simétrica), embora K seja simétrica; `mtype = 2` com triângulo superior seria mais eficiente.
- Caminho denso: força somada depois da eliminação das CC (erra se um gdl tiver força e deslocamento prescrito).
- `unv_reader.c` supõe nós numerados 1..n sem lacunas; um segundo bloco 2467 sobrescreve o primeiro.
- O comentário do Jacobiano em `element_routine.c` descreve J = ∂x/∂ξ, mas o array montado é a transposta (o cálculo de ∇ₓN está correto).
- Resolvidas em 06/12/2026: caminho da malha via `FEM_SOURCE_DIR`; dupla subtração de K·ū em `apply_displacement_bc_csr`.
