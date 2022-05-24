Type: ItemPositionUpdater


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._MoveExternalInventoryJobQuery = constant17
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryBuffer>()
		local5[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local5[1] = componentType4

		[instruction error - managed method being called is null]
		this._MoveInventoryItemsJobQuery = constant26
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Equipment>()
		local9[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local9[1] = componentType6

		[instruction error - managed method being called is null]
		this._MoveEquipmentJobQuery = constant35
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater
	System.Void OnUpdate()
		ulong local2 = 0

		base.CompleteDependency()

		System.Int32 int32 = .CalculateChunkCount()
		System.Int32 30 = 30

		.UpdateChunkRange()

		System.Int32 int322 = .CalculateChunkCount()
		System.Int32 30 = 30

		.UpdateChunkRange()

		System.Int32 int323 = .CalculateChunkCount()
		System.Int32 30 = 30

		.UpdateChunkRange()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.InventoryOwner> componentTypeHandle = .GetComponentTypeHandle<ProjectM.InventoryOwner>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.EntityQuery _MoveExternalInventoryJobQuery = this._MoveExternalInventoryJobQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.ItemPositionUpdater/MoveExternalInventoryJob>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.InventoryBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.InventoryBuffer>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.EntityQuery _MoveInventoryItemsJobQuery = this._MoveInventoryItemsJobQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.ItemPositionUpdater/MoveInventoryItemsJob>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Equipment> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.Equipment>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle5 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.EntityQuery _MoveEquipmentJobQuery = this._MoveEquipmentJobQuery
		ulong local37 = 0

		Unity.Entities.JobChunkExtensions.Run<ProjectM.ItemPositionUpdater/MoveEquipmentJob>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater
	System.Void OnCreateForCompiler()

		base..ctor()
		return


