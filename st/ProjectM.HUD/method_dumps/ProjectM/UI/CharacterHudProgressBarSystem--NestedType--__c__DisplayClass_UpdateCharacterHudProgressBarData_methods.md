Type: <>c__DisplayClass_UpdateCharacterHudProgressBarData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	System.Void OriginalLambdaBody(ProjectM.UI.UseCharacterHudProgressBar& useCharacterHudProgressBar, ProjectM.LifeTime& lifeTime, ProjectM.Age& age, ProjectM.Buff& buff, ProjectM.EntityCreator& entityCreator, ProjectM.EntityOwner& entityOwner)
		ulong local7 = 0
		useCharacterHudProgressBar.Progress = constant6
		useCharacterHudProgressBar.MaxProgress = constant8
		useCharacterHudProgressBar.Target = constant8

		[instruction error - managed method being called is null]
		ulong local9 = 0
		useCharacterHudProgressBar.BuffOwner = constant8

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (constant8 == 0)

		    System.Boolean boolean = .TryGetSyncedEntity()

		    if (boolean != False)
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean != False)
		        else
		        else
		        endif
                
		        useCharacterHudProgressBar.BuffOwner = constant8

		        System.Boolean boolean2 = ProjectM.UI.CharacterHudProgressBarSystem.PassesFilterRequirements()

		        if (boolean2 == False)
                    goto INSN_18059FFDD
                endif

		        if (useCharacterHudProgressBar.ShowOn != 0)
                    goto INSN_18059FF43
                endif

		        INSN_18059FF43:
		        Unity.Entities.Entity buffOwner = useCharacterHudProgressBar.BuffOwner

		        System.Boolean boolean3 = .HasComponent(buffOwner) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_18059FFDD
                endif

		        T item = .Item
		        System.Int32 importance = useCharacterHudProgressBar.Importance

		        if (importance <= )
                    goto INSN_18059FFDD
                endif
		        System.Single progress = useCharacterHudProgressBar.Progress
		        System.Int32 guidHash = useCharacterHudProgressBar.GuidHash
		        progress = local24

		        .set_Item()

		        INSN_18059FFDD:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHudProgressBarSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		  = displayClass.
		this.teamChecker = constant1
		ProjectM.UI.UIDataSystem/LocalUserData localUserData = displayClass.localUserData
		this. = 
		Unity.Entities.Entity controlledEntity = displayClass.localUserData.ControlledEntity
		this.localUserData = localUserData
		Unity.Mathematics.float3 characterPosition = displayClass.localUserData.CharacterPosition
		this.localUserData.ControlledEntity = controlledEntity
		  = displayClass.
		this.localUserData.CharacterPosition = characterPosition
		System.Single single = displayClass.localUserData.ControlledPosition.y
		this. = controlledEntity
		  = displayClass.
		this.localUserData.ControlledPosition.y = single
		  = displayClass.
		this. = controlledEntity
		this. = single
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHudProgressBarSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		  = this.
		displayClass.teamChecker = constant1
		ProjectM.UI.UIDataSystem/LocalUserData localUserData = this.localUserData
		displayClass. = 
		Unity.Entities.Entity controlledEntity = this.localUserData.ControlledEntity
		displayClass.localUserData = localUserData
		Unity.Mathematics.float3 characterPosition = this.localUserData.CharacterPosition
		displayClass.localUserData.ControlledEntity = controlledEntity
		  = this.
		displayClass.localUserData.CharacterPosition = characterPosition
		System.Single single = this.localUserData.ControlledPosition.y
		displayClass. = controlledEntity
		  = this.
		displayClass.localUserData.ControlledPosition.y = single
		  = this.
		displayClass. = controlledEntity
		displayClass. = single
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Age> runtime_age = runtimes.runtime_age
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityCreator> runtime_entityCreator = runtimes.runtime_entityCreator
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UI.UseCharacterHudProgressBar useCharacterHudProgressBar = runtimes.For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.EntityCreator entityCreator = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHudProgressBarSystem componentSystem, ProjectM.UI.CharacterHudProgressBarSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHudProgressBarSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UI.CharacterHudProgressBar> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UI.CharacterHudProgressBar>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CharacterHudProgressBar_0 = constant9
		this._ComponentDataFromEntity_CharacterHudProgressBar_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData/ProjectM.UI.RunWithoutJobSystem_000003F4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData <>c__DisplayClass_UpdateCharacterHudProgressBarData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData>()
		return


