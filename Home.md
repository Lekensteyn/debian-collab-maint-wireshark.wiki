The current Debian packaging can be found at https://salsa.debian.org/debian/wireshark

The full history was not imported here, but can be found in the old Subversion repository at:
`svn://svn.debian.org/svn/collab-maint/ext-maint/wireshark`

That collab-maint repo has been archived, so we built this Git repository for just the Wireshark packaging:

```
curl -vO https://alioth-archive.debian.org/svn/collab-maint.tar.xz
tar xf collab-maint.tar.xz
cd collab-maint
svnserve -dRr collab-maint
git svn clone -s --rewrite-root=svn://svn.debian.org/svn/collab-maint svn://localhost/ext-maint/wireshark
cd wireshark
rm .git/refs/heads/master
mv .git/refs/remotes/origin/* .git/refs/heads/
git checkout trunk  # optional, but necessary if you want to inspect the local copy
git push --mirror git@github.com:Lekensteyn/debian-collab-maint-wireshark.git
killall svnserve
```

Software used:
- git 2.22.0
- svn 1.12.0

collab-maint.tar.xz is:
- Last-Modified: Thu, 31 May 2018 20:16:56 GMT
- Content-Length: 908093676
- SHA256: 1abb986214d41802e75dc2e391fb1474c0cd4e8605acd4a80ae78bb707d1e732