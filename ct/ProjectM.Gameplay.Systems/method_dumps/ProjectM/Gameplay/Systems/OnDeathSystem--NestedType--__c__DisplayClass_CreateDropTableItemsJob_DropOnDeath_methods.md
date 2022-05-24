Type: <>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    T item3 = .Item
		      = .

		    T item4 = .Item
		      = .

		    .ExecuteDropOnGround()
		    local2 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass22_0& displayClass)
		  = displayClass.
		System.Int64 local2 = 0x5E8
		  = displayClass.
		this.createDropTableItemsOnDeathEntities = constant1
		ProjectM.CreateDropTableItemsJob local3 = displayClass.createDropTableItemsJob
		this.createDropTableItemsJob = local3
		  = displayClass.
		this. = 
		System.Int32 local4 = displayClass.createDropTableItemsJob.GetDropTableDataBuffer.m_TypeIndex
		this. = local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass22_0& displayClass)
		  = this.
		  = this.
		displayClass.createDropTableItemsOnDeathEntities = constant1
		ProjectM.CreateDropTableItemsJob local2 = this.createDropTableItemsJob
		displayClass.createDropTableItemsJob = local2
		  = this.
		displayClass. = 
		System.Int32 local3 = this.createDropTableItemsJob.GetDropTableDataBuffer.m_TypeIndex
		displayClass. = local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.OnDeathSystem componentSystem, ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass22_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass22_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.DropTableBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.DropTableBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_DropTableBuffer_0 = constant12
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant16
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_2 = constant18
		this._ComponentDataFromEntity_Dead_2.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001583$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


