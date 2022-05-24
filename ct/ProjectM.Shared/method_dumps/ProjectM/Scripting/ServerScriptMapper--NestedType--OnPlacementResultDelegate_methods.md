Type: OnPlacementResultDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
	System.Void Invoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.CastleBuilding.Placement.PlacementResult placementResult)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_181F3A21B
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_181F39C0E
        endif
		throw new System.ExecutionEngineException()

		INSN_181F39C0E:

		if (local10 == 0)
            goto INSN_181F39D1A
        endif

		if ( != 3)
            goto INSN_181F39C9A
        endif
		  = placementResult.

		INSN_181F39C9A:
		  = placementResult.

		INSN_181F39D1A:

		if ( == 0)
            goto INSN_181F3A16B
        endif
		System.Int64 local26 = 0xFFFF

		if ( == local26)
            goto INSN_181F3A0E2
        endif
		  = local26.

		if (game != 1)
            goto INSN_181F3A0E2
        endif

		if ( == 0)
            goto INSN_181F3A0E2
        endif

		if (local26 == 0)
            goto INSN_181F39F38
        endif

		if (local26 == 0)
            goto INSN_181F39E8A
        endif
		ulong local27 = 0

		if (local27 >= self)
            goto INSN_181F39DBB
        endif
		local27 += local27
		local27 += 1

		INSN_181F39DBB:
		  = local27.
		  = placementResult.
		game += game
		 += 312
		 += 

		INSN_181F39E8A:
		 += 20
		 += constant22
		  = placementResult.

		INSN_181F39F38:

		if (constant22 == 0)
            goto INSN_181F3A038
        endif
		ulong local45 = 0

		if (local45 >= constant20)
            goto INSN_181F39F8D
        endif
		local45 += local45
		local45 += 1

		INSN_181F39F8D:
		  = placementResult.
		 += constant26
		 += constant26

		INSN_181F3A038:
		 += 312
		 += constant26
		  = placementResult.

		INSN_181F3A0E2:
		  = placementResult.

		INSN_181F3A16B:
		  = placementResult.
		local7 += 1

		INSN_181F3A21B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
	System.IAsyncResult BeginInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.CastleBuilding.Placement.PlacementResult placementResult, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
	System.Void EndInvoke(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.IAsyncResult result)
		return


