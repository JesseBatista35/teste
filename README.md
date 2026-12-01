
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]# cp standalone.conf standalone.conf.bkp
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]# case "$JAVA_OPTS" in
    *"-Dfile.encoding=ISO-8859-1"*)
        ;;
    *)
        JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
        ;;
esac
export JAVA_OPTS
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
[root@caddeapllx2854 bin]#
