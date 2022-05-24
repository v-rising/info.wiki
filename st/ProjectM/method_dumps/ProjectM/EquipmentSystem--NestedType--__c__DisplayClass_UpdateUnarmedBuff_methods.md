Type: <>c__DisplayClass_UpdateUnarmedBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Equipment& equipment)
		ProjectM.PrefabGUID weaponSlotId = equipment.WeaponSlotId
		ulong local4 = 0
		ulong local12 = 0

		[instruction error - managed method being called is null]
		System.Int32 local14 = weaponSlotId.GuidHash

		[instruction error - managed method being called is null]
		Unity.Entities.Entity unarmedBuffInstance = equipment.UnarmedBuffInstance

		if (constant8 == 0)

		    System.Boolean boolean = .HasComponent(unarmedBuffInstance) //(Entity entity)

		    if (boolean == False)
                goto INSN_184688319
            endif

		    ProjectM.Shared.DestroyUtility.Destroy()
		    ulong local21 = 0

		    [instruction error - managed method being called is null]
		else

		    System.Boolean boolean2 = .HasComponent(unarmedBuffInstance) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_184688319
            endif

		    System.Boolean boolean3 = this.TryGetValue()

		    if (boolean3 == False)
                goto INSN_184688319
            endif
		    EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		    ulong local26 = 0
		    EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		    System.Int32 2 = 2

		    System.Boolean boolean4 = ProjectM.BuffUtility.TrySpawnBuff()
		endif
        
		  = local4.
		System.Int32 128 = 128

		INSN_184688319:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	System.Void ReadFromDisplayClass(ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		System.Int64 local5 = 2
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	System.Void WriteToDisplayClass(ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.prefabLookupMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int64 local4 = 2
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Equipment equipment = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	System.Void ScheduleTimeInitialize(ProjectM.EquipmentSystem componentSystem, ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EquipmentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buff_0 = constant10
		this._ComponentDataFromEntity_Buff_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff/ProjectM.RunWithoutJobSystem_000004BB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff <>c__DisplayClass_UpdateUnarmedBuff = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_UpdateUnarmedBuff>()
		return


