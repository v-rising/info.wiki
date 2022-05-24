Type: CopySnapshotsToEntitiesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
	Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> GetCopySnapshotsFromTheseEntities()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem
		ulong local4 = 0
		System.Int32 4 = 4

		..ctor(1000, 4) //(Int32 capacity, Allocator allocator)
		this._CopySnapshotsFromTheseEntities = local4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		    Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    .CompleteAllJobs()

		    .Complete()

		    base.CompleteDependency()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    .RemoveComponent<ProjectM.DisabledWaitingForSync>()

		    ProjectM.WorldFrame singleton = .GetSingleton()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Jobs.IJobExtensions.Run<ProjectM.Network.CopySnapshotsToEntitiesSystem/CopySnapshotsToGameplay>()

		    .Clear()
		    throw new System.MissingMethodException()

		    if (constant33 != 0)
                goto INSN_1812F7B0E
            endif
		endif
        
		return

		INSN_1812F7B0E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CopySnapshotsToEntitiesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


