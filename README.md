<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>SamuelFF ULTRA GOD</title>

<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    background: black;
    color: #00ff88;
    font-family: 'Share Tech Mono', monospace;
}

#terminal {
    padding: 20px;
    height: 100vh;
    overflow-y: auto;
}

.line { margin: 4px 0; }

input {
    background: black;
    border: none;
    color: #00ff88;
    width: 90%;
    outline: none;
}

/* scanner */
.scan {
    margin-top: 10px;
    border: 1px solid #00ff88;
    padding: 10px;
}

.bar {
    height: 8px;
    background: #00ff88;
    width: 0%;
}
</style>
</head>

<body>

<div id="terminal"></div>

<script>
const terminal = document.getElementById("terminal");

let estado = "usuario";
let usuario = "";
let logado = false;
let nivel = 0;

/* HISTÓRICO */
let history = [];
let historyIndex = -1;

/* PRINT */
function print(txt) {
    const div = document.createElement("div");
    div.className = "line";
    div.innerHTML = txt;
    terminal.appendChild(div);
    terminal.scrollTop = terminal.scrollHeight;
}

/* INPUT */
function newInput() {
    const div = document.createElement("div");
    div.className = "line";

    const span = document.createElement("span");
    span.innerText = logado ? usuario + "@ultra:~$ " : "login:~$ ";

    const input = document.createElement("input");

    input.addEventListener("keydown", function(e) {

        if (e.key === "Enter") {
            history.push(input.value);
            historyIndex = history.length;
            executar(input.value);
            div.removeChild(input);
        }

        if (e.key === "ArrowUp") {
            if (historyIndex > 0) {
                historyIndex--;
                input.value = history[historyIndex];
            }
        }

        if (e.key === "ArrowDown") {
            if (historyIndex < history.length - 1) {
                historyIndex++;
                input.value = history[historyIndex];
            }
        }

    });

    div.appendChild(span);
    div.appendChild(input);
    terminal.appendChild(div);
    input.focus();
}

/* SISTEMA */
function executar(cmd) {
    print("> " + cmd);

    /* LOGIN */
    if (!logado) {

        if (estado === "usuario") {
            usuario = cmd;
            estado = "senha";
            print("Senha:");
            newInput();
            return;
        }

        if (estado === "senha") {
            if (cmd === "samuelzin") {
                logado = true;
                nivel = 1;
                print("ACESSO LIBERADO 😈");
                print("Bem-vindo " + usuario);
            } else {
                print("ACESSO NEGADO ❌");
                estado = "usuario";
            }
            newInput();
            return;
        }
    }

    /* COMANDOS */
    switch(cmd) {

        case "help":
            print("help, status, hack, scan, db, clear, sudo");
            break;

        case "status":
            print("Sistema: ONLINE 🟢<br>Nível: " + nivel);
            break;

        case "clear":
            terminal.innerHTML = "";
            break;

        case "hack":
            hack();
            return;

        case "scan":
            scan();
            return;

        case "db":
            if (nivel >= 2) {
                print("Usuarios encontrados:<br>- admin<br>- guest<br>- samuel");
            } else {
                print("Acesso restrito 🔒");
            }
            break;

        case "sudo":
            nivel = 2;
            print("Permissão ROOT concedida 🔥");
            break;

        case "exit":
            location.reload();
            return;

        case "ffhack":
            print("🔥 FREE FIRE DOMINADO 🔥");
            break;

        default:
            print("Comando não encontrado");
    }

    newInput();
}

/* HACK */
function hack() {
    print("Iniciando invasão...");

    let div = document.createElement("div");
    div.className = "scan";

    let bar = document.createElement("div");
    bar.className = "bar";

    div.appendChild(bar);
    terminal.appendChild(div);

    let w = 0;
    let i = setInterval(() => {
        w++;
        bar.style.width = w + "%";

        if (w >= 100) {
            clearInterval(i);
            print("🔥 SISTEMA INVADIDO 🔥");
            newInput();
        }
    }, 25);
}

/* SCAN */
function scan() {
    print("Escaneando servidor...");

    let div = document.createElement("div");
    div.className = "scan";

    let bar = document.createElement("div");
    bar.className = "bar";

    div.appendChild(bar);
    terminal.appendChild(div);

    let w = 0;
    let i = setInterval(() => {
        w++;
        bar.style.width = w + "%";

        if (w >= 100) {
            clearInterval(i);
            print("Vulnerabilidades encontradas: 3 ⚠️");
            newInput();
        }
    }, 20);
}

/* START */
print("=== ULTRA GOD SYSTEM ===");
print("Digite seu usuário:");

newInput();
</script>

</body>
</html>
