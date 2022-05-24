Type: <>c__DisplayClass_AddToLookups


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.PrefabCollectionBuffer>& prefabs)
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    this.set_Item()

		    .set_Item()
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	System.Void ReadFromDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0& displayClass)
		this.assetGuidMap = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> assetNameMap = displayClass.assetNameMap
		this.assetNameMap = assetNameMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	System.Void WriteToDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0& displayClass)
		displayClass.assetGuidMap = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> assetNameMap = this.assetNameMap
		displayClass.assetNameMap = assetNameMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	System.Void ScheduleTimeInitialize(ProjectM.PrefabCollectionSystem componentSystem, ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PrefabCollectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass118_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups/ProjectM.RunWithoutJobSystem_00000BF9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups <>c__DisplayClass_AddToLookups = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups>()
		return


