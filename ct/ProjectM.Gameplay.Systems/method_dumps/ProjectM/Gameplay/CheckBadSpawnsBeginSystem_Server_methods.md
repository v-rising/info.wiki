Type: CheckBadSpawnsBeginSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 capacity, Allocator allocator)
		this.SpawnedThisFrame = local1
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabCollectionPrefabTag>()
		local2[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.ChildPrefabTag>()
		local2[2] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant23
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server
	System.Void OnUpdate()
		ulong local2 = 0

		.Clear()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local2 < )

		    System.Boolean boolean = .Add()
		    local2 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local7 != 0)
            goto INSN_182946871
        endif
		return

		INSN_182946871:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadSpawnsBeginSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()
		return


