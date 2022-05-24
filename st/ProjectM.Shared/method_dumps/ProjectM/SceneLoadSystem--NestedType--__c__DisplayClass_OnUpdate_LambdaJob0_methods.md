Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SceneLoadSystem/WaitForTargetSceneLoad& waitForSceneLoad)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		    ProjectM.SceneLoadSystem <>4__this = this.<>4__this

		    if (waitForSceneLoad.OnlyLoadMetadata == False)

		        .Add()
		        Unity.Scenes.SceneSystem sceneSystem = this.sceneSystem

		        System.Boolean isSceneLoaded = sceneSystem.IsSceneLoaded()

		        if (isSceneLoaded != False)
                    goto INSN_1808C4E22
                endif
		        return
		    endif
            

		    .Add()
		    Unity.Scenes.SceneSystem sceneSystem2 = this.sceneSystem

		    System.Boolean isSceneMetadataLoaded = ProjectM.SceneSystemExtensions.IsSceneMetadataLoaded()

		    if (isSceneMetadataLoaded == False)
                goto INSN_1808C4F76
            endif

		    INSN_1808C4E22:
		      = waitForSceneLoad.

		    System.String string = System.String.Format()

		    UnityEngine.Debug.Log(string) //(Object message)

		    .Add()
		else

		    System.String string2 = System.String.Format()

		    UnityEngine.Debug.Log(string2) //(Object message)

		    .Add()

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1808C4F76
            endif
		endif
        

		.Add()

		INSN_1808C4F76:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SceneLoadSystem/<>c__DisplayClass14_0& displayClass)
		System.String worldName = displayClass.worldName
		this.worldName = worldName
		Unity.Collections.NativeList`1<Unity.Entities.Entity> doneSceneLoads_Trackers = displayClass.doneSceneLoads_Trackers
		this.<>4__this = constant1
		this.doneSceneLoads_Trackers = doneSceneLoads_Trackers
		Unity.Collections.NativeList`1<Unity.Entities.Entity> doneSceneLoads_Scenes = displayClass.doneSceneLoads_Scenes
		this.doneSceneLoads_Scenes = doneSceneLoads_Scenes
		Unity.Scenes.SceneSystem sceneSystem = displayClass.sceneSystem
		this.sceneSystem = sceneSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SceneLoadSystem/<>c__DisplayClass14_0& displayClass)
		displayClass.worldName = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> doneSceneLoads_Trackers = this.doneSceneLoads_Trackers
		ProjectM.SceneLoadSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		displayClass.doneSceneLoads_Trackers = doneSceneLoads_Trackers
		Unity.Collections.NativeList`1<Unity.Entities.Entity> doneSceneLoads_Scenes = this.doneSceneLoads_Scenes
		displayClass.doneSceneLoads_Scenes = doneSceneLoads_Scenes
		Unity.Scenes.SceneSystem sceneSystem = this.sceneSystem
		displayClass.sceneSystem = sceneSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SceneLoadSystem/WaitForTargetSceneLoad waitForTargetSceneLoad = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SceneLoadSystem componentSystem, ProjectM.SceneLoadSystem/<>c__DisplayClass14_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SceneLoadSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.RequestSceneLoaded> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.RequestSceneLoaded>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_RequestSceneLoaded_0 = constant13
		this._ComponentDataFromEntity_RequestSceneLoaded_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WaitingForSceneLoad> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.WaitingForSceneLoad>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_WaitingForSceneLoad_1 = constant15
		this._ComponentDataFromEntity_WaitingForSceneLoad_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


