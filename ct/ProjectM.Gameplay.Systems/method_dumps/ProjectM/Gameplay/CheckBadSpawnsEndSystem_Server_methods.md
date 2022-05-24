Type: CheckBadSpawnsEndSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsEndSystem_Server
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server existingSystem = world.GetExistingSystem<ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server>()
		this._CheckBadSpawnsBeginSystemServer = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabCollectionPrefabTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.ChildPrefabTag>()
		local4[2] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant22
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsEndSystem_Server
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local1 < )
		    ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server _CheckBadSpawnsBeginSystemServer = this._CheckBadSpawnsBeginSystemServer

		    System.Boolean boolean = .Contains()

		    if (boolean == False)

		        System.Boolean boolean2 = base.HasComponent<ProjectM.PrefabGUID>()

		        if (boolean2 != False)

		            ProjectM.PrefabGUID component = base.GetComponent<ProjectM.PrefabGUID>()
		            System.Int32 local9 = component.GuidHash
		        endif
                
		        System.Int64 local10 = 4
		        System.Object[] local11 = new System.Object[4]

		        Unity.Entities.World world = base.World

		        System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		        if (isServerWorld != False)
                    goto INSN_182946B6A
                endif

		        INSN_182946B6A:
		        throw new System.IndexOutOfRangeException()
		        local11[1] = local17

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName()
		        local11[2] = debugName
		        local11[3] = local22

		        System.String string = System.String.Format("{0} Spawn: Entity: {1} (Name: {2}, PrefabGuid: {3}) has been spawned in the middle of the SpawnGroup which is incorrect. You need to disable it with SpawnUtility.DisabledSpawned().", local11) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    local1 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local27 != 0)
            goto INSN_182946D13
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182946D13:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsEndSystem_Server
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsEndSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()
		return


