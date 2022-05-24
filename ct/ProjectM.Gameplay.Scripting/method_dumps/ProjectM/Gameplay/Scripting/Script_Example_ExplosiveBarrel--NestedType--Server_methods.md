Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()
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
		  = component.
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local5 = 0

		statChangeCallbackDelegate..ctor(local5, {'OnDamageTaken' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate genericEventDelegate = new ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate()
		ulong local11 = 0

		genericEventDelegate..ctor(local11, {'OnExplodeBarrelEvent' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId2 = game.AddEventListener<ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrel_Event>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	static System.Void OnExplodeBarrelEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity)

		ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrel_Event component = .GetComponent<ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrel_Event>()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		if (constant10 > )

		    ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server.TriggerFuse(game, self, 0.5) //(ServerGameManager& game, SelfServer& self, Single fuseDuration)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	static System.Void OnDamageTaken(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    ulong local3 = 0

		    if (local3 > statChangeEvent.Change)

		        ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()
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
		          = component.

		        ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server.TriggerFuse()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	static System.Void TriggerFuse(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, System.Single fuseDuration)

		ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()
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
		  = component.
		  = component.

		if ( == 0)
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
		      = component.

		    [instruction error - managed method being called is null]

		    if (component != 0)

		        game.RemoveListener()
		        ulong local7 = 0
		    endif
            
		    ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		    ulong local11 = 0

		    scheduledFunctionDelegate..ctor(local11, {'DoExplode' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    game.ScheduleFunction()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	static System.Void DoExplode(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		  = component.
		ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		ulong local5 = 0

		triggerCallbackDelegate..ctor(local5, {'ExplosionTrigger' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.Game/Physics.SphereTrigger()

		game.Destroy()

		Unity.Entities.Entity entity = game.CreateEvent<ProjectM.Gameplay.Scripting.Example_ExplodeCloseBarrel_Event>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	static System.Void ExplosionTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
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

		    ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared component4 = .GetComponent<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()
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
		     += 20
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_ExplosiveBarrel/Server
	System.Void .ctor()

		base..ctor()
		return


