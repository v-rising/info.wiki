Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MountBuff& mountBuff, ProjectM.SpellTarget& spellTarget, ProjectM.Buff& buff)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    this.RemoveComponent<Unity.Entities.Disabled>()
		endif
        

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_18065C095
        endif

		T item = .Item
		  = .
		  = .
		  = .
		ulong local9 = 0

		.set_Item()

		INSN_18065C095:

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_18065C0F4
        endif

		T item2 = .Item

		.set_Item()

		INSN_18065C0F4:

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_18065C150
        endif

		Unity.Entities.Entity entity = this.CreateEntity()

		this.AddComponent<ProjectM.Behaviours.ExternalBehaviourTreeTransitionRequest>()

		INSN_18065C150:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_spellTarget = runtimes.runtime_spellTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.MountBuff mountBuff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountBuffDestroySystem_Shared componentSystem, ProjectM.MountBuffDestroySystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountBuffDestroySystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Disabled_0 = constant14
		this._ComponentDataFromEntity_Disabled_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mountable> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Mountable>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Mountable_1 = constant17
		this._ComponentDataFromEntity_Mountable_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkedTimeout> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.NetworkedTimeout>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_NetworkedTimeout_2 = constant21
		this._ComponentDataFromEntity_NetworkedTimeout_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeState> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeState>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeState_3 = constant23
		this._ComponentDataFromEntity_BehaviourTreeState_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000BA2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountBuffDestroySystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


