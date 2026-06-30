---
name: integration-test-creator
description: >
  Criar novos testes de integração Flutter (integration_test + flutter_test) para projetos
  Flutter Matera. Use quando precisar criar testes E2E para uma nova página/rota,
  adicionar cenários a uma suite existente, ou gerar arquivos de teste seguindo o padrão
  do projeto. Inclui templates prontos para páginas simples (read-only) e CRUD.
argument-hint: "Nome da página ou rota a testar (ex: Cliente/Fornecedor, /cad/cliente-fornecedor/cadastro)"
---

# Integration Test Creator

## Quando usar esta skill

- Criar arquivo de teste para uma página nova ainda sem cobertura
- Adicionar cenários (testWidgets) a uma suite existente
- Entender como o padrão de teste funciona neste projeto

## Pré-requisitos

- ChromeDriver ativo na porta {porta-chromedriver} (ver seção Execução)
- Flutter SDK disponível no PATH (`flutter --version` para verificar)
- **Keycloak rodando** com o cliente configurado com `directAccessGrantsEnabled: true` (ver `realm-export.json` do projeto)
- **Backend rodando normalmente** (sem perfil especial — autenticação JWT permanece ativa):
  ```bash
  cd /caminho/para/repositorio-back
  mvn spring-boot:run
  ```

---

## Procedimento passo a passo

### 1. Identificar a rota

Consulte [todas as rotas disponíveis](./references/paths.md) e anote:
- A constante em `Paths` (ex: `Paths.cadClienteFornecedorCadastro`)
- O path real (ex: `/cad/cliente-fornecedor/cadastro`)

### 2. Identificar as strings l10n

Leia o arquivo de página correspondente em `lib/app/page/<nome>/` e anote as strings que
aparecem nos widgets (títulos, botões, campos, mensagens de erro).

Verifique o arquivo de localização:
```
lib/l10n/arb/app_pt.arb
```

### 3. Escolher o template correto

| Tipo de página | Template |
|----------------|----------|
| Somente leitura / listagem simples | [template_simples.dart](./assets/template_simples.dart) |
| CRUD (listagem + formulário + validações) | [template_crud.dart](./assets/template_crud.dart) |

### 4. Criar o arquivo de teste

Caminho obrigatório:
```
integration_test/features/<nome-da-feature>/<nome>_test.dart
```

Exemplos de nomes:
- `home/home_test.dart`
- `{feature}/{feature}_test.dart`

### 5. Seguir as regras de codificação

Consulte [padrões de teste](./references/test-patterns.md) para:
- Nomenclatura de TCs (TC-XX001, TC-XX002…)
- Uso correto de `tester.waitUntilVisible`, `tester.tap`, `tester.pumpAndSettle`
- Quando usar `findsOneWidget` vs `findsAtLeastNWidgets`
- Como organizar por contexto (READ, CREATE, UPDATE, DELETE, NEGATIVE)

> ❌ **NUNCA** use `expect(A || B, isTrue)` — testes com OR lógico são ambíguos e podem mascarar falhas.
> Use sempre matchers específicos do `flutter_test` (`findsOneWidget`, `findsAtLeastNWidgets(1)`, `findsNothing`).

### 6. Verificar compilação

```bash
flutter analyze --no-pub
```

### 7. Executar o teste

> **CORS**: o backend permite apenas `http://localhost:{porta-web}`. Sempre use `--web-port={porta-web}`
> para que o Flutter web suba nessa porta e as chamadas de API funcionem.

```bash
# Terminal 1 — manter aberto
DISPLAY=:0 chromedriver --port={porta-chromedriver}

# Terminal 2 — rodar a suite (no diretório do repositório frontend)
cd /caminho/para/repositorio-front
DISPLAY=:0 flutter drive \
  --driver=test_driver/integration_test.dart \
  --target=integration_test/features/<nome-da-feature>/<nome>_test.dart \
  -d web-server --browser-name chrome --web-port={porta-web}
```

No Windows (Chrome local — recomendado para ver os testes rodando):
```powershell
# Terminal 1 — iniciar ChromeDriver (manter aberto durante toda execução)
Start-Process -FilePath "{caminho-do-chromedriver}\chromedriver.exe" -ArgumentList "--port={porta-chromedriver}" -NoNewWindow

# Terminal 2 — rodar a suite (no diretório do repositório frontend)
flutter drive --driver=test_driver/integration_test.dart `
  --target=integration_test/features/<nome-da-feature>/<nome>_test.dart `
  -d chrome `
  --web-port={porta-web}
```

> Tanto `-d chrome` quanto `-d web-server` requerem o ChromeDriver rodando na porta {porta-chromedriver}.
> Sem ele, o Flutter exibe: `Unable to start a WebDriver session`.

---

## Imports obrigatórios em todo arquivo de teste

Para telas simples (read-only):
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:{nome-do-sistema}/app/app.dart';
import 'package:{nome-do-sistema}/app/router/app_router.dart';
import 'package:{nome-do-sistema}/app/router/paths.dart';
import 'package:{nome-do-sistema}/integration_test_helpers/app.dart';
```

Para telas CRUD (com interações de tap/espera):
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:{nome-do-sistema}/app/app.dart';
import 'package:{nome-do-sistema}/app/router/app_router.dart';
import 'package:{nome-do-sistema}/app/router/paths.dart';
import 'package:{nome-do-sistema}/integration_test_helpers/app.dart';
import 'package:{nome-do-sistema}/integration_test_helpers/helpers/widget_tester_extension.dart';
```

## Estrutura mínima de todo arquivo

```dart
void main() {
  bootstrapTestApp(); // ← sempre primeiro

  testWidgets('TC-XX001 - Descrição', (tester) async {
    await tester.pumpWidget(const App());
    await tester.pumpAndSettle();
    AppRouter.router.go(Paths.suaRota);
    await tester.pumpAndSettle();
    expect(find.text('Título da Página'), findsAtLeastNWidgets(1));
  });
}
```
