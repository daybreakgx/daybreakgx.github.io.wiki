- git log master..branch

  显示在branch分支中但是不在master分支中的提交。也可以指定远端分支，如: git log origin/master..HEAD表示查看即将push到远端的内容

- git log refA refB --not refC
- git log refA refB ^refC

  查看所有被refA或者refB包含但是不被refC包含的提交

- git log master...branch

  查看master或者branch中包含但是不是被两者共有的提交。可以增加--left-right参数，来显示每个提交到底属于哪一侧的分支。