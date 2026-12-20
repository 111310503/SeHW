# Lean 證明練習：合取交換律

## Lean 證明了什麼？

我選擇 [Minilib.Logic 的 `and_comm`](https://github.com/ccc-lean/lean-minilib/blob/main/Minilib/Logic.lean#L43-L44)。這個定理是 **合取交換律**：對任意命題 `p` 和 `q`，「`p` 和 `q` 都成立」等價於「`q` 和 `p` 都成立」，也就是 `p ∧ q ↔ q ∧ p`。

`∧` 代表「而且」，`↔` 代表「若且唯若」。所以這題要證明的是：**只要有其中一種順序的證明，就能把它轉成另一種順序的證明**。它沒有說任意的 `p` 或 `q` 本身一定為真。

## 逐步看證明

Minilib 的原始程式把兩個方向寫在同一對角括號裡。我把相同推理展開成下面的寫法，方便觀察 Lean 的證明目標：

```lean
theorem my_and_comm (p q : Prop) : p ∧ q ↔ q ∧ p := by
  constructor
  · intro hpq
    exact And.intro hpq.right hpq.left
  · intro hqp
    exact And.intro hqp.right hqp.left
```

| 步驟 | 這一步為什麼成立？ |
| --- | --- |
| `constructor` | 把「若且唯若」拆成兩個目標：`p ∧ q → q ∧ p` 和 `q ∧ p → p ∧ q`。 |
| 第一個 `intro hpq` | 假設手上有 `hpq : p ∧ q`，現在只需要證明 `q ∧ p`。 |
| `exact And.intro hpq.right hpq.left` | `hpq.right` 是 `q` 的證明，`hpq.left` 是 `p` 的證明。按「先 `q`、後 `p`」放進 `And.intro`，得到 `q ∧ p`，完成第一個方向。 |
| 第二個 `intro hqp` | 改從另一邊出發。假設 `hqp : q ∧ p`，現在要證明 `p ∧ q`。 |
| `exact And.intro hqp.right hqp.left` | 這次 `hqp.right` 是 `p` 的證明，`hqp.left` 是 `q` 的證明。照新目標的順序組合，就得到 `p ∧ q`，完成第二個方向。 |

## 為什麼這樣就算證明完畢？

這題看起來只是把 `p` 和 `q` 對調，但重點是 **兩個方向都要交出證明**。每次 `exact` 提供的都不是一句「這是真的」，而是一個型別正好符合當前目標的證明。兩個方向都填完後，原本的 `↔` 就沒有待證目標。

在 Lean 裡，命題可以看成型別，證明則是這個型別的一個值。上面的指令讓 Lean 組出證明項，Lean 的核心再檢查它是否真的符合定理宣告的型別。VS Code 裡的 Lean Infoview 可以用來觀察目標是不是都消失了，但還要確認沒有錯誤，並且沒有用 `sorry` （包括引用其他含有 `sorry` 的定理） 跳過證明。**不是看到了最後一行就算完成，而是定理要求的兩個方向都已證明，而且證明項通過檢查。**

參考：[Minilib 原始定理](https://github.com/ccc-lean/lean-minilib/blob/main/Minilib/Logic.lean#L43-L44) · [Lean 4 官方教材：Tactics](https://lean-lang.org/theorem_proving_in_lean4/Tactics/)
