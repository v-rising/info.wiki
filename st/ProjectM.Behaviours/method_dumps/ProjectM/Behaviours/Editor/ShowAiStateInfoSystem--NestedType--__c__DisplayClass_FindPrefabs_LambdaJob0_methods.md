Type: <>c__DisplayClass_FindPrefabs_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> aggroBuffer, ProjectM.AggroConsumer& aggroConsumer)
		ulong local3 = 0
		Unity.Entities.Entity _Entity = aggroConsumer.AlertTarget._Entity
		this.consumer = constant8
		System.Single damageWeight = aggroConsumer.DamageWeight
		this. = _Entity
		Unity.Mathematics.float3 preCombatPosition = aggroConsumer.PreCombatPosition
		this. = damageWeight
		this. = preCombatPosition
		ProjectM.ModifiableBool active = aggroConsumer.Active
		ulong local8 = 0
		this. = active

		System.Int32 length = aggroBuffer.Length

		if (length > 0)

		    ProjectM.AggroBuffer item = aggroBuffer.Item
		    Unity.Entities.Entity entity = item.Entity
		    System.Single externalValue = item.ExternalValue

		    ProjectM.AggroBuffer item2 = aggroBuffer.Item
		    System.Double nextPlayerCombatBuffSpawnTime = item2.NextPlayerCombatBuffSpawnTime

		    .Add(local3) //(T& value)
		    local8 += 1

		    System.Int32 length2 = aggroBuffer.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_0& displayClass)
		ProjectM.AggroConsumer consumer = displayClass.consumer
		ProjectM.ModifiableBool active = displayClass.consumer.Active
		Unity.Entities.Entity _Entity = displayClass.consumer.AlertTarget._Entity
		this.consumer = consumer
		System.Single damageWeight = displayClass.consumer.DamageWeight
		this. = _Entity
		Unity.Mathematics.float3 preCombatPosition = displayClass.consumer.PreCombatPosition
		this. = damageWeight
		this. = preCombatPosition
		Unity.Collections.NativeList`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/AggroOnScreenPrefab> prefabs = displayClass.prefabs
		this. = active
		this.prefabs = prefabs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_0& displayClass)
		  = this.
		  = this.
		displayClass.consumer = constant1
		  = this.
		displayClass.consumer.AlertTarget._Entity = 
		  = this.
		displayClass.consumer.DamageWeight = constant1
		displayClass.consumer.PreCombatPosition = 
		Unity.Collections.NativeList`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/AggroOnScreenPrefab> prefabs = this.prefabs
		displayClass.consumer.Active = 
		displayClass.prefabs = prefabs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.Editor.ShowAiStateInfoSystem componentSystem, ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiStateInfoSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant10
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0/ProjectM.Behaviours.Editor.RunWithoutJobSystem_000006B8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0 <>c__DisplayClass_FindPrefabs_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0>()
		return


