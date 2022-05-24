Type: <>c__DisplayClass_TransformAndCullCloudShadows


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	System.Void OriginalLambdaBody(ProjectM.CloudCookie& cloudCookie, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.Presentation.CloudCookieSystem.CalculateCloud()

		if (boolean != False)

		    .Add(local3) //(T& value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	System.Void ReadFromDisplayClass(ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Mathematics.float4x4 projectionMatrix = displayClass.projectionMatrix
		System.Single single = displayClass.lightRight.z
		Unity.Mathematics.float4 float4 = displayClass.projectionMatrix.c1
		this.projectionMatrix = projectionMatrix
		Unity.Mathematics.float4 float42 = displayClass.projectionMatrix.c2
		this. = float4
		Unity.Mathematics.float4 float43 = displayClass.projectionMatrix.c3
		this. = float42
		Unity.Collections.NativeList`1<ProjectM.CloudInProjectionSpace> clouds = displayClass.clouds
		this.lightRight.z = single
		this. = float43
		this.clouds = clouds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	System.Void WriteToDisplayClass(ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0& displayClass)
		System.Single single = this.lightRight.z
		  = this.
		displayClass.projectionMatrix = constant1
		  = this.
		displayClass.projectionMatrix.c1 = 
		  = this.
		displayClass.projectionMatrix.c2 = constant1
		Unity.Collections.NativeList`1<ProjectM.CloudInProjectionSpace> clouds = this.clouds
		displayClass.lightRight.z = single
		displayClass.projectionMatrix.c3 = 
		displayClass.clouds = clouds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CloudCookie cloudCookie = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.CloudCookieSystem componentSystem, ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CloudCookieSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows/ProjectM.Presentation.RunWithoutJobSystem_00000165$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows <>c__DisplayClass_TransformAndCullCloudShadows = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows>()
		return


