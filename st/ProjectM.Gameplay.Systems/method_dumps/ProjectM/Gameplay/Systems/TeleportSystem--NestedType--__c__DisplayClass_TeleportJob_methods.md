Type: <>c__DisplayClass_TeleportJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityCategory& entityCategory, Unity.Transforms.Translation& translation)

		if (constant7 == 0)
		      = this.

		    if (Add <= 13)
		        entity += constant10

		        System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		        if (boolean != False)

		            ProjectM.Team item = .Item
		              = item.
		              = this.

		            System.Boolean isAllies = .IsAllies()

		            if (isAllies != False)
                        goto INSN_180727881
                    endif
		        endif
                
		          = translation.
		          = this.
		        System.Single closestSqr = this.closestSqr

		        if (closestSqr <= )
                    goto INSN_180727881
                endif
		        this.closestEntity = boolean
		        this.closestSqr = 

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 == False)
                    goto INSN_1807272DA
                endif

		        ProjectM.Team item2 = .Item
		          = item2.
		        ProjectM.Team selfTeam = this.selfTeam
		          = this.

		        System.Boolean isAllies2 = .IsAllies()

		        if (isAllies2 == False)
                    goto INSN_180727881
                endif

		        INSN_1807272DA:
		          = translation.
		          = this.
		        System.Single closestSqr2 = this.closestSqr

		        if (closestSqr2 <= selfTeam)
                    goto INSN_180727881
                endif
		        this.closestEntity = isAllies2
		        this.closestSqr = selfTeam

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_180727881
                endif

		        [instruction error - managed method being called is null]

		        if (boolean3 != False)
                    goto INSN_180727881
                endif
		          = translation.
		          = this.
		        System.Single closestSqr3 = this.closestSqr

		        if (closestSqr3 <= closestSqr2)
                    goto INSN_180727881
                endif
		        this.closestEntity = boolean3
		        this.closestSqr = closestSqr2

		        [instruction error - managed method being called is null]

		        if (boolean3 != False)
                    goto INSN_180727881
                endif
		        closestSqr2 = closestSqr3
		          = translation.
		        closestSqr2 = closestSqr3
		          = this.
		        System.Single closestSqr4 = this.closestSqr

		        if (closestSqr4 <= closestSqr2)
                    goto INSN_180727881
                endif
		        this.closestEntity = boolean3
		        this.closestSqr = closestSqr2

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_180727527
                endif

		        ProjectM.Team item3 = .Item
		          = item3.
		          = this.

		        System.Boolean isAllies3 = .IsAllies()

		        if (isAllies3 != False)
                    goto INSN_180727881
                endif

		        INSN_180727527:
		          = translation.
		        Unity.Mathematics.float2 mousePosition = this.mousePosition
		        System.Single closestSqr5 = this.closestSqr

		        if (closestSqr5 <= mousePosition)
                    goto INSN_180727881
                endif
		        this.closestEntity = isAllies3
		        this.closestSqr = mousePosition

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 == False)
                    goto INSN_180727881
                endif

		        ProjectM.Team item4 = .Item
		          = item4.
		          = this.

		        System.Boolean isAllies4 = .IsAllies()

		        if (isAllies4 == False)
                    goto INSN_180727881
                endif
		          = translation.
		        System.Single single = this.mousePosition.y
		        System.Single closestSqr6 = this.closestSqr

		        if (closestSqr6 <= single)
                    goto INSN_180727881
                endif
		        this.closestEntity = isAllies4
		        this.closestSqr = single

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_180727881
                endif
		          = translation.
		        Unity.Mathematics.float2 mousePosition2 = this.mousePosition
		        System.Single closestSqr7 = this.closestSqr

		        if (closestSqr7 <= mousePosition2)
                    goto INSN_180727881
                endif
		        this.closestSqr = mousePosition2
		        this.closestEntity = boolean6
		        isAllies4 = boolean6

		        System.Boolean boolean7 = .HasComponent()
		        isAllies4 = boolean7
		        isAllies4 = boolean7

		        System.Boolean boolean8 = .HasComponent()

		        if (boolean8 == False)
                    goto INSN_180727881
                endif

		        ProjectM.Team item5 = .Item
		          = item5.
		          = this.

		        System.Boolean isAllies5 = .IsAllies()

		        if (isAllies5 != False)
                    goto INSN_180727881
                endif

		        System.Boolean boolean9 = .HasComponent()

		        if (boolean9 == False)
                    goto INSN_180727881
                endif

		        [instruction error - managed method being called is null]
		        Unity.Entities.Entity selfCharacterEntity = this.selfCharacterEntity

		        [instruction error - managed method being called is null]

		        if (boolean9 == False)
                    goto INSN_180727881
                endif

		        System.Boolean boolean10 = .HasComponent(selfCharacterEntity) //(Entity entity)

		        if (boolean10 == False)
                    goto INSN_180727881
                endif

		        ProjectM.Team item6 = .Item
		          = item6.
		          = this.

		        System.Boolean isAllies6 = .IsAllies()

		        if (isAllies6 == False)
                    goto INSN_180727881
                endif

		        .Add()
		    endif
            
		    return

		    if (isAllies6 >= False)
                goto INSN_180727919
            endif

		    if (isAllies6 == False)
                goto INSN_18072791D
            endif

		    if (isAllies6 != False)
                goto INSN_180727925
            endif

		    if (isAllies6 <= False)
                goto INSN_180727931
            endif
		    entity += this

		    if (isAllies6 <= False)
                goto INSN_18072793D
            endif

		    if (isAllies6 > False)
                goto INSN_180727945
            endif
		    entity += Add



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.TeleportSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.teleportData = constant1
		this. = 
		this.teamChecker = constant1
		this.teamChecker = 
		this.teamChecker = constant1
		this.teamChecker = 
		this.teamChecker = constant1
		this.teamChecker = 
		this.teamChecker = constant1
		this.teamChecker = 
		  = displayClass.
		ProjectM.Team selfTeam = displayClass.selfTeam
		this.selfTeam = selfTeam
		Unity.Mathematics.float2 mousePosition = displayClass.mousePosition
		System.Single single = displayClass.mousePosition.y
		this. = constant2
		  = displayClass.
		this. = constant2
		System.Single closestSqr = displayClass.closestSqr
		this.closestSqr = closestSqr
		Unity.Entities.Entity closestEntity = displayClass.closestEntity
		this.mousePosition = mousePosition
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = displayClass.entities
		this.closestEntity = closestEntity
		Unity.Entities.Entity selfCharacterEntity = displayClass.selfCharacterEntity
		this.selfCharacterEntity = selfCharacterEntity
		this.mousePosition.y = single
		this.entities = entities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.TeleportSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.teleportData = constant1
		displayClass. = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		  = this.
		ProjectM.Team selfTeam = this.selfTeam
		displayClass.selfTeam = selfTeam
		Unity.Mathematics.float2 mousePosition = this.mousePosition
		System.Single single = this.mousePosition.y
		displayClass. = constant2
		  = this.
		displayClass. = constant2
		System.Single closestSqr = this.closestSqr
		displayClass.closestSqr = closestSqr
		Unity.Entities.Entity closestEntity = this.closestEntity
		displayClass.mousePosition = mousePosition
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = this.entities
		displayClass.closestEntity = closestEntity
		Unity.Entities.Entity selfCharacterEntity = this.selfCharacterEntity
		displayClass.selfCharacterEntity = selfCharacterEntity
		displayClass.mousePosition.y = single
		displayClass.entities = entities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityCategory entityCategory = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.TeleportSystem componentSystem, ProjectM.Gameplay.Systems.TeleportSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant13
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VampireTag> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.VampireTag>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_VampireTag_1 = constant15
		this._ComponentDataFromEntity_VampireTag_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000167C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob <>c__DisplayClass_TeleportJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob>()
		return


