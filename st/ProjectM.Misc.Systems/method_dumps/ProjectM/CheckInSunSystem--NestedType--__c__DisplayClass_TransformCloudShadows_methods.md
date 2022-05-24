Type: <>c__DisplayClass_TransformCloudShadows


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CloudCookie& cloudCookie, Unity.Transforms.LocalToWorld& localToWorld)
		System.Single single = this.lightRight.z

		ProjectM.CheckInSunSystem.TransformCloud()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	System.Void ReadFromDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_1& displayClass)
		this.projectionMatrix = 0
		this. = 0
		this. = 0
		this. = 0
		this.lightRight.z = 0
		this.cloudRectanglesList = constant9
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	System.Void WriteToDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_1& displayClass)
		System.Single single = this.lightRight.z
		  = this.
		displayClass.CS$<>8__locals1.projectionMatrix = constant1
		  = this.
		displayClass.CS$<>8__locals1.projectionMatrix.c1 = 
		  = this.
		displayClass.CS$<>8__locals1.projectionMatrix.c2 = constant1
		displayClass.CS$<>8__locals1.projectionMatrix.c3 = 
		Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudRectangle> cloudRectanglesList = this.cloudRectanglesList
		displayClass.CS$<>8__locals1.lightRight.z = single
		displayClass.cloudRectanglesList = cloudRectanglesList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CloudCookie cloudCookie = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	System.Void ScheduleTimeInitialize(ProjectM.CheckInSunSystem componentSystem, ProjectM.CheckInSunSystem/<>c__DisplayClass9_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CheckInSunSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows/ProjectM.RunWithoutJobSystem_00000103$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows <>c__DisplayClass_TransformCloudShadows = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows>()
		return


