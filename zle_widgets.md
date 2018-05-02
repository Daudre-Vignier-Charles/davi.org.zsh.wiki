## ZLE widgets

#### 1. Automatic closing of parentheses and quotation marks.

When you type one of the symbols ** ([{"**, the corresponding closing symbol **)]}" ** will be automatically added.

The ZLE widget backward_kill_char is replaced to handle this behavior.

#### 2. Code insertion :

** NOTE **: When inserting code, the cursor will always be placed optimally in the inserted code.

- **Alt** + **!** + **

	Insert `printf "\n"`

- **Alt** + **!** + **i**

	Inserts a conditional **if** structure.

- **Alt** + **!** + **w**

	Insert a **while** loop.

- **Alt** + **!** + **f**

	Insert a **for** loop.

- **Alt** + **!** + **c**

	Insert a conditional **case** structure.

#### 3. Git shortcuts

- **Alt** + **:** + **:**

	git status
	
- **Alt** + **:** + **;**

	git add
	
- **Alt** + **:** + **!**

	git commit

- **Alt** + **:** + **m**

	git push $remote master
	
- **Alt** + **:** + **\***

	git push $repo $currentbranch

- **Alt** + **:** + **l**

	git pull $repo master