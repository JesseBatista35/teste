O <NS> era só um marcador para trocar pelo namespace. Seguem os comandos com os namespaces que você achou:

bash
oc get pods -n ansible-producao -o wide
oc get pods -n automacoes-producao -o wide
oc get pods -n monitoracao-ceptibr -o wide

Se preferir ir direto, este bloco acha os pods Running que montam esses PVCs e já procura o IP no nó de cada um:

bash
for ns_pvc in ansible-producao/ansible-producao automacoes-producao/automacoes-producao monitoracao-ceptibr/pvc-monitoracao-ceptibr; do
  ns=${ns_pvc%/*}; pvc=${ns_pvc#*/}
  oc get pods -n $ns --field-selector=status.phase=Running \
    -o jsonpath="{range .items[?(@.spec.volumes[*].persistentVolumeClaim.claimName=='$pvc')]}{.metadata.name}{' '}{.spec.nodeName}{'\n'}{end}"
done

Com o nó de algum pod da lista, rode:

bash
oc debug node/<NOME_DO_NO> -- chroot /host grep h6005 /proc/mounts

O IP aparece no addr= da saída.

Se nenhum pod aparecer como Running, é sinal de que esses volumes também já caíram. Aí o IP vai ter que vir do time de storage. Em último caso, dá para procurar em todos os nós, porém é mais lento:

bash
for n in $(oc get nodes -o name); do echo "== $n"; oc debug $n -- chroot /host grep -h h6005 /proc/mounts 2>/dev/null; done
