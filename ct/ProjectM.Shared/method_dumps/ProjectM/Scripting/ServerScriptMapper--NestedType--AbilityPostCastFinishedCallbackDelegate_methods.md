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
            goto INSN_181F3502B
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_181F34F0E
        endif
		throw new System.ExecutionEngineException()

		INSN_181F34F0E:

		if (local10 == 0)
            goto INSN_181F34F40
        endif

		if ( != 3)
            goto INSN_181F34F28
        endif

		INSN_181F34F28:

		INSN_181F34F40:

		if ( == 0)
            goto INSN_181F34FF1
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_181F34F28
        endif
		  = local11.

		if (game != 1)
            goto INSN_181F34F28
        endif

		if (constant9 == 0)
            goto INSN_181F34FAC
        endif

		if (constant9 == 0)
            goto INSN_181F34FA5
        endif

		INSN_181F34FA5:

		INSN_181F34FAC:

		if (constant9 == 0)
            goto INSN_181F34FD9
        endif

		INSN_181F34FD9:

		INSN_181F34FF1:
		local7 += 1

		INSN_181F3502B:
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


