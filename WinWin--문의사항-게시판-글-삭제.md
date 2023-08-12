# WinWin 게시판 글 삭제
 ## 목차
## 📌구현 내용


## 글삭제페이지 👇


<details>
<summary>CsReplyRestController</summary>
<div markdown="1">

```
@GetMapping("/{commentNumber}")
    public CsReplyVo commentView(@PathVariable("commentNumber") Long commentNumber) {
        return csReplyService.findComment(commentNumber);
    }


    @DeleteMapping("/{commentNumber}")
    public void commentRemove(@PathVariable("commentNumber") Long commentNumber) {
        csReplyService.remove(commentNumber);
    }
  

```

</div>
</details>



<details>
<summary>CsCommentDto</summary>
<div markdown="1">

```
public class CsCommentDto {
    private Long commentNumber;
    private String commentContent;
    private String commentDate;
    private Long userNumber;
    private Long csNumber;
}

```

</div>
</details>

<details>
<summary>CsCommentMapper</summary>
<div markdown="1">

```
//     삭제
    public void delete(Long commentNumber);
}

```

</div>
</details>


<details>
<summary>CsCommentMapperxml</summary>
<div markdown="1">

```
//     삭제
    public void delete(Long commentNumber);
}

```

</div>
</details>