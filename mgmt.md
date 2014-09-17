

    git checkout weka-trunk && git svn rebase

Adding tags

    git for-each-ref refs/remotes/tags | cut -d / -f 4 |
    while read ref
    do
        git tag "$ref" "refs/remotes/tags/$ref";
    done

    git push github-mirror --tags

