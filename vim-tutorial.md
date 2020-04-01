<pre style="word-wrap: break-word; white-space: pre-wrap;">Tutorial for Emmet.vim

                                                    mattn &lt;mattn.jp@gmail.com&gt;

1. Expand an Abbreviation

  Type the abbreviation as 'div&gt;p#foo$*3&gt;a' and type '&lt;c-y&gt;,'.
  ---------------------
  &lt;div&gt;
      &lt;p id="foo1"&gt;
          &lt;a href=""&gt;&lt;/a&gt;
      &lt;/p&gt;
      &lt;p id="foo2"&gt;
          &lt;a href=""&gt;&lt;/a&gt;
      &lt;/p&gt;
      &lt;p id="foo3"&gt;
          &lt;a href=""&gt;&lt;/a&gt;
      &lt;/p&gt;
  &lt;/div&gt;
  ---------------------

2. Wrap with an Abbreviation

  Write as below.
  ---------------------
  test1
  test2
  test3
  ---------------------
  Then do visual select(line wise) and type '&lt;c-y&gt;,'.
  Once you get to the 'Tag:' prompt, type 'ul&gt;li*'.
  ---------------------
  &lt;ul&gt;
      &lt;li&gt;test1&lt;/li&gt;
      &lt;li&gt;test2&lt;/li&gt;
      &lt;li&gt;test3&lt;/li&gt;
  &lt;/ul&gt;
  ---------------------

  If you type a tag, such as 'blockquote', then you'll see the following:
  ---------------------
  &lt;blockquote&gt;
      test1
      test2
      test3
  &lt;/blockquote&gt;
  ---------------------

3. Balance a Tag Inward

  type '&lt;c-y&gt;d' in insert mode.

4. Balance a Tag Outward

  type '&lt;c-y&gt;D' in insert mode.

5. Go to the Next Edit Point

  type '&lt;c-y&gt;n' in insert mode.

6. Go to the Previous Edit Point

  type '&lt;c-y&gt;N' in insert mode.

7. Update an &lt;img&gt;’s Size

  Move cursor to the img tag.
  ---------------------
  &lt;img src="foo.png" /&gt;
  ---------------------
  Type '&lt;c-y&gt;i' on img tag
  ---------------------
  &lt;img src="foo.png" width="32" height="48" /&gt;
  ---------------------

8. Merge Lines

  select the lines, which include '&lt;li&gt;'
  ---------------------
  &lt;ul&gt;
  	&lt;li class="list1"&gt;&lt;/li&gt;
  	&lt;li class="list2"&gt;&lt;/li&gt;
  	&lt;li class="list3"&gt;&lt;/li&gt;
  &lt;/ul&gt;
  ---------------------
  and then type '&lt;c-y&gt;m'
  ---------------------
  &lt;ul&gt;
  	&lt;li class="list1"&gt;&lt;/li&gt;&lt;li class="list2"&gt;&lt;/li&gt;&lt;li class="list3"&gt;&lt;/li&gt;
  &lt;/ul&gt;
  ---------------------

9. Remove a Tag

  Move cursor in block
  ---------------------
  &lt;div class="foo"&gt;
  	&lt;a&gt;cursor is here&lt;/a&gt;
  &lt;/div&gt;
  ---------------------
  Type '&lt;c-y&gt;k' in insert mode.
  ---------------------
  &lt;div class="foo"&gt;

  &lt;/div&gt;
  ---------------------

  And type '&lt;c-y&gt;k' in there again.
  ---------------------

  ---------------------

10. Split/Join Tag

  Move the cursor inside block
  ---------------------
  &lt;div class="foo"&gt;
  	cursor is here
  &lt;/div&gt;
  ---------------------
  Type '&lt;c-y&gt;j' in insert mode.
  ---------------------
  &lt;div class="foo"/&gt;
  ---------------------

  And then type '&lt;c-y&gt;j' in there again.
  ---------------------
  &lt;div class="foo"&gt;
  &lt;/div&gt;
  ---------------------

11. Toggle Comment

  Move cursor inside the block
  ---------------------
  &lt;div&gt;
  	hello world
  &lt;/div&gt;
  ---------------------
  Type '&lt;c-y&gt;/' in insert mode.
  ---------------------
  &lt;!-- &lt;div&gt;
  	hello world
  &lt;/div&gt; --&gt;
  ---------------------
  Type '&lt;c-y&gt;/' in there again.
  ---------------------
  &lt;div&gt;
  	hello world
  &lt;/div&gt;
  ---------------------

12. Make an anchor from a URL

  Move cursor to URL
  ---------------------
  http://www.google.com/
  ---------------------
  Type '&lt;c-y&gt;a'
  ---------------------
  &lt;a href="http://www.google.com/"&gt;Google&lt;/a&gt;
  ---------------------

13. Make some quoted text from a URL

  Move cursor to the URL
  ---------------------
  http://github.com/
  ---------------------
  Type '&lt;c-y&gt;A'
  ---------------------
  &lt;blockquote class="quote"&gt;
  	&lt;a href="http://github.com/"&gt;Secure source code hosting and collaborative development - GitHub&lt;/a&gt;&lt;br /&gt;
  	&lt;p&gt;How does it work? Get up and running in seconds by forking a project, pushing an existing repository...&lt;/p&gt;
  	&lt;cite&gt;http://github.com/&lt;/cite&gt;
  &lt;/blockquote&gt;
  ---------------------

14. Installing emmet.vim for the language you are using:

  # cd ~/.vim
  # unzip emmet-vim.zip

  Or if you are using pathogen.vim:

  # cd ~/.vim/bundle # or make directory
  # unzip /path/to/emmet-vim.zip

  Or if you get the sources from the repository:

  # cd ~/.vim/bundle # or make directory
  # git clone http://github.com/mattn/emmet-vim.git

15. Enable emmet.vim for the language you using.

  You can customize the behavior of the languages you are using.

  ---------------------
  # cat &gt;&gt; ~/.vimrc
  let g:user_emmet_settings = {
  \  'php' : {
  \    'extends' : 'html',
  \    'filters' : 'c',
  \  },
  \  'xml' : {
  \    'extends' : 'html',
  \  },
  \  'haml' : {
  \    'extends' : 'html',
  \  },
  \}
  ---------------------
</pre>