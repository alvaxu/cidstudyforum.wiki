<h3 id="headings">标题 </h3>
<p>在文本之前添加一到六个<code>＃</code>符号就可以创建一个标题。您使用的＃号将决定标题的大小。</p>
<h1 id="这是1个号的标题">这是1个#号的标题</h1>
<h2 id="这是2个号的标题">这是2个#号的标题</h2>
<h3 id="这是3个号的标题">这是3个#号的标题</h3>
<h4 id="这是4个号的标题">这是4个#号的标题</h4>
<h5 id="这是5个号的标题">这是5个#号的标题</h5>
<h6 id="这是6个号的标题">这是6个#号的标题</h6>
<pre><code><span># 这是1个#号的标题</span>
<span>## 这是2个#号的标题</span>
<span>### 这是3个#号的标题</span>
<span>#### 这是4个#号的标题</span>
<span>##### 这是5个#号的标题</span>
<span>###### 这是6个#号的标题</span>
</code></pre>
<p>GitBook支持一种显式方式设置头部ID。大括号中使用<code>#</code>号来设置ID值(大括号前必须有一个空格)，例如：</p>
<pre><code><span>Hello {#id}
-----</span>

<span># Hello {#id}</span>

<span># Hello # {#id}</span>
</code></pre>
<h3 id="paragraphs">段落和换行符 </h3>
<p>段落是一个或多个连续的文本行，由一个或多个空白行分隔。</p>
<pre>
<code>
这里是我们开始的一条线。


此行与上面的一行通过两个换行符分隔，因此它将是一个<span>*单独的段落*</span>。
</code>
</pre>
<h3 id="emphasis">强调 </h3>
<p><em>此文本将为斜体</em>
<em>这也将是italic</em></p>
<p><strong>此文本将是粗体</strong>
<strong>这也将是bold</strong></p>
<p><del>这个文字会被划掉</del></p>
<p><em>You <strong>可以</strong>组合them</em></p>
<pre><code><span>*此文本将为斜体*</span>
<span>_这也将是italic_</span>
<span>**此文本将是粗体**</span>
<span>__这也将是bold__</span>
<span>~~这个文字会被划掉~~</span>
<span>_You**可以**组合them_</span>
</code></pre>
<h3 id="lists">列表 </h3>
<p>Markdown支持有序(编号)和无序(项目符号)列表。</p>
<h5 id="无序">无序</h5>
<p>无序列表使用星号，加号和连字符(可互换)作为列表标记：</p>
<ul>
<li>项目1</li>
<li>项目2<ul>
<li>项目2 a</li>
<li>项目2 b</li>
</ul>
</li>
</ul>
<pre><code><span>* </span>项目1
<span>* </span>项目2
  * 项目2a
  * 项目2b
</code></pre>
<h5 id="有序">有序</h5>
<p>有序列表使用数字后跟句点：</p>
<ol>
<li>Item 1</li>
<li>Item 2</li>
<li>Item 3<ul>
<li>Item 3a</li>
<li>Item 3b</li>
</ul>
</li>
</ol>
<pre><code><span>1. </span>Item 1
<span>2. </span>Item 2
<span>3. </span>Item 3
   * Item 3a
   * Item 3b
</code></pre>
<h3 id="links">链接 </h3>
<p>Markdown支持两种类型的链接：内联和引用。</p>
<p>使用方括号包围文本并使用括号括住链接网址来创建简单的链接：</p>
<p>这是<a title="标题" href="http://www.gibook.site/" target="_blank">带标题的链接（鼠标停留后显示标题）</a>与标题的内联链接。</p>
<p><a href="http://www.gibook.site/" target="_blank">链接</a>没有标题属性。</p>
<pre><code>这是[<span>带标题的链接（鼠标停留后显示标题）</span>](<span>http://www.gibook.site/ "标题"</span>)与标题的内联链接。

[<span>链接</span>](<span>http://www.gibook.site/</span>)没有标题属性。
</code></pre>
<p>链接可以指向相对路径、页面定位或绝对网址。</p>
<h5 id="其他方式">其他方式</h5>
<p>还有另一种方式来创建链接。 标题使用引用名称定义，然后在方括号中使用此引用名称，而不是链接URL：</p>
<p>这是<a title="可选标题这里" href="http://www.gibook.site/" target="_blank">一个示例</a>参考样式链接。</p>
<pre><code>这是[<span>一个示例</span>][<span>id</span>]参考样式链接。
</code></pre>
<p>然后，在文档中的任何位置（一般放在文件结尾），定义您的链接标签：</p>
<pre><code>[<span>id</span><span>]:http://www.gibook.site/ "可选标题这里"</span>
</code></pre>
<p>这样，所有用<code>[链接标题][id]</code>的链接都会引用<code>[id]:http://www.gibook.site/ "可选标题这里"</code>这个地址，一般我们将。</p>
<h3 id="images">图片 </h3>
<p>图像与链接创建的方式很类似：只需在方括号前使用感叹号即可：</p>
<p>图片:<img alt="这是图片" src="../images/logo_200.png"></p>
<pre><code>图片:![<span>这是图片</span>](<span>../images/logo_200.png</span>)
</code></pre>
<h3 id="blockquotes">引用块 </h3>
<p>使用 <code>&gt;</code> 标记符后跟一个空格开始：</p>
<p>Kanye West说：</p>
<blockquote>
<p>我们生活在未来
现在是我们的过去。</p>
</blockquote>
<pre><code>Kanye West说：

<span>&gt; 我们生活在未来</span>
<span>&gt; 现在是我们的过去。</span>
</code></pre>
<h3 id="tables">表格 </h3>
<p>用连字符<code>-</code>(第一行)分隔，然后用管道符<code>|</code>分隔每个列来创建表格：</p>
<table>
<thead>
<tr>
<th>第一标题</th>
<th>第二标题</th>
</tr>
</thead>
<tbody>
<tr>
<td>内容单元</td>
<td>内容单元</td>
</tr>
<tr>
<td>内容单元</td>
<td>内容单元</td>
</tr>
</tbody>
</table>
<pre><code>|第一标题|第二标题|
| ----- | ----- |
|内容单元|内容单元|
|内容单元|内容单元|
</code></pre>
<p>标题行的每一列中至少必须有三个连字符。</p>
<h3 id="code">代码 </h3>
<p>Markdown支持两种不同的代码块样式。
第一种方式是缩进四个空格或一个<code>tab</code>的行，而另一个种带小写波浪字符作为分隔符的行：</p>
<pre><code>```markdown
这是一个示例代码块。

    继续这里。

```
</code></pre><h5 id="受防护的代码块">受防护的代码块</h5>
<p>您可以通过在代码块之前和之后放置三个反引号<code>``` </code>来创建围起来的代码块。
我们建议在代码块之前和之后放置空行，以使原始格式化更容易阅读。</p>
<pre><code><span><span>function</span> <span>test</span>(<span></span>)</span>{
      <span>console</span>.log(<span>"注意这个函数之前的空行？"</span>)
}
</code></pre>
<pre><code>    ```javascript
    function test(){
          console.log("注意这个函数之前的空行？")
    }
    ```
</code></pre><h5 id="语法高亮">语法高亮</h5>
<p>您可以添加可选的语言标识符，以在受保护的代码块中启用语法突出显示。</p>
<p>例如，以语法高亮Ruby代码：</p>
<pre><code><span>require</span> <span>'redcarpet'</span>
markdown = Redcarpet.new(<span>"Hello World!"</span>)
puts markdown.to_html
</code></pre>
<pre><code>```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```
</code></pre><h5 id="内联代码">内联代码</h5>
<p>文本短语可以通过用反引号包围它们来标记为代码, 下面的<code>gitbook</code>和<code>text</code>就是个例子：</p>
<pre><code> 使用`gitbook`在markdown中转换`text`
 语法到HTML。
</code></pre><h3 id="footnotes">脚注 </h3>
<p>GitBook支持简单的脚注语法。 
脚注是对当前整个页面有效。</p>
<p>脚注参考前的文本。<sup><a id="reffn_a2" href="#fn_a2">a2</a></sup></p>
<pre><code>脚注参考前的文本。[^2]

[<span>^2</span><span>]:评论要包括在脚注中。</span>
</code></pre>
<h3 id="html">HTML </h3>
<p>GitBook支持在您的文本中使用原始HTML，不处理HTML中的Markdown语法：</p>
<div>
Markdown这里不会**解析**
</div>

<pre><code>&lt;div&gt;
Markdown这里不会**解析**
&lt;/div&gt;
</code></pre>
<h3 id="dividingLine">分隔线 </h3>
<p>可以在一行中用三个以上的星号、减号、底线来建立一个分隔线，行内不能有其他东西。你也可以在星号或是减号中间插入空格。下面每种写法都可以建立分隔线：</p>
<pre><code>
<span>***</span>
<span>*******</span>
<span>* * * * * *</span>
<span>------</span>
<span>______</span>
</code></pre>
<h3 id="忽略markdown格式">忽略Markdown格式</h3>
<p>如果需要忽略Markdown格式，也就是转义Markdown的关键字，只需要在Markdown关键字前使用反斜杠 <code>\</code> 即可。</p>
<pre><code>Let's rename \*our-new-project\* to \*our-old-project\*.
</code></pre>    