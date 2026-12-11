# Branch `integration` (fork mercurio-sistemi)

`origin/master` + merge, uno per volta, dei branch delle PR aperte su goetas-webservices/xsd2php
che servono a ImmobiNet:

- #198 `fix/array-default-when-required`
- #203 `fix/validator-choice-not-null`
- #204 `fix/setter-array-docblock-simple-type`
- #205 `fix/value-method-docblock`

Quando goetas mergia una PR: `git fetch origin && git merge origin/master` (i commit sono gli
stessi, il merge è pulito; se è stata fatta una squash, risolvere tenendo la versione upstream) e
togliere la riga qui sopra. Per aggiungere una PR: `git merge --no-ff <branch-della-pr>`.
Non committare altro qui: ogni modifica va in un branch di PR separato, una per commit.
