<h2>
    <strong>3、刪除分支</strong>
  </h2>
  <p style="margin-left: 30.0px;">既然你的工作成果已經合併了，也就不再需要此功能的分支了， 你可以在議題追蹤系統中關閉該議題，然後刪除這個分支：</p>
</div>
<div class="listingblock">
  <div class="content">
    <blockquote>
      <p class="highlight">
        <span style="color: rgb(0,0,255);">
          <code class="language-console">$ git branch -d [<span style="color: rgb(0,0,255);">branch名稱</span>]</code>
        </span>
      </p>
    </blockquote>
 <h2>
      <strong>4、修改repository name</strong>
    </h2>
    <blockquote>
      <p>
        <code>
          <span style="color: rgb(0,0,255);">
            <span>$ </span>git remote set-url origin [新的URL]    </span>
        </code>
      </p>
      <p>
        <span style="color: rgb(51,51,51);">將主支修改成新URL(新repository name會產生一個新的URL)</span>
      </p>
    </blockquote>
    <blockquote>
      <p>
        <code>
          <span style="color: rgb(0,0,255);">
            <span>$ </span>git remote -v    </span>
        </code>
      </p>
      <p>
        <span style="color: rgb(51,51,51);">查看是否成功修改 repository name</span>
      </p>
    </blockquote>
<h2>
      <strong>5、分享repository</strong>
    </h2>
    <blockquote>
      <p>
        <strong>點選Clone，複製網址</strong>
      </p>
      <p>
        <strong>
          <span style="color: rgb(0,0,255);">$ </span>
          <span style="color: rgb(0,0,255);">git clone _____________ <span style="color: rgb(0,0,255);">[複製的網址]</span>
          </span>
        </strong>
      </p>
      <p>
        <strong>一般只有第一次載下整個Repository使用Clone, 後來一般都使用pull較節約效能</strong>
      </p>
    </blockquote>
    <h3>參考資料:</h3>
    <p style="margin-left: 30.0px;">1.<a href="https://git-scm.com/book/zh-tw/v2/%25E4%25BD%25BF%25E7%2594%25A8-Git-%25E5%2588%2586%25E6%2594%25AF-%25E5%2588%2586%25E6%2594%25AF%25E5%2592%258C%25E5%2590%2588%25E4%25BD%25B5%25E7%259A%2584%25E5%259F%25BA%25E6%259C%25AC%25E7%2594%25A8%25E6%25B3%2595">使用-Git-分支-分支和合併的基本用法</a>
    </p>
    <p style="margin-left: 30.0px;">2. <a href="https://ithelp.ithome.com.tw/articles/10156301">新手專用的git常用指令</a>
    </p>
    <p style="margin-left: 30.0px;">
      <br/>
    </p>
    <p>
      <br/>
    </p>
  </div>
</div>