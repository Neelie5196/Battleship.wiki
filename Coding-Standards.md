<h1>Coding Standards</h1>
<ol>
	<li>Indentation
		<p>Don't use spaces for indentation - use tabs!<br/>
		<code>if (g < 17 && h < 22 || i < 60) { return true; } else {System.out.println (“incorrect”) ; return false; } </code>
		<code>if (g < 17 && h < 22 ||  i < 60) 
			{
 				return true; 
			}
 			else 
			{ 
				System.out.println(“incorrect”);
	
				return false; 
			} 
		</code>
		</p>		
	</li>
	<li>Comments
		<p>According to the Ada coding standard in 2005,Programmers should include comments whenever it is difficult to understand the code without the comments.</p>
		<code>/* blah blah blah */</code>
		<code>// blah blah blah</code>
	</li>
	<li>Declarations
		<p>One declaration per line is recommended.</p>
		<code>int level; // indentation level
				int size; // size of table</code>
	</li>
</ol>