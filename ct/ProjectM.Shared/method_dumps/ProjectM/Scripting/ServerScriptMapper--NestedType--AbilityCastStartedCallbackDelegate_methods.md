Type: AbilityCastStartedCallbackDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_1817F8D91
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1817F8B5E
        endif
		throw new System.ExecutionEngineException()

		INSN_1817F8B5E:

		if (local10 == 0)
            goto INSN_1817F8B90
        endif

		if ( != 3)
            goto INSN_1817F8B78
        endif

		INSN_1817F8B78:

		INSN_1817F8B90:

		if ( == 0)
            goto INSN_1817F8D55
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_1817F8B78
        endif
		  = local11.

		if (game != 1)
            goto INSN_1817F8B78
        endif

		if ( == 0)
            goto INSN_1817F8B78
        endif

		if (local11 == 0)
            goto INSN_1817F8C92
        endif

		if (local11 == 0)
            goto INSN_1817F8C7F
        endif
		ulong local12 = 0

		if (local12 >= self)
            goto INSN_1817F8C27
        endif
		local12 += local12

		if (constant12 == )
            goto INSN_1817F8C63
        endif
		local12 += 1

		INSN_1817F8C27:
		  = local12.

		INSN_1817F8C63:
		game += game
		 += 312
		 += 

		INSN_1817F8C7F:
		 += 20
		 += constant14

		INSN_1817F8C92:

		if (constant14 == 0)
            goto INSN_1817F8D22
        endif
		ulong local13 = 0

		if (local13 >= constant13)
            goto INSN_1817F8CD9
        endif
		local13 += local13

		if (constant16 == constant14)
            goto INSN_1817F8D06
        endif
		local13 += 1

		INSN_1817F8CD9:

		INSN_1817F8D06:
		self += self
		 += 312
		 += 

		INSN_1817F8D22:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1817F8D55:
		local7 += 1

		INSN_1817F8D91:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data, System.IAsyncResult result)
		return


