# CyberGuard

Access control and security event logging system, developed in **pure Python** (no external libraries) to apply the fundamental concepts of **Object-Oriented Programming (OOP)**: classes, objects, attributes, constructors, methods, encapsulation of responsibilities and separation of business logic.

Project developed as part of UC00606 – Developing Programs in Structured Language.

## Features

| Code | Feature | Description |
|------|---------|-------------|
| F1 | Registration | Account creation with name and password; duplicate names are rejected |
| F2 | Authentication | Login with validation of credentials, account existence and active status |
| F3 | Attempts and lockout | Failure counter per account; lockout after 3 consecutive attempts |
| F4 | Sessions | Stores the authenticated user and profile type; logout option |
| F5 | Profiles and permissions | Distinguishes `user` and `admin`; only the admin can view logs, list accounts or unlock |
| F6 | Unlocking | The admin reactivates locked accounts and resets the failure counter |
| F7 | Event logging | Logs with date/time and description; passwords are never logged |
| F8 | Interface | Repeating terminal menu with handling of invalid options |

## Project structure

```
CyberGuard/
├── main.py                 # Terminal menus and application lifecycle
├── usuario.py              # Utilizadores class (interaction and control)
├── sistema_seguranca.py    # SistemaSeguranca class (business logic)
└── README.md
```

| File | Responsibility |
|------|----------------|
| `main.py` | Displays the menus (`menu_inicial()`, `menus_em_sessao()`), controls the application loop and the current session. Defines the default administrator. Does not concentrate business logic. |
| `usuario.py` | `Utilizadores` class: collects data from the terminal, validates inputs, controls login attempts and calls the system's methods. |
| `sistema_seguranca.py` | `SistemaSeguranca` class: manages the collection of users, authentication, locking, unlocking, account deletion and log storage. |

## Classes

### `SistemaSeguranca` (`sistema_seguranca.py`)

**Attributes**

- `lista_utilizadores_codigo` – dictionary with the name and password of regular users
- `lista_utilizadores_estado` – dictionary with the status of each account (`"ativo"` or `"bloqueado"`)
- `admin` – dictionary with the name and password of administrators
- `logs` – list of strings with the record of all events

**Main methods**

- `timestamp()` – returns the current date and time in the format `DD-MM-YYYY HH:MM:SS`
- `criar_utilizador_publico()` – creates a regular account through public registration
- `criar_utilizador_privado()` – creates a regular account through the administrator menu
- `criar_admin()` – creates an administrator account through the administrator menu
- `eliminar_utilizador()` / `eliminar_estado_utilizador()` – remove the account and its status
- `bloquear_utilizador()` – changes the account status to `"bloqueado"`
- `autenticacao()` – verifies credentials (user or administrator) and logs the event

### `Utilizadores` (`usuario.py`)

**Attributes**

- `sistema_seguranca` – instance of `SistemaSeguranca`
- `controle` – dictionary that counts failed attempts per user during login

**Main methods**

- `iniciar_sistema()` – instantiates `SistemaSeguranca` at startup
- `iniciar_sessao()` – collects credentials, validates the account, controls attempts (lockout after 3 failures) and returns the user and type
- `registo_publico()` – creates a regular account, validating empty fields and duplicate names
- `registo_admin()` – creates a regular or administrator account via the admin menu
- `eliminar_conta()` – authenticates the administrator and removes the account
- `consultar_logs()` – checks administrator permission before showing the logs
- `ver_lista_utilizadores()` – displays the list of users and administrators
- `desbloquear()` – authenticates the admin and reactivates the account, resetting the failure counter
- `criar_log()` – adds an event to the log list

## How to run

**Requirements:** Python 3 (standard library only; the `datetime` module is already included).

```bash
git clone https://github.com/Benchimol12/CyberGuard.git
cd CyberGuard
python main.py
```

### Default administrator account

A demonstration administrator is created on startup:

| Username | Password |
|----------|----------|
| `ricardo`  | `1234`   |

> Credentials for testing purposes only. They must not be used in a real context.

## Usage example

```
Selecione um dos menus abaixo:
1 - Iniciar sessão
2 - Criar Utilizador
Introduza o numero do menu:
```

Typical flow: create an account (option 2) → log in (option 1) → use the menu for the corresponding profile. After 3 wrong passwords, the account is locked and only an administrator can unlock it.

## Test scenarios

| Test | Scenario | Expected result |
|------|----------|-----------------|
| T1 | Register a new name | Account created with confirmation message |
| T2 | Register an existing name | Operation rejected; account is not created |
| T3 | Valid login | Session started, profile menu shown and log recorded |
| T4 | Wrong password 3 times | Account locked |
| T5 | Try to log into a locked account | Access denied |
| T6 | User tries to view logs | Access denied and event logged |
| T7 | Admin unlocks account | Account active and counter reset to 0 |
| T8 | View logs | Format `DD-MM-YYYY HH:MM:SS - description`, without passwords |

## Known limitations

- **No persistence:** data (users and logs) is kept in memory and lost when the program restarts.
- **Per-session attempt counter:** `self.controle` lives in the `Utilizadores` instance; if it is recreated, the counter is reset even if the account is locked in the system.
- **Plain-text passwords:** they are neither encrypted nor hashed.
- **Limited validation:** only empty fields are rejected; there are no password complexity rules.
- **No concurrency:** it does not support multiple simultaneous users.

## Future improvements

- Save users and logs to a file (for example JSON)
- Store passwords with a hash (`hashlib`)
- Password complexity rules
- Persist the lockout status and the attempt counter

## Resources consulted

- Official Python 3 documentation – [docs.python.org](https://docs.python.org)
- OOP concepts in Python (classes, methods, constructors)
- `datetime` module
- Dictionaries and lists for in-memory storage
- Course material taught in UC00606 – Developing Programs in Structured Language

## Author

**Ricardo Cardoso**
