Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TeleportBuff& teleportBuff, ProjectM.FadeToBlack_Manual& fadeToBlack, ProjectM.Buff& buff, ProjectM.Age& age)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local9 = item.GuidHash
		endif
        
		  = teleportBuff.

		ProjectM.DebugHelper.LogIfNaN()

		if (teleportBuff.FrameSpawned >= 0)
            goto INSN_18071B7E9
        endif
		teleportBuff.FrameSpawned = constant25
		System.Double serverTime = this.serverTime
		teleportBuff.TimeSpawned = serverTime

		INSN_18071B7E9:

		if (constant26 >= fadeToBlack.ManualFadeDurationIn)
            goto INSN_18071B807
        endif

		INSN_18071B807:

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_18071B84E
        endif
		  = teleportBuff.

		.set_Item()

		INSN_18071B84E:
		  = teleportBuff.

		ProjectM.DebugHelper.LogIfNaN()

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_18071B8BD
        endif
		  = teleportBuff.

		.set_Item()

		INSN_18071B8BD:

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_18071B92F
        endif

		T item2 = .Item
		  = teleportBuff.

		.set_Item()

		INSN_18071B92F:

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_18071B9B4
        endif

		ProjectM.ControlledBy item3 = .Item

		T item4 = .Item

		if (item4 <= teleportBuff.FrameSpawned)
            goto INSN_18071B9BB
        endif

		INSN_18071B9B4:

		INSN_18071B9BB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TeleportBuffSystem_Server/<>c__DisplayClass3_0& displayClass)
		System.Int32 serverFrame = displayClass.serverFrame
		this.serverFrame = serverFrame
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TeleportBuffSystem_Server/<>c__DisplayClass3_0& displayClass)
		displayClass.serverFrame = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.FadeToBlack_Manual> runtime_fadeToBlack = runtimes.runtime_fadeToBlack
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TeleportBuff teleportBuff = .For(local5) //(Int32 i)

		    ProjectM.FadeToBlack_Manual fadeToBlack_Manual = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TeleportBuffSystem_Server componentSystem, ProjectM.TeleportBuffSystem_Server/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportBuffSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant16
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant19
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LastTranslation_2 = constant22
		this._ComponentDataFromEntity_LastTranslation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_3 = constant26
		this._ComponentDataFromEntity_PlayerCharacter_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_ControlledBy_4 = constant30
		this._ComponentDataFromEntity_ControlledBy_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_User_5 = constant32
		this._ComponentDataFromEntity_User_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000511$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TeleportBuffSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


