Type: OnKillDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity killed, Unity.Entities.Entity killer, Unity.Entities.Entity source)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        
		ulong local9 = 0

		if (local8 == 0)
            goto INSN_1808BAAC9
        endif
		System.Int64 local11 = 0xFFFF
		  = local9.
		  = local9.
		  = local9.

		if ( != local11)
            goto INSN_1808BA83F
        endif
		throw new System.ExecutionEngineException()

		INSN_1808BA83F:

		if (local12 == 0)
            goto INSN_1808BA87C
        endif

		if ( != 5)
            goto INSN_1808BA85A
        endif

		INSN_1808BA85A:

		INSN_1808BA87C:

		if ( == 0)
            goto INSN_1808BAA71
        endif
		System.Int64 local15 = 0xFFFF

		if ( == local15)
            goto INSN_1808BA85A
        endif
		  = local15.

		if (game != 1)
            goto INSN_1808BA85A
        endif

		if (constant11 == 0)
            goto INSN_1808BA991
        endif

		if (constant11 == 0)
            goto INSN_1808BA97D
        endif
		ulong local16 = 0

		if (local16 >= self)
            goto INSN_1808BA917
        endif
		local16 += local16

		if (constant16 == )
            goto INSN_1808BA960
        endif
		local16 += 1

		INSN_1808BA917:
		  = local16.

		INSN_1808BA960:
		 += constant17
		 += 312
		 += 

		INSN_1808BA97D:
		 += 20
		 += constant17

		INSN_1808BA991:

		if (constant17 == 0)
            goto INSN_1808BAA30
        endif
		ulong local19 = 0

		if (local19 >= constant18)
            goto INSN_1808BA9D9
        endif
		local19 += local19

		if (constant20 == constant17)
            goto INSN_1808BAA13
        endif
		local19 += 1

		INSN_1808BA9D9:

		INSN_1808BAA13:
		self += self
		 += 312
		 += 

		INSN_1808BAA30:
		 += 312
		 += constant21
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1808BAA71:
		local9 += 1

		INSN_1808BAAC9:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity killed, Unity.Entities.Entity killer, Unity.Entities.Entity source, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.IAsyncResult result)
		return


