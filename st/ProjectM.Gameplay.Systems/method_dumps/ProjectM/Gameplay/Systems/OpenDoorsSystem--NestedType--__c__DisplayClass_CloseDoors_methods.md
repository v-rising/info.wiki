Type: <>c__DisplayClass_CloseDoors


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.OpenDoorsBuffer>& doorBuffer, ProjectM.OpenDoors& openDoorsInVicinity)

		T item = .Item
		  = .

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()

		System.Int32 length = doorBuffer.Length
		ulong local11 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    ProjectM.OpenDoorsBuffer item2 = doorBuffer.Item

		    T item3 = doorBuffer.Item

		    [instruction error - managed method being called is null]

		    if (item3 != 0)
                goto INSN_18068D075
            endif
		    local11 += 1

		    System.Int32 length3 = .Length
		endif
        

		ProjectM.OpenDoorsBuffer item4 = doorBuffer.Item

		doorBuffer.RemoveAt(length) //(Int32 index)

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_18068D075
        endif

		T item5 = .Item
		  = .
		  = .
		  = .
		  = .

		if (constant39 == 0)
            goto INSN_18068D075
        endif

		.set_Item()

		INSN_18068D075:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.CollisionDetection collision = displayClass.collision
		this.collision = collision
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.collision = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.OpenDoors openDoors = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.OpenDoorsSystem componentSystem, ProjectM.Gameplay.Systems.OpenDoorsSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(OpenDoorsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant12
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Door> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Door>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Door_1 = constant14
		this._ComponentDataFromEntity_Door_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000015A5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors <>c__DisplayClass_CloseDoors = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors>()
		return


