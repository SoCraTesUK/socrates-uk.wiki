Real World Haskell 
	http://pv.bstu.ru/flp/RealWorldHaskell.pdf

Haskell OS
	https://www.haskell.org/platform/index.html

Haskell linux
	https://www.haskell.org/platform/linux.html

	sudo apt-get install haskell-platform

GHC has three main components:

	ghc
		An optimizing compiler that generates fast native code

	ghci
		An interactive interpreter and debugger

	runghc
		A program for running Haskell programs as scripts, without needing to compile them first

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