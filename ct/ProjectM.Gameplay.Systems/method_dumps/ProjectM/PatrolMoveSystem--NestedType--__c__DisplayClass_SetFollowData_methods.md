Type: <>c__DisplayClass_SetFollowData


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits, ProjectM.MovePatrolState& patrolState, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets)
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = activeUnits.Length

		if (length > 0)

		    System.Int32 length2 = activeUnits.Length

		    if (local6 < length2)

		        T item = activeUnits.Item
		          = .
		          = .

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)

		            T item2 = .Item
		              = .
		              = .

		            if (item2 != 0)

		                T item3 = .Item
		                  = .
		                  = .

		                T item4 = .Item
		                  = .
		                  = .
		                  = .

		                T value = .Value
		                  = .

		                T item5 = .Item
		                  = .
		                  = patrolState.

		                [instruction error - managed method being called is null]

		                if (item5 != 0)

		                    Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                    Unity.Entities.DynamicBuffer`1<T> item7 = .Item
		                      = this.

		                    ProjectM.ModificationId modificationId = .ApplyModification()
		                      = this.
		                    ulong local26 = 0

		                    ProjectM.ModificationId modificationId2 = .ApplyModification()

		                    activeUnits.set_Item(local6, local26) //(Int32 index, T value)
		                endif
                        

		                .set_Item()
		            endif
                    
		            local6 += 1

		            System.Int32 length3 = activeUnits.Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	System.Void ReadFromDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		this. = modificationReferences
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	System.Void WriteToDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		  = this.
		displayClass.modificationStruct = constant1
		displayClass.modificationStruct.ModificationReferences = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MovePatrolState> runtime_patrolState = runtimes.runtime_patrolState
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.MovePatrolState movePatrolState = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	System.Void ScheduleTimeInitialize(ProjectM.PatrolMoveSystem componentSystem, ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PatrolMoveSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Follower>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Follower_0 = constant14
		this._ComponentDataFromEntity_Follower_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant17
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.EntityModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_EntityModificationBuffer_2 = constant20
		this. = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.IntModificationBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_IntModificationBuffer_3 = constant22
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData/ProjectM.RunWithoutJobSystem_00000B29$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData <>c__DisplayClass_SetFollowData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData>()
		return


