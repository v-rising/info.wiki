Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.Entity entities, ProjectM.Terrain.MapRegionNameComponent& mapRegionName, Unity.Transforms.Translation& translation)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean element = .GetElement()
		  = translation.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.Vector3 anchoredPosition = ProjectM.MapUtils.GetAnchoredPosition()
		System.Single single = anchoredPosition.z

		local4.SetData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ReadFromDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		ProjectM.UI.MapMenuMapper <>4__this = cS$<>8__locals2.<>4__this
		this.<>4__this = <>4__this
		System.Single regionNamesAlpha = displayClass.regionNamesAlpha
		this.regionNamesAlpha = regionNamesAlpha
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void WriteToDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		cS$<>8__locals2.<>4__this = constant2
		System.Single regionNamesAlpha = this.regionNamesAlpha
		displayClass.regionNamesAlpha = regionNamesAlpha
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.MapRegionNameComponent mapRegionNameComponent = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.UI.MapMenuMapper componentSystem, ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass46_2 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


