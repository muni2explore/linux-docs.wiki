<ol>
<li>Download <a href="http://xdebug.org/files/xdebug-2.6.1.tgz">xdebug-2.6.1.tgz</a></li>
<li>Unpack the downloaded file with <code>tar -xvzf xdebug-2.6.1.tgz</code></li><li>Run: <code>cd xdebug-2.6.1</code></li>
<li><p>Run: <code>phpize</code> (See the <a href="/docs/faq#phpize">FAQ</a> if you don't have <code>phpize</code>.</p>
<p>As part of its output it should show:<br></p><pre>Configuring for:
...
Zend Module Api No:      20160303
Zend Extension Api No:   320160303
</pre><p></p>
<p>If it does not, you are using the wrong <code>phpize</code>. Please follow
<a href="/docs/faq#custom-phpize">this FAQ entry</a> and skip the next step.
</p>
</li><li>Run: <code>./configure</code></li>
or
<li><code>./configure --enable-xdebug CC="gcc -arch i386" CXX="g++ -arch i386"</code></li>
<li>Run: <code>make</code></li>
<li>Run: <code>cp modules/xdebug.so /Applications/AMPPS/php-7.1/lib/extensions/ext</code></li>
<li>Edit <code>/Applications/AMPPS/php-7.1/etc/php.ini</code> and add the line<br><code>zend_extension = /Applications/AMPPS/php-7.1/lib/extensions/ext/xdebug.so</code></li>
</ol>