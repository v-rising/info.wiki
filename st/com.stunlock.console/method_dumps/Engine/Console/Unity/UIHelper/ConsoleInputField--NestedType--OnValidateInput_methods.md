Type: OnValidateInput


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
	System.Char Invoke(System.String text, System.Int32 charIndex, System.Char addedChar)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_183DE6B48
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_183DE674E
        endif
		throw new System.ExecutionEngineException()

		INSN_183DE674E:
		  = local10.

		if (local12 == 0)
            goto INSN_183DE6780
        endif

		if (local10 == 3)
            goto INSN_183DE6AFE
        endif

		INSN_183DE6780:

		if (local11 == 3)
            goto INSN_183DE6921
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_183DE6AFE
        endif

		if ( == 0)
            goto INSN_183DE6AFE
        endif
		System.Reflection.MethodInfo method_info = local10.method_info

		if (local13 == 0)
            goto INSN_183DE686D
        endif

		if (local13 == 0)
            goto INSN_183DE683C
        endif
		ulong local15 = 0
		System.IntPtr invoke_impl = local10.invoke_impl

		if (local15 >= local17)
            goto INSN_183DE6807
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_183DE681C
        endif
		local15 += 1

		INSN_183DE6807:
		  = local15.

		INSN_183DE681C:
		invoke_impl += invoke_impl
		method_info += constant11
		  = method_info.

		INSN_183DE683C:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE686D:

		if (constant13 == 0)
            goto INSN_183DE68F7
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_183DE68B7
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_183DE68DB
        endif
		local18 += 1

		INSN_183DE68B7:
		  = local18.

		INSN_183DE68DB:
		charIndex += charIndex
		method_info += constant15

		INSN_183DE68F7:
		 += 312
		 += method_info
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE6921:

		if (method_info == 0)
            goto INSN_183DE6AFE
        endif
		System.Int64 local20 = 0xFFFF

		if (local10.method_info == local20)
            goto INSN_183DE6767
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (text != 1)
            goto INSN_183DE6767
        endif

		if ( == 0)
            goto INSN_183DE6767
        endif

		if (constant19 == 0)
            goto INSN_183DE6A4C
        endif

		if (constant19 == 0)
            goto INSN_183DE6A11
        endif
		ulong local22 = 0

		if (local22 >= local24)
            goto INSN_183DE69B8
        endif
		local22 += local22

		if (local22 == local24)
            goto INSN_183DE69F5
        endif
		local22 += 1

		INSN_183DE69B8:
		  = local22.

		INSN_183DE69F5:
		text += text
		 += 312
		 += constant24

		INSN_183DE6A11:
		 += 20
		 += constant27
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE6A4C:

		if (constant28 == 0)
            goto INSN_183DE6ACA
        endif
		ulong local26 = 0

		if (local26 >= local27)
            goto INSN_183DE6A99
        endif
		local26 += local26

		if (local26 == local27)
            goto INSN_183DE6AAD
        endif
		local26 += 1

		INSN_183DE6A99:

		INSN_183DE6AAD:
		 += constant29
		 += constant29

		INSN_183DE6ACA:
		 += 312
		 += constant29
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183DE6AFE:
		local5 += 1
		return constant29

		INSN_183DE6B48:
		return addedChar



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
	System.IAsyncResult BeginInvoke(System.String text, System.Int32 charIndex, System.Char addedChar, System.AsyncCallback callback, System.Object object)
		return Int32



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
	System.Char EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


