Type: <>c__DisplayClass_SpawnNetworkedSubScenePrefabs


	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SubSceneNetworkedPrefab& subScenePrefab)
		ulong local3 = 0

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item3 = .Item
		    else
		        ulong local9 = 0
		    endif
            

		    System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_181D0FC70
            endif
		    Unity.Entities.Entity neutralTeam = this.neutralTeam

		    ..ctor(neutralTeam) //(Entity value)

		    INSN_181D0FC70:

		    T item4 = .Item
		      = .

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_181D0FCF3
            endif

		    T item5 = .Item

		    ..ctor()

		    INSN_181D0FCF3:
		    ulong local19 = 0

		    [instruction error - managed method being called is null]

		    ProjectM.NetworkedSubScenePrefabSpawning.InstantiatePrefabAndNetworkedChildren()
		    return
		endif
        

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	System.Void ReadFromDisplayClass(ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Entities.Entity neutralTeam = displayClass.neutralTeam
		  = displayClass.
		this.neutralTeam = neutralTeam
		this.spawnAccessors = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this. = 
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	System.Void WriteToDisplayClass(ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Entities.Entity neutralTeam = this.neutralTeam
		  = this.
		displayClass.neutralTeam = neutralTeam
		displayClass.spawnAccessors = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass. = 
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SubSceneNetworkedPrefab subSceneNetworkedPrefab = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	System.Void ScheduleTimeInitialize(ProjectM.SubScenePrefabSpawnerSystem componentSystem, ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SubScenePrefabSpawnerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant16
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant20
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformIndex> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.StaticTransformIndex>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_StaticTransformIndex_2 = constant24
		this._ComponentDataFromEntity_StaticTransformIndex_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Team_3 = constant28
		this._ComponentDataFromEntity_Team_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Gameplay.Script_InspectTarget_Data> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Gameplay.Script_InspectTarget_Data>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Script_InspectTarget_Data_4 = constant30
		this._ComponentDataFromEntity_Script_InspectTarget_Data_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs/ProjectM.RunWithoutJobSystem_00001B68$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs <>c__DisplayClass_SpawnNetworkedSubScenePrefabs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs>()
		return


