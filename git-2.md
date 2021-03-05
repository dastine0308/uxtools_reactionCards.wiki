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