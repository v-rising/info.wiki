Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()

		if (component == 0)

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.
		    ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		    ulong local8 = 0

		    triggerCallbackDelegate..ctor(local8, {'SpawnTrigger' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.Scripting.Game/Physics.SphereTrigger()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn/Server
	static System.Void SpawnTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()
		ProjectM.PrefabGUID lifetimeBuff = component.LifetimeBuff

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		ulong local11 = 0

		scheduledFunctionDelegate..ctor(local11, {'SpawnUnit' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		game.ScheduleFunction()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereWithoutFilter()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		      = .

		    ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer component3 = game.GetComponent<Unity.Transforms.Translation>()

		    if (component3 != 0)

		        [instruction error - managed method being called is null]

		        if (component3 == 0)

		            ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer component4 = .GetComponent<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()

		            if (component4 == 0)
		                ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate2 = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		                ulong local26 = 0

		                scheduledFunctionDelegate2..ctor(local26, {'SpawnUnit' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                game.ScheduleFunction()

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()
		            endif
                    

		            .Dispose()

		            if (local28 != 0)
                        goto INSN_181CE87C6
                    endif
		            return

		            INSN_181CE87C6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn/Server
	static System.Void SpawnUnit(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()
		ulong local3 = 0
		ProjectM.PrefabGUID lifetimeBuff = component.LifetimeBuff

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		game.SetComponentImmediate<ProjectM.LastTranslation>()
		ulong local9 = 0

		System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate(entity, entity, lifetimeBuff, local9) //(Entity creator, Entity target, PrefabGUID prefabGuid, OnSpawnedDelegate callback)

		    if (boolean2 != False)

		        game.Destroy()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn/Server
	System.Void .ctor()

		base..ctor()
		return


