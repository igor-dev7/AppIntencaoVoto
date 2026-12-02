# Intenção de Voto

App Android em Kotlin para conduzir uma pesquisa eleitoral de rua: o entrevistador passa pela
pesquisa espontânea, estimulada e de problemas, registra os dados do entrevistado com a
localização do GPS, e o administrador acompanha o resultado em ranking e gráfico de pizza.

Projeto da disciplina de desenvolvimento mobile do curso de Análise e Desenvolvimento de
Sistemas da Fatec Zona Sul. Os candidatos são fictícios, só para a demonstração.

## Fluxo

```mermaid
flowchart LR
    S[Splash] --> L[Login]
    L -->|entrevistador| E[Espontânea] --> ES[Estimulada] --> P[Problemas] --> D[Dados + GPS]
    D -->|próxima entrevista| E
    L -->|admin| A[Painel do admin]
    A --> R[Ranking + pizza]
    A --> V[Eleitores entrevistados]
```

| Tela | O que faz |
|---|---|
| `SplashActivity` | Abertura com a marca do app |
| `LoginActivity` | O perfil decide o destino: entrevistador vai para a pesquisa, admin para o painel |
| `EspontaneaActivity` | O entrevistado diz um nome sem lista para escolher |
| `EstimuladaActivity` | Escolha única entre os candidatos, branco, nulo ou "não sei" |
| `ProblemasActivity` | Principais problemas (saúde, educação, transporte, violência, outro), múltipla escolha |
| `DadosActivity` | Nome e celular com máscara; ao confirmar, lê o GPS, traduz em endereço e grava a entrevista |
| `AdminActivity` | Total de entrevistas, acesso ao ranking e à lista, e limpeza dos dados com confirmação |
| `RankingActivity` | Votos por opção em número, percentual, barra proporcional e gráfico de pizza |
| `EleitoresActivity` | Fichas dos entrevistados, da mais recente para a mais antiga |

### Acesso de teste

| Perfil | Usuário | Senha |
|---|---|---|
| Entrevistador | `entrevistador` | `entrevistador` |
| Administrador | `admin` | `admin` |

## Como foi construído

- Kotlin, uma Activity por tela, layouts XML com **ViewBinding** (sem Compose).
- `GraficoPizzaView`: gráfico de pizza desenhado no `Canvas`, sem biblioteca externa.
- `Localizacao`: tenta o GPS, cai para a rede e por último para a última posição conhecida,
  com tempo limite por fonte; o `Geocoder` converte a coordenada em cidade e endereço.
- `Pesquisa`: guarda entrevistas e contagem de votos no próprio aparelho.
- `MascaraTelefone`: máscara de celular enquanto o usuário digita.
- `Candidato.kt` é a única fonte da lista de candidatos; mudar a pesquisa é mexer só ali.

## Rodando

Abra a pasta no Android Studio e rode o módulo `app` num emulador ou aparelho com Android 7.0
(API 24) ou superior. Pela linha de comando:

```bash
./gradlew :app:assembleDebug
```

O APK sai em `app/build/outputs/apk/debug/app-debug.apk`. No emulador, defina uma localização em
*Extended controls › Location* para a tela de dados encontrar o endereço.

## Autores

Igor Moreira e Kaike Souza Silva.
