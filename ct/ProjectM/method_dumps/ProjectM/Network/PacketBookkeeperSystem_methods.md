Type: PacketBookkeeperSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(128, 4) //(Int32 maxUserCount, Allocator allocator)
		this._PacketBookkeeperData = local1
		this._PacketBookkeeperData.EntitiesInPacket = local1
		this._PacketBookkeeperData.DestroyedInPacket = local1

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant9
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	System.Void OnUpdate()

		ProjectM.WorldFrame singleton = .GetSingleton()
		this._PacketBookkeeperData.Frame = singleton
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	ProjectM.Network.PacketBookkeeperData GetPacketBookkeeperData()
		this. = constant1
		this.m_StatePtr = 
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	System.Void ClearForUser(System.Int32 userIndex)

		.ClearForUser(userIndex) //(Int32 userIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


