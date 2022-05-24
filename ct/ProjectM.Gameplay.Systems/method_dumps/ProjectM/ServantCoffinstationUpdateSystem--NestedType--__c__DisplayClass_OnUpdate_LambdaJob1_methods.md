Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Network.ChangeServantNameEvent& evt)

		System.Boolean isValid = ProjectM.Shared.FixedStringExtensions.IsValid()

		if (isValid != False)

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            ProjectM.ServantCoffinstation item = .Item
		            System.Single convertionProgress = item.ConvertionProgress
		              = item.
		            System.Byte byte0010 = item.ServantName.bytes.offset0016.byte0010
		            System.Byte byte00102 = item.ServantName.bytes.offset0032.byte0010
		            System.Byte byte0058 = item.ServantName.bytes.byte0058
		              = evt.
		            Unity.Collections.FixedString64 name = evt.Name
		            System.Byte byte0014 = evt.Name.bytes.offset0032.byte0014
		            System.Byte byte00142 = evt.Name.bytes.offset0016.byte0014

		            .set_Item()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.ServantCoffinstationUpdateSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.ServantCoffinstationUpdateSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.ChangeServantNameEvent changeServantNameEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.ServantCoffinstationUpdateSystem componentSystem, ProjectM.ServantCoffinstationUpdateSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantCoffinstationUpdateSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ServantCoffinstation_0 = constant9
		this._ComponentDataFromEntity_ServantCoffinstation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00000DB5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServantCoffinstationUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


