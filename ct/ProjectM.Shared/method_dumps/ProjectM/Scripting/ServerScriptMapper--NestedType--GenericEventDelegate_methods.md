Type: GenericEventDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_181F3699B
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_181F3687E
        endif
		throw new System.ExecutionEngineException()

		INSN_181F3687E:

		if (local10 == 0)
            goto INSN_181F368B0
        endif

		if ( != 3)
            goto INSN_181F36898
        endif

		INSN_181F36898:

		INSN_181F368B0:

		if ( == 0)
            goto INSN_181F36961
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_181F36898
        endif
		  = local11.

		if (game != 1)
            goto INSN_181F36898
        endif

		if (constant9 == 0)
            goto INSN_181F3691C
        endif

		if (constant9 == 0)
            goto INSN_181F36915
        endif

		INSN_181F36915:

		INSN_181F3691C:

		if (constant9 == 0)
            goto INSN_181F36949
        endif

		INSN_181F36949:

		INSN_181F36961:
		local7 += 1

		INSN_181F3699B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.IAsyncResult result)
		return


