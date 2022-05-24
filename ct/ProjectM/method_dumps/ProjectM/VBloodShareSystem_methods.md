Type: VBloodShareSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodShareSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ShareVBloodEvent>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant17

		base.RequireForUpdate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodShareSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.ShareVBloodEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.ShareVBloodEvent>()

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodShareSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodShareSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


