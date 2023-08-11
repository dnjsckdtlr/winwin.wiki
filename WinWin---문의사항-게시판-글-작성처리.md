# WinWin 게시판 글 보기
 ## 목차
## 📌구현 내용


## 글작성페이지 👇


<details>
<summary>CsController </summary>
<div markdown="1">

```

    * 글 작성페이지
    @GetMapping("/write")
    public String csWriteForm(HttpServletRequest req) {

        return "cs/csWrite";
    }

    @PostMapping("/write")
    public RedirectView csWrite(CsDto csDto, HttpServletRequest req) {
        Long userNumber = (Long) req.getSession().getAttribute("userNumber");
        csDto.setUserNumber(userNumber);
        csService.register(csDto);

        return new RedirectView("/cs/main");
    }


```

</div>
</details>



<details>
<summary>CsMapper.xml</summary>
<div markdown="1">

```
   * 글 등록하기 
   <insert id="insert">
        <selectKey keyProperty="csNumber" order="BEFORE" resultType="long">
            select SEQ_CS.nextval from dual
        </selectKey>
        INSERT INTO CS(CS_NUMBER, CS_TITLE, CS_CONTENT, USER_NUMBER)
        VALUES (#{csNumber}, #{csTitle}, #{csContent}, #{userNumber})
    </insert>


```

</div>
</details>

<details>
<summary>QnA 글 작성하기</summary>
<div markdown="1">

![문의사항 글 작성하기](https://github.com/dnjsckdtlr/winwin/assets/118125610/9a1493c5-a565-4151-bb88-68e80ec9b36e)

</div>
</details>