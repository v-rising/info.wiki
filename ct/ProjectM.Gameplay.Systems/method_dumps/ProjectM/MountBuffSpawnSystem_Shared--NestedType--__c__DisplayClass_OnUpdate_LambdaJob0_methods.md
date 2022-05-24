Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.MountBuff& mountBuff, ProjectM.SpellTarget& spellTarget)

		if (constant19 != 0)

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean == False)
                goto INSN_181B39357
            endif
		endif
        

		T item = .Item

		.set_Item()

		.set_Item(entity, buff) //(Entity entity, T value)

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181B391FB
        endif

		ProjectM.Hybrid.HybridModelSeed item2 = .Item

		.set_Item(entity, item2) //(Entity entity, T value)

		INSN_181B391FB:

		if (constant40 != 0)
            goto INSN_181B392E3
        endif

		Unity.Entities.Entity entity = .CreateEntity()

		.AddComponent<ProjectM.DetachEntityFromSpawnerEvent>()

		T item3 = .Item
		  = .

		.SetComponent<ProjectM.Team>()

		T item4 = .Item
		  = .
		  = .

		.set_Item()

		INSN_181B392E3:

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_181B3933C
        endif

		ProjectM.Network.NetworkedTimeout item5 = .Item

		.set_Item()

		INSN_181B3933C:

		.AddComponent<Unity.Entities.Disabled>()

		INSN_181B39357:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountBuffSpawnSystem_Shared/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.isClient = constant1
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountBuffSpawnSystem_Shared/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.isClient = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MountBuff> runtime_mountBuff = runtimes.runtime_mountBuff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.MountBuff mountBuff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountBuffSpawnSystem_Shared componentSystem, ProjectM.MountBuffSpawnSystem_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountBuffSpawnSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelUser> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelUser>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_HybridModelUser_0 = constant16
		this._ComponentDataFromEntity_HybridModelUser_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant19
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelSeed> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelSeed>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_HybridModelSeed_2 = constant22
		this._ComponentDataFromEntity_HybridModelSeed_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedTimeout> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.NetworkedTimeout>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_NetworkedTimeout_3 = constant26
		this._ComponentDataFromEntity_NetworkedTimeout_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Team_4 = constant29
		this._ComponentDataFromEntity_Team_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FeedableInventory> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.FeedableInventory>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_FeedableInventory_5 = constant31
		this._ComponentDataFromEntity_FeedableInventory_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountBuffSpawnSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


