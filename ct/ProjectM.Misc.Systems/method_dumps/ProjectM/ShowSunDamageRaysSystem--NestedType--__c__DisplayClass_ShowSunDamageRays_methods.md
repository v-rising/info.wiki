Type: <>c__DisplayClass_ShowSunDamageRays


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation)
		  = translation.
		  = this.

		Unity.Mathematics.float3 pos = ProjectM.SunUtility.GetPos()
		ProjectM.ShowSunDamageRaysSystem <>4__this = this.<>4__this
		  = this.

		System.Boolean boolean = ProjectM.SunUtility.RunRaycastTo()

		if (boolean == False)

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.

		    UnityEngine.Color red = UnityEngine.Color.red
		else

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.

		    UnityEngine.Color yellow = UnityEngine.Color.yellow
		endif
        

		UnityEngine.Debug.DrawLine()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	System.Void ReadFromDisplayClass(ProjectM.ShowSunDamageRaysSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		ProjectM.ShowSunDamageRaysSystem <>4__this = displayClass.<>4__this
		this. = 
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	System.Void WriteToDisplayClass(ProjectM.ShowSunDamageRaysSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass. = 
		ProjectM.ShowSunDamageRaysSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(translation) //(Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	System.Void ScheduleTimeInitialize(ProjectM.ShowSunDamageRaysSystem componentSystem, ProjectM.ShowSunDamageRaysSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowSunDamageRaysSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays <>c__DisplayClass_ShowSunDamageRays = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowSunDamageRaysSystem/ProjectM.<>c__DisplayClass_ShowSunDamageRays>()
		return


