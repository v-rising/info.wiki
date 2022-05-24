Type: <>c__DisplayClass_OnUpdate_LambdaJob7


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void OriginalLambdaBody(ProjectM.PatrolState& patrolState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets)
		Unity.Entities.Entity toWaypoint = patrolState.ToWaypoint

		[instruction error - managed method being called is null]

		if ( != 0)

		    UnityEngine.Color yellow = UnityEngine.Color.yellow

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .

		    [instruction error - managed method being called is null]

		    ProjectM.ShowAiSystem.DrawLine()

		    [instruction error - managed method being called is null]
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void ReadFromDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void WriteToDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.PatrolState patrolState = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void ScheduleTimeInitialize(ProjectM.ShowAiSystem componentSystem, ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PathWaypointNode> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PathWaypointNode>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PathWaypointNode_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7 <>c__DisplayClass_OnUpdate_LambdaJob7 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7>()
		return


