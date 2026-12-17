# varel-status-scan examples

Worked examples for varel-status-scan: each one shows a small input with a status scan problem and the exact report it produces.

## Example 1

```
$ varel-status-scan sample1.txt
varel-status-scan: line 1: fix (status scan)
```

Exit status: 1.

## Example 2

```
$ varel-status-scan sample2.txt
varel-status-scan: line 2: warn (status scan)
```

Exit status: 1.

## Example 3

```
$ varel-status-scan sample3.txt
varel-status-scan: line 3: fix (status scan)
```

Exit status: 1.

