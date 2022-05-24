Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MountBuff& mountBuff, ProjectM.Buff& buff, ProjectM.SpellTarget& spellTarget)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .

		Unity.Assertions.Assert.AreApproximatelyEqual()

		T item3 = .Item

		T item4 = .Item
		  = .

		T item5 = .Item
		  = .

		T item6 = .Item
		  = .

		T item7 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.IsSpellControlled item8 = .Item
		ProjectM.ModifiableBool local16 = item8.Value

		.set_Item()

		.set_Item()

		.set_Item()
		  = item8.
		entity.Index = constant62
		  = item8.
		entity. = constant51
		  = item8.
		entity. = constant62
		  = item8.
		entity. = constant51
		  = item8.
		entity. = constant62
		  = item8.
		entity. = constant51
		  = item8.
		entity. = constant62
		entity. = constant51
		  = item8.
		entity.Index = constant63
		  = item8.
		entity. = constant51
		  = item8.
		entity. = constant63
		  = item8.
		entity. = constant51
		  = item8.
		entity. = constant63
		entity. = constant51

		.set_Item()

		.set_Item()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		    System.Boolean local20 = local16._BaseValue

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean2 == False)

		        .set_Item()

		        .set_Item()

		        .set_Item()

		        .set_Item()

		        if (constant85 != 0)

		            T item9 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            .set_Item()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountSystem_Shared/<>c__DisplayClass0_0& displayClass)
		System.Boolean isClient = displayClass.isClient
		this.isClient = isClient
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountSystem_Shared/<>c__DisplayClass0_0& displayClass)
		displayClass.isClient = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.MountBuff mountBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountSystem_Shared componentSystem, ProjectM.MountSystem_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_TargetDirection_0 = constant17
		this._ComponentDataFromEntity_TargetDirection_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant20
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant23
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_LastTranslation_3 = constant26
		this._ComponentDataFromEntity_LastTranslation_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Velocity_4 = constant29
		this._ComponentDataFromEntity_Velocity_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_EntityInput_5 = constant33
		this._ComponentDataFromEntity_EntityInput_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_IsSpellControlled_6 = constant36
		this._ComponentDataFromEntity_IsSpellControlled_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.Network.NetworkInterpolated_Client>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_NetworkInterpolated_Client_7 = constant38
		this._ComponentDataFromEntity_NetworkInterpolated_Client_7.m_Cache = m_Cache8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B6D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


