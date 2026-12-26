REPO=$(mktemp -d)
for a in richfaces richfaces-core richfaces-a4j; do
  mvn -B -U -s "$SETTINGS" -Dmaven.repo.local="$REPO" \
    dependency:get \
    -Dartifact=com.github.albfernandez.richfaces:$a:4.6.21.ayg \
    && echo "OK $a" || echo "FALHOU $a"
done
