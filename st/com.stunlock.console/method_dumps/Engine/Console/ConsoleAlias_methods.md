Type: ConsoleAlias


	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleAlias
	System.Void .ctor(System.String alias, System.String fullCommandString)

		base..ctor()
		this.Alias = alias
		this.FullCommandString = fullCommandString
		System.String fullCommandString = this.FullCommandString

		System.String[] stringArray = Engine.Console.ConsoleAlias.SplitCommandString(fullCommandString) //(String fullCommandString)
		this.Commands = stringArray



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleAlias
	static System.String[] SplitCommandString(System.String fullCommandString)
		System.String[] local1 = new System.String[1]

		if (";" != 0)

		    if (local1 == 0)
                goto INSN_182866053
            endif
		endif
        
		local1[0] = ";"
		System.Int32 1 = 1

		System.String[] stringArray = fullCommandString.Split(local1, 1) //(String[] separator, StringSplitOptions options)
		ulong local4 = 0
		System.Int32 32 = 32
		System.Int32 length = stringArray.Length

		if (local4 >= length)
            goto INSN_182866030
        endif
		System.String string = stringArray[local4]
		System.Char[] local7 = new System.Char[1]
		local7[0] = 32

		System.String string2 = string.TrimStart(local7) //(Char[] trimChars)

		if (string2 == 0)
            goto INSN_182866012
        endif

		if (string2 == 0)
            goto INSN_182866073
        endif

		INSN_182866012:
		local4 += 1

		INSN_182866030:
		return stringArray
		throw new System.NullReferenceException()

		INSN_182866053:

		INSN_182866073:


