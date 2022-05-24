Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Presentation.MoodManagerComponent moodManager)
		UnityEngine.Light mainLight = moodManager.MainLight

		ProjectM.CloudCookieLight component = mainLight.GetComponent<ProjectM.CloudCookieLight>()
		this.cloudCookieLight = component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0& displayClass)
		this.cloudCookieLight = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.cloudCookieLight = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Presentation.MoodManagerComponent moodManagerComponent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(moodManagerComponent) //(MoodManagerComponent moodManager)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.CloudCookieSystem componentSystem, ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CloudCookieSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


