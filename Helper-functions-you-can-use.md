NOTE: the github markdown renderer won't include the first 4 spaces in a function but do do that for code cleanliness
**!=(type, type)**

code:<br>
#func !=(a, b);<br>
    var = ==(a, b);<br>
    return(!(var));<br>
#endfunc;<br>
in: print(!=(7, 77.576576));<br>
out: True

**spaces(num)**

code:<br>
#func spaces(am);<br>
    #loop(am);<br>
	print();<br>
    #endloop;<br>
    return();<br>
#endfunc;<br>
in: spaces(8);<br>
out(<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
)<br>