Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Spectral_Empower_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Spectral_Empower_DataServer>()
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local6 = 0

		statChangeCallbackDelegate..ctor(local6, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    System.Single change = statChangeEvent.Change
		    ulong local4 = 0

		    if (change > local4)
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.
		          = game.

		        [instruction error - managed method being called is null]

		        if ( != 0)

		            game.RemoveListener()
		            ulong local8 = 0
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower/Server
	static System.Void ExplosionTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<Unity.Entities.Entity> hits)
		System.Int32 m_Length = hits.m_Length

		if (m_Length > 0)
		    ulong local6 = 0
		    ulong local7 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		      = component.
		      = component.
		      = component.
		      = component.

		    game.DealDamage()

		    Unity.Transforms.Translation component2 = game.GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    Unity.Transforms.Translation component3 = game.GetComponent<Unity.Transforms.Translation>()
		      = component3.
		    ulong local17 = 0

		    ProjectM.Gameplay.Scripting.Script_Spectral_Empower_DataServer component4 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Spectral_Empower_DataServer>()
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		    System.Single knockbackRange = component4.KnockbackRange
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.
		      = component4.

		    game.CreateKnockback()
		     += 8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower/Server
	System.Void .ctor()

		base..ctor()
		return


