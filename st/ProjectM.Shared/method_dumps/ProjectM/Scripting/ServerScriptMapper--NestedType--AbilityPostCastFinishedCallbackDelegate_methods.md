Type: AbilityPostCastFinishedCallbackDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastFinishedData& data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_1808B5BDB
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_1808B5ABE
        endif
		throw new System.ExecutionEngineException()

		INSN_1808B5ABE:

		if (local10 == 0)
            goto INSN_1808B5AF0
        endif

		if ( != 3)
            goto INSN_1808B5AD8
        endif

		INSN_1808B5AD8:

		INSN_1808B5AF0:

		if ( == 0)
            goto INSN_1808B5BA1
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_1808B5AD8
        endif
		  = local11.

		if (game != 1)
            goto INSN_1808B5AD8
        endif

		if (constant9 == 0)
            goto INSN_1808B5B5C
        endif

		if (constant9 == 0)
            goto INSN_1808B5B55
        endif

		INSN_1808B5B55:

		INSN_1808B5B5C:

		if (constant9 == 0)
            goto INSN_1808B5B89
        endif

		INSN_1808B5B89:

		INSN_1808B5BA1:
		local7 += 1

		INSN_1808B5BDB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastFinishedData& data, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastFinishedData& data, System.IAsyncResult result)
		return


