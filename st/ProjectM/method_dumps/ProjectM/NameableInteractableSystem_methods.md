Type: NameableInteractableSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InteractEvents_Client/RenameInteractable>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._RenameQuery = constant16

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem
		ulong local8 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 256
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.InteractEvents_Client/RenameInteractable> local7 = .ToComponentDataArray<ProjectM.Network.InteractEvents_Client/RenameInteractable>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> local9 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()
		ProjectM.Network.NetworkIdSystem local11 = this._NetworkIdSystem
		ulong local12 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> local13 = .GetNetworkIdMapAsync()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local15 = this._CachedTeamsChecked
		ulong local16 = 0

		ProjectM.TeamChecker local17 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local18 = local17._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


