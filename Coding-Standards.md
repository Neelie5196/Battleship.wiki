<h1>Coding Standards</h1>
<ol>
	<li>Indentation</li>
	<p>Don't use spaces for indentation - use tabs!</p>
        <p><strong>Bad Example</strong</p>
        <p><code>if (...) { return true; } else {...) ; return false; } </code></p>
        <p><strong>Good Example</strong</p>
        <pre>if (...) 
{
    return true; 
}
else 
{ 
    ...;
    return false; 
} 
		</pre>
	<li>Comments</li>
	<p>According to the Ada coding standard in 2005,Programmers should include comments whenever it is difficult to understand the code without the comments.</p>
	
	<p>
	Block comments:<br/>
	<code>/* blah</code><br/>
	<code>* blah</code><br/>
	<code>* blah</code><br/>
	<code>*/</code>
	</p>

	<p>
	Single line comments:<br/>
	<code>// blah blah blah</code>
	</p>
	
	<p>
	Documentation comments:<br/>
	<code>///blah</code><br/>
	<code>///blah</code><br/>
	<code>///blah</code>
	<p>

	<li>Declarations</li>
	<p>One declaration per line.</p>
	<p>
	<code>int level; // indentation level</code><br />
	<code>int size; // size of table</code>
	</p>
	
	<p>
	Class and Interface Declarations<br/>
	- no space between a method name and the parenthesis "(" stating its parameter list.<br/>
	- Opening brace "{" appears in the next line after the declaration statement.<br/>
	- Closing brace"}" starts a line by itself indented to math its corresponding opening brace.<br/>
	</p>

	<p>
	<code>class MySample : MyClass, MyInterface</code><br/>
	<br/>
	<code>public MySample(int myInt)</code><br/>
	<code>{</code><br/>
		<code>this.myInt = myInt;</code><br/>
	<code>}</code><br/>
	<br/>
	<code>void EmptyMethod()</code><br/>
	<code>{</code><br/>
	<code>}</code>
	</p>

	<li>Naming Conventions</li>
	<p>
	Use Pascal casing for class, method, interface, enum, property and event names<br/>
	* Capitalize first character of each word<br/>
	<code>ClassName</code>
	</p>

	<p>
	Use Camel Casing for variable, parameter, field names.<br/>
	* Capitalize the first character of each word except the first one.<br/>
	<code>varName</code><br/>
	<p>
</ol>