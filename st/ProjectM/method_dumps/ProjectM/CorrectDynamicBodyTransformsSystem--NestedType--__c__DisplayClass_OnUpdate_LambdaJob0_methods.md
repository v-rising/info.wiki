Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CorrectDynamicBodyTransforms& correctDynamicBodyTransforms, Unity.Entities.DynamicBuffer`1<ProjectM.EntityMatrixElement>& entityMatrixBuffer)
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = correctDynamicBodyTransforms.
		      = correctDynamicBodyTransforms.
		      = correctDynamicBodyTransforms.

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		    Unity.Mathematics.float4 float4 = float4x4.c1
		    Unity.Mathematics.float4 float42 = float4x4.c2
		    Unity.Mathematics.float4 float43 = float4x4.c3

		    Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		    System.Single single = position.z

		    this.set_Item()

		    Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		    .set_Item()

		    .set_Item()
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CorrectDynamicBodyTransforms correctDynamicBodyTransforms = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CorrectDynamicBodyTransformsSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(CorrectDynamicBodyTransformsSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant12
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant15
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LocalToWorld_2 = constant17
		this._ComponentDataFromEntity_LocalToWorld_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000010AC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


