Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer>& followers)

		System.Int32 length = .Length

		if (length != 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            this.set_Item()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServantCoffinstationActionSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> ownerToConvertionTargetMap = displayClass.ownerToConvertionTargetMap
		this.ownerToConvertionTargetMap = ownerToConvertionTargetMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServantCoffinstationActionSystem/<>c__DisplayClass9_0& displayClass)
		displayClass.ownerToConvertionTargetMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServantCoffinstationActionSystem componentSystem, ProjectM.ServantCoffinstationActionSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantCoffinstationActionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantConvertable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantConvertable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantConvertable_0 = constant13
		this._ComponentDataFromEntity_ServantConvertable_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BloodConsumeSource> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.BloodConsumeSource>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_BloodConsumeSource_1 = constant15
		this._ComponentDataFromEntity_BloodConsumeSource_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000DCE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


