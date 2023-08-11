# WinWin 게시판 글 수정처리
 ## 목차
## 📌구현 내용


## 글수정페이지 👇




<details>
<summary>CsController </summary>
<div markdown="1">

```

    // 수정페이지
    @GetMapping("/modify")
    public String modifyForm(Long csNumber, Model model) {
        CsVo csVo = csService.findCs(csNumber);
        model.addAttribute("cs", csVo);
        return "cs/csModify";
    }

    @PostMapping("/modify")
    public RedirectView modify(CsDto csDto, RedirectAttributes redirectAttributes) {
        try {
            csService.modify(csDto);
        } catch (Exception e) {
            e.printStackTrace();
        }
        redirectAttributes.addAttribute("csNumber", csDto.getCsNumber());
        return new RedirectView("/cs/read");
    }

    @GetMapping("/remove")
    public RedirectView remove(Long csNumber, RedirectAttributes redirectAttributes) {
        csService.remove(csNumber);
        return new RedirectView("/cs/main");
    }





}

```

</div>
</details>


<details>
<summary>CsMapper </summary>
<div markdown="1">

```

//    수정
    public void update(CsDto csDto);

```

</div>
</details>


<details>
<summary>CsMapper.xml </summary>
<div markdown="1">

```

 <!-- 게시글 수정 -->
    <update id="update">
        UPDATE CS
        SET CS_TITLE   = #{csTitle},
            CS_CONTENT = #{csContent}
        WHERE CS_NUMBER = #{csNumber}
    </update>


    <delete id="delete">
        DELETE
        FROM CS
        WHERE CS_NUMBER = #{csNumber}
    </delete>

```

</div>
</details>



<details>
<summary>QnA 글 수정하기</summary>
<div markdown="1">

![문의사항 글 수정하기 ](https://github.com/dnjsckdtlr/winwin/assets/118125610/a1e8ffd0-d50f-413d-a96d-7ed45a170380)

</div>
</details>



