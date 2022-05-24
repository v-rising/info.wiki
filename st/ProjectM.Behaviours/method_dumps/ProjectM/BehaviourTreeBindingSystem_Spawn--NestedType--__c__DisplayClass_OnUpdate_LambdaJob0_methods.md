Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Behaviours.BehaviourTreeInstance& instance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& blackboardBuffer, ProjectM.Behaviours.BehaviourTreeBinding& binding)

		if (constant1 == 0)
		endif
        

		Unity.Entities.Entity item = this.Item
		instance.TreeEntity = item

		ProjectM.Behaviours.BehaviourTreeBlackboardSize item2 = .Item
		System.Int32 local6 = item2.Value

		blackboardBuffer.ResizeUninitialized(local6) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<Stunlock.Sequencer.BlackboardElement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BehaviourTreeBindingSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BehaviourTreeBindingSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    ProjectM.Behaviours.BehaviourTreeInstance behaviourTreeInstance = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Behaviours.BehaviourTreeBinding behaviourTreeBinding = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BehaviourTreeBindingSystem_Spawn componentSystem, ProjectM.BehaviourTreeBindingSystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BehaviourTreeBindingSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeBlackboardSize> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeBlackboardSize>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeBlackboardSize_0 = constant10
		this._ComponentDataFromEntity_BehaviourTreeBlackboardSize_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000000DE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BehaviourTreeBindingSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


