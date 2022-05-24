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
            goto INSN_1856CD838
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1856CD43E
        endif
		throw new System.ExecutionEngineException()

		INSN_1856CD43E:
		  = local10.

		if (local12 == 0)
            goto INSN_1856CD470
        endif

		if (local10 == 3)
            goto INSN_1856CD7EE
        endif

		INSN_1856CD470:

		if (local11 == 3)
            goto INSN_1856CD611
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1856CD7EE
        endif

		if ( == 0)
            goto INSN_1856CD7EE
        endif
		System.Reflection.MethodInfo method_info = local10.method_info

		if (local13 == 0)
            goto INSN_1856CD55D
        endif

		if (local13 == 0)
            goto INSN_1856CD52C
        endif
		ulong local15 = 0
		System.IntPtr invoke_impl = local10.invoke_impl

		if (local15 >= local17)
            goto INSN_1856CD4F7
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1856CD50C
        endif
		local15 += 1

		INSN_1856CD4F7:
		  = local15.

		INSN_1856CD50C:
		invoke_impl += invoke_impl
		method_info += constant11
		  = method_info.

		INSN_1856CD52C:
		method_info += method_info
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856CD55D:

		if (constant13 == 0)
            goto INSN_1856CD5E7
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1856CD5A7
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1856CD5CB
        endif
		local18 += 1

		INSN_1856CD5A7:
		  = local18.

		INSN_1856CD5CB:
		charIndex += charIndex
		method_info += constant15

		INSN_1856CD5E7:
		 += 312
		 += method_info
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856CD611:

		if (method_info == 0)
            goto INSN_1856CD7EE
        endif
		System.Int64 local20 = 0xFFFF

		if (local10.method_info == local20)
            goto INSN_1856CD457
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (text != 1)
            goto INSN_1856CD457
        endif

		if ( == 0)
            goto INSN_1856CD457
        endif

		if (constant19 == 0)
            goto INSN_1856CD73C
        endif

		if (constant19 == 0)
            goto INSN_1856CD701
        endif
		ulong local22 = 0

		if (local22 >= local24)
            goto INSN_1856CD6A8
        endif
		local22 += local22

		if (local22 == local24)
            goto INSN_1856CD6E5
        endif
		local22 += 1

		INSN_1856CD6A8:
		  = local22.

		INSN_1856CD6E5:
		text += text
		 += 312
		 += constant24

		INSN_1856CD701:
		 += 20
		 += constant27
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856CD73C:

		if (constant28 == 0)
            goto INSN_1856CD7BA
        endif
		ulong local26 = 0

		if (local26 >= local27)
            goto INSN_1856CD789
        endif
		local26 += local26

		if (local26 == local27)
            goto INSN_1856CD79D
        endif
		local26 += 1

		INSN_1856CD789:

		INSN_1856CD79D:
		 += constant29
		 += constant29

		INSN_1856CD7BA:
		 += 312
		 += constant29
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1856CD7EE:
		local5 += 1
		return constant29

		INSN_1856CD838:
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


