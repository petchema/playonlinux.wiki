Relative path rm containing joker(s):

    $ rgrep 'rm\(\s\+-\w\+\)*\s\+\([?*]\|[^-"'"'"'$/].*[?*]\|["'"'"']\([?*]\|[^$/].*[?*]\)\)' ~/.PlayOnLinux/PlayOnLinuxData|wc -l
    103

rm * or rm ./*:

    $ rgrep 'rm\( -[rf]\)\? \(\./\)\?\*' ~/.PlayOnLinux/PlayOnLinuxData|wc -l
    76