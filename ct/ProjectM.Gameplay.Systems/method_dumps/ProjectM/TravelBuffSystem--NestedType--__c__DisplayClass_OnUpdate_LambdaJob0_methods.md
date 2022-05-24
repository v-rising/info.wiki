Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TravelBuff& travelBuff, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifeTime)
		System.Int32 120 = 120
		Unity.Mathematics.float3 endPosition = travelBuff.EndPosition
		System.Single single = travelBuff.EndPosition.z
		ulong local10 = 0
		  = travelBuff.

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotationSafe()

		.AddCurve()

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TravelBuffSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.AddMovementCurveEntry movementCurves = displayClass.movementCurves
		Unity.Collections.NativeArray`1<System.Int32> nativeArray = displayClass.movementCurves.Id
		this.currentTime = constant1
		this.movementCurves = movementCurves
		this.movementCurves.Id = nativeArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TravelBuffSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.AddMovementCurveEntry movementCurves = this.movementCurves
		Unity.Collections.NativeArray`1<System.Int32> nativeArray = this.movementCurves.Id
		displayClass.currentTime = constant1
		displayClass.movementCurves = movementCurves
		displayClass.movementCurves.Id = nativeArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TravelBuff travelBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TravelBuffSystem componentSystem, ProjectM.TravelBuffSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TravelBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Height> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Height>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Height_0 = constant12
		this._ComponentDataFromEntity_Height_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant14
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000550$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


