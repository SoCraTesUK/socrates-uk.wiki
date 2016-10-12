Real World Haskell <br/>

	http://pv.bstu.ru/flp/RealWorldHaskell.pdf

Haskell MacOSX<br/>

	https://www.haskell.org/platform/index.html

Haskell Linux<br/>

	https://www.haskell.org/platform/linux.html
	sudo apt-get install haskell-platform

Getting Started<br/>

	http://stackoverflow.com/questions/1012573/getting-started-with-haskell

Haskel IDEs<br/>

	https://wiki.haskell.org/IDEs
	IntelliJ
		https://wiki.haskell.org/IDEs#IntelliJ_plugin_for_Haskell
	EclipseFP plugin for Eclipse IDE
		http://eclipsefp.github.com/

<br/>
Haskell koans<br/>

	https://t.co/Qjmh8XY2qd

<br/>
How I start my first Haskell project

        https://howistart.org/posts/haskell/1

<br/>
Haskell Stack - easier way to create, build and run Haskell projects

        https://docs.haskellstack.org/en/stable/README/ (all platforms)

<br/>
Try Haskell - online interactive Haskell tutorial<br/>

	https://tryhaskell.org
<br/>
A recommended path for learning Haskell

	https://github.com/awgn/learnhaskell
<br/>

Haskell Hoogle

	https://www.haskell.org/hoogle/
<br/>
Frege (Haskell for the JVM)<br/>

	https://github.com/Frege/frege<br/>
<br/>
	Build instructions<br/>

	https://github.com/Frege/frege/wiki/Contributing-to-Frege
	git clone https://github.com/Frege/frege.git
	Download latest frege-nnn.jar from https://github.com/Frege/frege/releases/
	$ make runtime compiler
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