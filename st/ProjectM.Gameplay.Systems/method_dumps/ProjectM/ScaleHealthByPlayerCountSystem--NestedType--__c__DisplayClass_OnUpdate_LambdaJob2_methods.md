Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ScaleHealthByPlayerCountSystem/ScaleMaxHealthBuffModification& modification, ProjectM.Buff& buff, ProjectM.ScaleHealthByPlayerCountBuff& healthScaleBuff, Unity.Entities.DynamicBuffer`1<ProjectM.ScaleHealthByPlayerId>& scaleHealthByPlayerIdBuffer)
		. = 18446744073709551614
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 1)
		    ulong local10 = 0

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        T current = .Current
		          = .
		    endif
            
		    ulong local16 = 0
		    ulong local17 = 0

		    .Dispose()

		    if (local15 != 0)
                goto INSN_18064A74C
            endif

		    System.Int32 length2 = .Length

		    ProjectM.UnitLevel item = .Item
		    System.Int32 local21 = item.Level

		    ProjectM.UnitLevel item2 = .Item
		      = item2.

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    System.Single single = UnityEngine.Mathf.Clamp(local10, -10, local17) //(Single value, Single min, Single max)

		    System.Single single2 = UnityEngine.Mathf.InverseLerp(local17, 10, local17) //(Single a, Single b, Single value)

		    System.Int32 length3 = .Length
		    System.Single local32 = single2 * 0.5

		    [instruction error - managed method being called is null]

		    if (local15 == 0)
                goto INSN_18064A71C
            endif

		    System.Boolean boolean2 = .ModifyModification()

		    .set_Item()
		endif
        
		return

		INSN_18064A74C:



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.ScaleHealthByPlayerCountSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitLevel> getLevel = displayClass.getLevel
		Unity.Entities.LookupCache m_Cache = displayClass.getLevel.m_Cache
		this.getLevel = getLevel
		this. = m_Cache
		  = displayClass.
		this.getHealth = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this.getHealth.m_Cache = m_Cache
		  = displayClass.
		this.getFloatModifications = getFloatModifications
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.ScaleHealthByPlayerCountSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.getLevel = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth = this.getHealth
		displayClass.getLevel.m_Cache = 
		Unity.Entities.LookupCache m_Cache = this.getHealth.m_Cache
		displayClass.getHealth = getHealth
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass. = m_Cache
		  = this.
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.ScaleHealthByPlayerId> runtime_scaleHealthByPlayerIdBuffer = runtimes.runtime_scaleHealthByPlayerIdBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ScaleHealthByPlayerCountSystem/ScaleMaxHealthBuffModification scaleMaxHealthBuffModification = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ScaleHealthByPlayerCountBuff scaleHealthByPlayerCountBuff = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.ScaleHealthByPlayerCountSystem componentSystem, ProjectM.ScaleHealthByPlayerCountSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ScaleHealthByPlayerCountSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_000004DF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ScaleHealthByPlayerCountSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


