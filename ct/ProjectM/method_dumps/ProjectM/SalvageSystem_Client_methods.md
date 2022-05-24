Type: SalvageSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Client
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ServerSalvageEventSucceeded>()
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._EventQuery = constant20

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Client
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.ServerSalvageEventSucceeded> nativeArray = .ToComponentDataArray<ProjectM.Network.ServerSalvageEventSucceeded>()

		while (local2 < )

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>()

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.SequenceUtility.PlayImpactSequence()
		    endif
            
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		throw new System.MissingMethodException()

		if (local39 != 0)
            goto INSN_1825CDC35
        endif
		return

		INSN_1825CDC35:



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Client
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		return


