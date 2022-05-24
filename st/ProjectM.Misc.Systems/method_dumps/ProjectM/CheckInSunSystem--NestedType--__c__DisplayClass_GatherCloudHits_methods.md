Type: <>c__DisplayClass_GatherCloudHits


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.TakeDamageInSun& takeDamageInSun)
		ProjectM.ModifiableBool alwaysInSun = takeDamageInSun.AlwaysInSun
		ulong local5 = 0

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(alwaysInSun) //(ModifiableBool e)

		if (boolean == False)
		      = translation.
		      = this.
		      = this.
		      = this.

		    Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()
		    ulong local11 = 0

		    if ( > local11)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean2 = .Contains()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            System.Single xMax = .xMax

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            System.Single yMax = .yMax
		            xMax = yMax

		            [instruction error - managed method being called is null]

		            .Add()
		        endif
                
		        local11 += 1
		        local11 += 24
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	System.Void ReadFromDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_1& displayClass)
		this.projectionMatrix = 0
		this. = 0
		this. = 0
		Unity.Collections.NativeArray`1<ProjectM.CheckInSunSystem/CloudRectangle> cloudRectanglesArray = displayClass.cloudRectanglesArray
		this. = 0
		this.cloudRectanglesArray = cloudRectanglesArray
		Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudHit> cloudHits = displayClass.cloudHits
		this.cloudHits = cloudHits
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	System.Void WriteToDisplayClass(ProjectM.CheckInSunSystem/<>c__DisplayClass9_1& displayClass)
		  = this.
		displayClass.CS$<>8__locals1.projectionMatrix = constant1
		  = this.
		displayClass.CS$<>8__locals1.projectionMatrix.c1 = 
		  = this.
		displayClass.CS$<>8__locals1.projectionMatrix.c2 = constant1
		Unity.Collections.NativeArray`1<ProjectM.CheckInSunSystem/CloudRectangle> cloudRectanglesArray = this.cloudRectanglesArray
		displayClass.CS$<>8__locals1.projectionMatrix.c3 = 
		displayClass.cloudRectanglesArray = cloudRectanglesArray
		Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudHit> cloudHits = this.cloudHits
		displayClass.cloudHits = cloudHits
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.TakeDamageInSun takeDamageInSun = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	System.Void ScheduleTimeInitialize(ProjectM.CheckInSunSystem componentSystem, ProjectM.CheckInSunSystem/<>c__DisplayClass9_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CheckInSunSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits/ProjectM.RunWithoutJobSystem_00000115$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits <>c__DisplayClass_GatherCloudHits = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits>()
		return


