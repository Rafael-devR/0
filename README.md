```
cargo run --release https://rustup.rs/
```

```
#!/data/data/com.termux/files/usr/bin/bash
# zygone-takeover.sh - liga o Ubuntu (KDE) na tela do celular PARANDO o Android.
#
# COMO USAR (no app Termux, no proprio celular, nao por SSH):
#     ./zygone-takeover.sh --teste    # so confere tudo e mostra o que faria (nao para o Android)
#     ./zygone-takeover.sh            # de verdade: conta 10 s e para o Android
#
# COMO VOLTAR AO ANDROID (da mais facil para a mais drastica):
#   1. Segure o botao VOLUME ABAIXO por 5 segundos. (Funciona sempre.)
#   2. Na tela do KDE: barra fina na borda direita > "More" > "Return" (cabeca do Android).
#   3. Saia do KDE (Menu > Sair/Desligar). O container para e o Android volta.
#   4. De outro aparelho com adb:  adb shell su -c '/data/local/tmp/zygone stop'
#   Se algo travar, o zygone tem um vigia que traz o Android de volta em ~5 s se ele morrer.
#   Depois da volta o Android pede PIN/padrao de novo e o Wi-Fi demora ~25-50 s para reconectar.
#
# O QUE ACONTECE: apps abertos fecham; sem ligacoes, notificacoes nem dados moveis ate voltar.
# O Wi-Fi e feito pelo Linux (NetworkManager): na primeira vez conecte pelo icone de rede do KDE.

NOME="Ubuntu-zygone"
ZY=/data/local/tmp/zygone
BAT_MIN=1

vermelho() { printf '\033[1;31m%s\033[0m\n' "$*"; }
verde()    { printf '\033[1;32m%s\033[0m\n' "$*"; }
amarelo()  { printf '\033[1;33m%s\033[0m\n' "$*"; }
falha()    { vermelho "ERRO: $*"; exit 1; }

TESTE=0
[ "${1:-}" = "--teste" ] && TESTE=1

# 1) nao pode ser por SSH: parar o Android derruba a rede e a sessao
if [ -n "${SSH_CONNECTION:-}${SSH_CLIENT:-}${SSH_TTY:-}" ]; then
  falha "voce esta numa sessao SSH. Rode este script no app Termux, no proprio celular."
fi

# 2) root
if ! su -c 'id -u' 2>/dev/null | grep -qx 0; then
  falha "sem root. O KernelSU e temporario: se o celular reiniciou, ative o root de novo."
fi

# 3) zygone e container existem
su -c "[ -x $ZY ]" || falha "$ZY nao encontrado."
su -c "[ -f /data/local/Droidspaces/Containers/$NOME/container.config ]" || falha "container $NOME nao encontrado."

# 4) bateria
BAT=$(su -c 'dumpsys battery' 2>/dev/null | sed -n 's/^ *level: *//p' | head -1)
[ -n "$BAT" ] || falha "nao consegui ler a bateria."
if [ "$BAT" -lt "$BAT_MIN" ]; then
  falha "bateria em ${BAT}%. Carregue ate pelo menos ${BAT_MIN}% antes."
fi
verde "Bateria: ${BAT}%"

# 5) o zygone concorda que o aparelho serve?
echo "Rodando 'zygone check'..."
su -c "cd /data/local/tmp && $ZY check" >"${TMPDIR:-$HOME}/zygone-check.txt" 2>&1 || {
  cat "${TMPDIR:-$HOME}/zygone-check.txt"; falha "zygone check falhou. Nada foi alterado."
}
verde "zygone check: ok"

# 6) rede do container tem de ser host (senao o Linux fica sem Wi-Fi)
if ! su -c "grep -q '^net_mode=host' /data/local/Droidspaces/Containers/$NOME/container.config"; then
  amarelo "AVISO: o container nao esta em rede 'host'; ficara sem internet durante o takeover."
fi

if [ "$TESTE" = 1 ]; then
  verde "--teste: tudo certo. Nada foi feito. Para valer, rode sem --teste."
  echo "Comando que seria executado (como root):"
  echo "  $ZY stop; $ZY start -t -n $NOME"
  exit 0
fi

cat <<EOF

=====================================================================
 O Android VAI PARAR em 10 segundos (apps fecham, sem ligacoes/dados).
 Para VOLTAR: segure VOLUME ABAIXO por 5 segundos.
 Para CANCELAR agora: Ctrl+C.
=====================================================================
EOF
for i in 10 9 8 7 6 5 4 3 2 1; do printf '%s ' "$i"; sleep 1; done; echo

# roda desvinculado do Termux: o takeover fecha o proprio app
su -c "cd /data/local/tmp && $ZY stop >/dev/null 2>&1; setsid nohup $ZY start -t -n '$NOME' >/data/local/zygone/takeover.out 2>&1 < /dev/null &"
echo "Iniciado. A tela vai ficar preta e depois mostrar o Linux."

```
