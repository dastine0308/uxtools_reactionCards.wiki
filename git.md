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

<h2>
  <strong>2、合併分支</strong>
</h2>
<blockquote>
  <p class="highlight">
    <code>
      <span style="color: rgb(0,0,255);">$ git checkout [合併目的地的分支</span>
      <span style="color: rgb(0,0,255);">]</span>
    </code>
  </p>
  <p class="highlight">
    <span style="color: rgb(78,68,60);">切回合併目的地的</span>
    <span style="color: rgb(78,68,60);">分支</span>
  </p>
</blockquote>
<blockquote>
  <p class="highlight">
    <span style="color: rgb(0,0,255);">
      <code class="language-console">$ git merge [要合併的<span style="color: rgb(0,0,255);">branch名稱</span>]</code>
    </span>
  </p>
  <p class="highlight">
    <code style="color: rgb(78,68,60);">執行 git merge</code>
    <span style="color: rgb(78,68,60);"> 命令</span>
  </p>
</blockquote>
<p style="margin-left: 30.0px;">
  <br/>
</p>
<ul>
  <li>
    <h2>
      <strong>建議以 <code class="highlighter-rouge">master</code> 合併兩個 branch ，不建議 branch 合併 branch<span style="color: rgb(73,78,82);">   </span>
      </strong>(EX : cat branch &amp; dog branch)</h2>
  </li>
</ul>
<h5 style="margin-left: 30.0px;">
  <code class="highlighter-rouge">因為cat</code> 跟 <code class="highlighter-rouge">dog</code> 這兩個分支都是來自 <code class="highlighter-rouge">master</code> 分支，可以想像成是「<code class="highlighter-rouge">cat</code> 分支跟 <code class="highlighter-rouge">dog</code> 分支啊，你們身上都流著我 <code class="highlighter-rouge">master</code> 的血…」的意思，所以如果是 <code class="highlighter-rouge">master</code> 不管是要合併 <code class="highlighter-rouge">cat</code> 或是 <code class="highlighter-rouge">dog</code> 分支，Git 會直接使用快轉模式（Fast Forward）進行合併，說得白一點就是 <code class="highlighter-rouge">master</code> 直接「收割」 <code class="highlighter-rouge">cat</code> 或 <code class="highlighter-rouge">dog</code> 的成果了。</h5>
<h5 style="margin-left: 30.0px;">但如果是 <code class="highlighter-rouge">cat</code> 跟 <code class="highlighter-rouge">dog</code> 這兩個分支要互相合併就不一樣了，雖然它們有同樣的來源，但各自長大之後要合併就不會這麼順利了（想想看要你把你的家產跟你哥哥或姐姐的家產合併在一起…）。在這個情況下，Git 會產生一個額外的 Commit 來處理這件事。一般的 Commit 只會指向某一個 Commit，但這個 Commit 會指向二個 Commit，明確的標記是來自哪兩個分支，親兄弟也是要明算帳啊！</h5>
<h3 style="margin-left: 30.0px;">
  <span style="color: rgb(73,78,82);">→ 以 master 當作中間人，兩個 branch 分支分別 merge 到 master上，push </span>後再建立新的 branch (新功能)，舊的 branch (舊功能) 就可以刪掉了。</h3>
<p>
  <br/>
</p>
<p style="margin-left: 30.0px;">
  <span style="color: rgb(73,78,82);">(觀念釐清 : 所謂的「合併分支」，其實是合併「分支指向的那個 Commit」。分支只是一張貼紙，它是沒辦法被合併的，只是我們會用「合併分支」這個說法，畢竟它比較「合併 Commit」來得容易想像。)</span>
</p>
<h2>
  <strong>[狀況題]合併分支時產生衝突怎麼辦?</strong>
</h2>
<p>
  <br/>
</p>
<div class="paragraph">
  <p style="margin-left: 30.0px;">有時候合併過程並不會如此順利， 如果在不同的分支中都修改了同一個檔案的同一部分，Git 就無法乾淨地合併它們； 如果你在解決議題 #53 的過程中修改了 <code>hotfix</code> 中也修改過的部分，將得到類似下面的「合併衝突」結果：</p>
</div>
<p>
  <br/>
</p>
<div class="listingblock">
  <div class="content">
    <blockquote>
      <p>
        <span style="color: rgb(0,0,255);">
          <code>
            <sub>$ git merge iss53</sub>
          </code>
        </span>
        <br/>
        <span style="color: rgb(255,0,0);">
          <code>
            <sub>Auto-merging index.html</sub>
          </code>
        </span>
        <br/>
        <code>
          <sub>
            <span style="color: rgb(255,0,0);">CONFLICT (content): Merge conflict in index.html</span>
          </sub>
        </code>
        <br/>
        <code>
          <sub>
            <span style="color: rgb(255,0,0);">Automatic merge failed; fix conflicts and then commit the result.</span>
          </sub>
        </code>
      </p>
    </blockquote>
    <h3 style="margin-left: 30.0px;">
      <span style="color: rgb(0,0,0);">解法 : </span>
    </h3>
    <ol>
      <li>
        <span style="color: rgb(0,0,0);">
          <span style="color: rgb(78,68,60);">使用 </span>
          <code>
            <span style="color: rgb(0,0,255);">git status <span style="color: rgb(78,68,60);">看看哪些檔案還沒有合併。它會列出所有有合併衝突且仍未解決的檔案（譯註：列在 <code>Unmerged paths:</code> 下面）； Git 會在有衝突的檔案裡加入標準的「衝突解決（conflict-resolution）」標記，因此你可以手動開啟它們以解決這些衝突</span>
            </span>
          </code>
          <br class="_mce_tagged_br"/>
        </span>
      </li>
      <li>
        <span style="color: rgb(0,0,0);">
          <span style="color: rgb(78,68,60);">在解決了每個衝突檔案裡的每個衝突後，對每個檔案執行<span style="color: rgb(0,0,255);">
              <code> </code>
            </span>
            <span style="color: rgb(0,0,255);">
              <code>git add</code>
            </span> 會將它們標記為已解決狀態， 因為預存（stage）動作代表了衝突已經解決。</span>
        </span>
      </li>
    </ol>
  </div>
</div>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<div class="paragraph">