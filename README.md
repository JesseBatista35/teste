echo "Agente: $AGENT_NAME"
echo "Cache: $AGENT_TOOLSDIRECTORY"
ls -1 "$AGENT_TOOLSDIRECTORY/node"
echo "Node do sistema: $(command -v node) $(node -v 2>/dev/null)"
