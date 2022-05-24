Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		System.Single proximityActivationTime = component.ProximityActivationTime
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		if (constant15 > random)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()

		if (constant11 != 0)

		    if ( == 0)

		        Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		          = component2.
		        ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		        ulong local7 = 0

		        triggerCallbackDelegate..ctor(local7, {'ExplosionTrigger' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        ProjectM.Scripting.Game/Physics.SphereTrigger()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
	static System.Void ExplosionTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)

		ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		System.Single proximityActivationTime = component.ProximityActivationTime

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		ulong local9 = 0

		scheduledFunctionDelegate..ctor(local9, {'Explode' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		game.ScheduleFunction()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
	static System.Void Explode(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		game.Destroy()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local5 = random.state

		ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()
		System.Single proximityActivationTime = component.ProximityActivationTime

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SpiderCocoonSpawns_DataServer> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.SpiderCocoonSpawns_DataServer>()

		System.Int32 length = .Length

		if (length > 0)

		    if (local8 <= local5)

		        if (local8 == 0)
                    goto INSN_1837867E2
                endif
		    endif
            
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 length2 = .Length
		    System.Int32 local15 = length2 * local5

		    ProjectM.Gameplay.Scripting.SpiderCocoonSpawns_DataServer item = .Item
		    ProjectM.PrefabGUID local18 = item.CocoonSpawn

		    Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    ProjectM.LastTranslation component3 = .GetComponent<ProjectM.LastTranslation>()
		      = component3.

		    game.SetComponentImmediate<ProjectM.LastTranslation>()
		    ulong local22 = 0

		    System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
	System.Void .ctor()

		base..ctor()
		return


