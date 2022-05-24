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
            goto INSN_181F39A79
        endif
		System.Int64 local11 = 0xFFFF
		  = local9.
		  = local9.
		  = local9.

		if ( != local11)
            goto INSN_181F397EF
        endif
		throw new System.ExecutionEngineException()

		INSN_181F397EF:

		if (local12 == 0)
            goto INSN_181F3982C
        endif

		if ( != 5)
            goto INSN_181F3980A
        endif

		INSN_181F3980A:

		INSN_181F3982C:

		if ( == 0)
            goto INSN_181F39A21
        endif
		System.Int64 local15 = 0xFFFF

		if ( == local15)
            goto INSN_181F3980A
        endif
		  = local15.

		if (game != 1)
            goto INSN_181F3980A
        endif

		if (constant11 == 0)
            goto INSN_181F39941
        endif

		if (constant11 == 0)
            goto INSN_181F3992D
        endif
		ulong local16 = 0

		if (local16 >= self)
            goto INSN_181F398C7
        endif
		local16 += local16

		if (constant16 == )
            goto INSN_181F39910
        endif
		local16 += 1

		INSN_181F398C7:
		  = local16.

		INSN_181F39910:
		 += constant17
		 += 312
		 += 

		INSN_181F3992D:
		 += 20
		 += constant17

		INSN_181F39941:

		if (constant17 == 0)
            goto INSN_181F399E0
        endif
		ulong local19 = 0

		if (local19 >= constant18)
            goto INSN_181F39989
        endif
		local19 += local19

		if (constant20 == constant17)
            goto INSN_181F399C3
        endif
		local19 += 1

		INSN_181F39989:

		INSN_181F399C3:
		self += self
		 += 312
		 += 

		INSN_181F399E0:
		 += 312
		 += constant21
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181F39A21:
		local9 += 1

		INSN_181F39A79:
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


