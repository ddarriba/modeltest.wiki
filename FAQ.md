# Frequently Asked Questions

### ModelTest GUI correctly compiles but cannot execute

> I compiled ModelTest GUI in my Linux system, but when I try to run it I get the following message:

`bash: ./modeltest−gui: No such file or directory`

Most likely the compiler chose a wrong linker. Running ldd command on modeltest-gui binary will probably
show /lib/ld64.so. There are 2 solutions for this:

1. Change build script such that pll is linked dynamically: remove "`build_static`" from `mt_qt_extra_conf`.
1. Use the correct linker: Add `-Wl,–dynamic-linker=/lib64/ld-linux-x86-64.so.2` at `src/modeltest.pro` to the `LIBS` variable in the `pll_static` section at the end of the file.