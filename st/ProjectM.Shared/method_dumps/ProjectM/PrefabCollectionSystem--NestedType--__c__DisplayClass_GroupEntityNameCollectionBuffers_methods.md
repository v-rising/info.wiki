Type: <>c__DisplayClass_GroupEntityNameCollectionBuffers


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.EntityNameCollectionBuffer>& entities)
		ulong local3 = 0

		System.Int32 capacity = this.Capacity

		System.Int32 length = .Length

		this.set_Capacity()
		ulong local7 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean = .Add()

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    T item3 = .Item

		    this.Add()
		    local7 += 1

		    System.Int32 length3 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	System.Void ReadFromDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0& displayClass)
		Unity.Collections.NativeMultiHashMap`2<Unity.Collections.FixedString128,Unity.Entities.Entity> namesToSet = displayClass.namesToSet
		this.namesToSet = namesToSet
		Unity.Collections.NativeHashSet`1<Unity.Collections.FixedString128> names = displayClass.names
		this.names = names
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	System.Void WriteToDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0& displayClass)
		displayClass.namesToSet = constant1
		Unity.Collections.NativeHashSet`1<Unity.Collections.FixedString128> names = this.names
		displayClass.names = names
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	System.Void ScheduleTimeInitialize(ProjectM.PrefabCollectionSystem componentSystem, ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PrefabCollectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass118_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers/ProjectM.RunWithoutJobSystem_00000C02$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers <>c__DisplayClass_GroupEntityNameCollectionBuffers = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers>()
		return


