Real World Haskell <br/>
	http://pv.bstu.ru/flp/RealWorldHaskell.pdf<br/>

Haskell OS<br/>
	https://www.haskell.org/platform/index.html<br/>

Haskell linux<br/>
	https://www.haskell.org/platform/linux.html<br/>
<br/>
	sudo apt-get install haskell-platform<br/>
<br/>
GHC has three main components:<br/>

	ghc
		An optimizing compiler that generates fast native code

	ghci
		An interactive interpreter and debugger

	runghc
		A program for running Haskell programs as scripts, without needing to 
                compile them first

Commands for command-line<br/>

	ghci --version
		The Glorious Glasgow Haskell Compilation System, version 7.6.3

	ghc --version 
		The Glorious Glasgow Haskell Compilation System, version 7.6.3

	runghc --version
		runghc 7.6.3

	:h or :?
		Help command

	:set prompt "java> "
		Change the prompt from ghci into java

	:module + Data.Ratio or :m +Data.Ratio
		Loaded module Data.Ratio

	:t 
		Helps query the type of any entity

	** and ^ are the same