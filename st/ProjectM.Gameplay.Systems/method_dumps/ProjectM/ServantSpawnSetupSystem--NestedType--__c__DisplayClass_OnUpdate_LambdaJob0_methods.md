Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServantConnectedCoffin& servantConnectedCoffin, ProjectM.ServantSpawnHandler& servantSpawn, ProjectM.NewUnitTag& newUnit)
		ulong local5 = 0
		ulong local6 = 0

		if ( != local5)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean != False)
		        ulong local10 = 0
		        System.Int32 2 = 2

		        System.Boolean boolean2 = ProjectM.BuffUtility.TrySpawnBuff()

		        if (boolean2 != False)

		            T item2 = .Item
		              = .

		            T item3 = .Item

		            [instruction error - managed method being called is null]
		              = .

		            T item4 = .Item
		              = .
		              = .
		              = .

		            .SetComponent<ProjectM.TravelBuff>()

		            .SetComponent<Unity.Transforms.Translation>()

		            T item5 = .Item

		            .SetComponent<Unity.Transforms.Rotation>()
		        endif
                

		        [instruction error - managed method being called is null]

		        System.Boolean boolean3 = this.TryGetValue()

		        if (boolean3 == False)
                    goto INSN_18063FE90
                endif
		        Unity.Entities.Entity networkedSequence = this.networkedSequence

		        Unity.Entities.Entity entity = .Instantiate(networkedSequence) //(Entity e)

		        [instruction error - managed method being called is null]
		        ulong local29 = 0
		          = entity.

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        .SetComponent<Unity.Transforms.Rotation>(entity, local29) //(Entity e, T component)

		        T item6 = .Item
		          = .

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        .SetComponent<Unity.Transforms.Rotation>()

		        T item7 = .Item

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        .SetComponent<Unity.Transforms.Rotation>()

		        INSN_18063FE90:

		        T item8 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]
		          = .

		        .set_Item()

		        [instruction error - managed method being called is null]
		          = .
		        item8. = 0
		    endif
            

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_18064008D
            endif

		    System.Boolean boolean5 = this.TryGetValue()

		    if (boolean5 == False)
                goto INSN_18064008D
            endif
		    ulong local44 = 0
		    System.Int32 2 = 2

		    System.Boolean boolean6 = ProjectM.BuffUtility.TrySpawnBuff()

		    INSN_18064008D:

		    .RemoveComponent<ProjectM.ServantSpawnHandler>(entity) //(Entity e)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServantSpawnSetupSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		Unity.Entities.Entity networkedSequence = displayClass.networkedSequence
		this.getBuffComponentFuncs = 
		this.networkedSequence = networkedSequence
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = this
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServantSpawnSetupSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.getBuffComponentFuncs = 
		displayClass.networkedSequence = networkedSequence
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = this
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.ServantSpawnHandler> runtime_servantSpawn = runtimes.runtime_servantSpawn
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ServantConnectedCoffin servantConnectedCoffin = .For(local5) //(Int32 i)

		    ProjectM.ServantSpawnHandler servantSpawnHandler = .For(local5) //(Int32 i)

		    ProjectM.NewUnitTag newUnitTag = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServantSpawnSetupSystem componentSystem, ProjectM.ServantSpawnSetupSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantSpawnSetupSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinEffects> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantCoffinEffects>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantCoffinEffects_0 = constant16
		this._ComponentDataFromEntity_ServantCoffinEffects_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant20
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant24
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TravelBuff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_TravelBuff_3 = constant27
		this._ComponentDataFromEntity_TravelBuff_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_ServantCoffinstation_4 = constant29
		this._ComponentDataFromEntity_ServantCoffinstation_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000DDE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServantSpawnSetupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


