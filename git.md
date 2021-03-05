<h2>
  <strong>1、從遠端更新內容</strong>
</h2>
<ul>
  <li>
    <h3>若為協作專案，先將最新的更改內容下載下來<span style="color: rgb(51,153,102);"> ( 本機端 )</span>
    </h3>
  </li>
</ul>
<blockquote>
  <p>
    <code>
      <span style="color: rgb(0,0,255);">
        <span style="color: rgb(0,0,255);">$ </span>git pull</span>
    </code>
  </p>
</blockquote>
<p style="margin-left: 30.0px;">or</p>
<blockquote>
  <p>
    <code>
      <span style="color: rgb(0,0,255);">
        <span style="color: rgb(0,0,255);">$ </span>git pull origin [branch名稱]</span>
    </code>
  </p>
</blockquote>
<p>
  <br/>
</p>
<ul>
  <li>
    <h3>把修改的檔案加入版本控制<span style="color: rgb(51,153,102);"> ( 本機端 )</span>
    </h3>
  </li>
</ul>
<blockquote>
  <p>
    <code>
      <span style="color: rgb(0,0,255);">
        <span style="color: rgb(0,0,255);">$ </span>git add [檔案名稱]</span>
    </code>
  </p>
  <p>
    <span style="color: rgb(128,128,128);">只加入一個檔案</span>
  </p>
</blockquote>
<p style="margin-left: 30.0px;">
  <span style="color: rgb(0,51,102);">or</span>
</p>
<blockquote>
  <p>
    <code>
      <span style="color: rgb(0,0,255);">
        <span style="color: rgb(0,0,255);">$ </span>git add .</span>
    </code>
  </p>
  <p>加入所有檔案</p>
</blockquote>
<p>
  <br/>
</p>
<ul>
  <li>
    <h3>一定要先git add之後才可以打git commit指令<span style="color: rgb(51,153,102);">( 本機端 )</span>
    </h3>
  </li>
</ul>
<blockquote>
  <p>
    <code>
      <span style="color: rgb(0,0,255);">
        <span style="color: rgb(0,0,255);">$ </span>git commit </span>
    </code>
  </p>
</blockquote>
<p>
  <br/>
</p>
<ul>
  <li>
    <h3>上傳 branch<span style="color: rgb(51,153,102);"> (遠端)</span>
    </h3>
  </li>
</ul>
<blockquote>
  <p>
    <code>
      <span style="color: rgb(0,0,255);">
        <span style="color: rgb(0,0,255);">$ </span>git push</span>
    </code>
  </p>
</blockquote>
<p style="margin-left: 30.0px;">or</p>
<blockquote>
  <p>
    <span style="color: rgb(0,0,255);">
      <code>$ git push origin [branch名稱]</code>
    </span>
  </p>
</blockquote>