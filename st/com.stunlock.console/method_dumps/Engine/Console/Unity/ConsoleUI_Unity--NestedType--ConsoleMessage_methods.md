Type: ConsoleMessage


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage
	System.Void .ctor(System.String formattedText)
		System.Collections.Generic.Queue`1<System.String> queue = new System.Collections.Generic.Queue`1<System.String>()

		queue..ctor()
		this.UnwrittenRows = queue
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this.WrittenRows = list

		base..ctor()
		System.Int32 m_stringLength = formattedText.m_stringLength
		System.Int64 local6 = 1
		this.MessageLength = m_stringLength
		System.Char[] local7 = new System.Char[1]
		System.Int64 local8 = 10
		local7[0] = local8

		System.String[] stringArray = formattedText.Split(local7) //(Char[] separator)
		ulong local11 = 0

		if (this.MessageLength > 0x2710)
		    System.Int32 length = stringArray.Length

		    if (local11 < length)
		        System.String string = stringArray[local11]

		        System.Boolean boolean = System.String.Equals("", "") //(String a, String b)

		        if (boolean == False)

		            System.String string2 = System.String.Concat("
                    ", string) //(String str0, String str1)
		        endif
                

		        System.String string3 = System.String.Concat("", string) //(String str0, String str1)
		        local11 += 1
		    endif
            

		    System.Int32 int32 = Engine.Console.Unity.ConsoleUI_Unity.CountInstances("
            --TRIMMED DUE TO MESSAGE BEING TOO LONG, COPIED MESSAGES ARE STILL FULL LENGTH--", "<color") //(String str, String toMatch)

		    System.Int32 int322 = Engine.Console.Unity.ConsoleUI_Unity.CountInstances("
            --TRIMMED DUE TO MESSAGE BEING TOO LONG, COPIED MESSAGES ARE STILL FULL LENGTH--", "</color") //(String str, String toMatch)

		    if (int32 <= int322)
                goto INSN_183DE126F
            endif

		    System.String string4 = System.String.Concat("
            --TRIMMED DUE TO MESSAGE BEING TOO LONG, COPIED MESSAGES ARE STILL FULL LENGTH--", "</color>") //(String str0, String str1)

		    System.Int32 int323 = Engine.Console.Unity.ConsoleUI_Unity.CountInstances(string4, "<color") //(String str, String toMatch)
		    int32 = int323

		    System.Int32 int324 = Engine.Console.Unity.ConsoleUI_Unity.CountInstances(string4, "</color") //(String str, String toMatch)

		    INSN_183DE126F:

		    System.String string5 = System.String.Concat("", string4) //(String str0, String str1)
		    System.Int64 local33 = 1
		    System.Char[] local34 = new System.Char[1]
		    System.Int64 local35 = 10
		    local34[0] = local35

		    System.String[] stringArray2 = string5.Split(local34) //(Char[] separator)
		endif
        
		System.Int32 length2 = stringArray.Length

		if (local11 >= length2)
            goto INSN_183DE130E
        endif
		System.String string6 = stringArray[local11]

		local11.Enqueue(string6) //(T item)
		local11 += 1

		INSN_183DE130E:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage
	System.String WriteUnwrittenRow()
		System.Collections.Generic.Queue`1<System.String> unwrittenRows = this.UnwrittenRows

		if ( != 0)

		    System.String string = unwrittenRows.Dequeue()
		    System.Collections.Generic.List`1<System.String> writtenRows = this.WrittenRows

		    writtenRows.Add(string) //(T item)
		    return string
		    throw new System.NullReferenceException()
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("ConsoleUI: Tried to write too many rows.") //(String message)


