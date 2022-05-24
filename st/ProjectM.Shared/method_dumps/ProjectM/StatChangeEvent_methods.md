Type: StatChangeEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeEvent
	System.Void .ctor(Unity.Entities.Entity statChangeEntity, Unity.Entities.Entity entity, ProjectM.StatType statType, System.Single change, System.Int32 statChangeFlags, Unity.Entities.Entity source)
		this.Source = 0
		this.StatChangeFlags = 0
		this.Change = 0
		this.OriginalChange = 0
		this.StatChangeEntity = statChangeEntity
		this.Entity = entity
		this.StatType = statType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeEvent
	static System.Int32 CreateDefaultStatChangeFlags()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeEvent
	System.Boolean HasFlag(ProjectM.StatChangeFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeEvent
	static Unity.Entities.Entity CreateStatChangeEvent(EntityCommandBufferSafe commandBuffer, ProjectM.StatType statType, Unity.Entities.Entity entity, System.Single change, System.Int32 statChangeFlags, Unity.Entities.Entity source)
		System.Int32 local6 = statType.value__

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeEvent
	static Unity.Entities.Entity CreateStatChangeEvent(EntityCommandBufferSafe/ParallelWriter commandBuffer, ProjectM.StatType statType, System.Int32 jobIndex, Unity.Entities.Entity entity, System.Single change, System.Int32 statChangeFlags, Unity.Entities.Entity source)
		System.Int32 local7 = statType.value__

		Unity.Entities.Entity entity = commandBuffer.CreateEntity(jobIndex) //(Int32 sortKey)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeEvent
	static Unity.Entities.Entity CreateStatChangeEvent(Unity.Entities.EntityManager entityManager, ProjectM.StatType statType, Unity.Entities.Entity entity, System.Single change, System.Int32 statChangeFlags, Unity.Entities.Entity source)
		System.Int32 local6 = statType.value__

		Unity.Entities.Entity entity = .CreateEntity()

		System.Boolean boolean = .AddComponentData<ProjectM.StatChangeEvent>()
		return entity


