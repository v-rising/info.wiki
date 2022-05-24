Type: <>c__DisplayClass_Pass0


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneTransformElement> transformBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement>& entityBuffer, ProjectM.RagdollDriver& ragdollDriver)
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.RagdollBoneEntityElement item = .Item

		    T item2 = .Item
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    T item3 = .Item
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    transformBuffer.set_Item(local4, local12) //(Int32 index, T value)
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		System.Single spawnTime = ragdollDriver.SpawnTime

		if (constant39 <= spawnTime)
            goto INSN_181B0F01E
        endif

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181B0F01E
        endif

		ProjectM.RagdollBoneEntityElement item4 = .Item

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_181B0EFF3
        endif

		Unity.Physics.PhysicsDamping item5 = .Item

		.set_Item()

		INSN_181B0EFF3:
		local4 += 1

		System.Int32 length4 = .Length

		INSN_181B0F01E:

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_181B0F104
        endif

		T item6 = .Item

		[instruction error - managed method being called is null]
		  = .

		.set_Item()

		[instruction error - managed method being called is null]
		  = .

		.set_Item()

		INSN_181B0F104:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	System.Void ReadFromDisplayClass(ProjectM.RagdollDriverSystem_WriteBones/<>c__DisplayClass0_0& displayClass)
		System.Single time = displayClass.time
		this.time = time
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	System.Void WriteToDisplayClass(ProjectM.RagdollDriverSystem_WriteBones/<>c__DisplayClass0_0& displayClass)
		displayClass.time = constant1
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.RagdollDriver ragdollDriver = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	System.Void ScheduleTimeInitialize(ProjectM.RagdollDriverSystem_WriteBones componentSystem, ProjectM.RagdollDriverSystem_WriteBones/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RagdollDriverSystem_WriteBones componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant15
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant18
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Physics.PhysicsDamping> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Physics.PhysicsDamping>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_PhysicsDamping_2 = constant22
		this._ComponentDataFromEntity_PhysicsDamping_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_3 = constant25
		this._ComponentDataFromEntity_PrefabGUID_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_LastTranslation_4 = constant27
		this._ComponentDataFromEntity_LastTranslation_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0/ProjectM.RunWithoutJobSystem_00000C94$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0 <>c__DisplayClass_Pass0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RagdollDriverSystem_WriteBones/ProjectM.<>c__DisplayClass_Pass0>()
		return


