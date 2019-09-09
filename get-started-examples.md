![CXCHAINS](../../Images/blob/master/headers/cxchains.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**CX**](../../CX/wiki) » [**CX CHAINS**](./) » **EXAMPLES**

# Examples

In the CX source code you can find a number of increasingly complex examples that we have put together to increase your understanding:

## Hello, world!

```bash
cx --heap-initial 100 --stack-size 100 --blockchain examples/blockchain/hello-world-bc.cx
```

```bash
cx --heap-initial 100 --stack-size 100 --transaction examples/blockchain/hello-world-txn.cx
```

## Blockchain counter

```bash
cx --heap-initial 100 --stack-size 100 --blockchain examples/blockchain/counter-bc.cx
```

```bash
cx --heap-initial 100 --stack-size 100 --transaction examples/blockchain/counter-txn.cx
```

```bash
cx --heap-initial 100 --stack-size 100 --broadcast examples/blockchain/counter-txn.cx
```