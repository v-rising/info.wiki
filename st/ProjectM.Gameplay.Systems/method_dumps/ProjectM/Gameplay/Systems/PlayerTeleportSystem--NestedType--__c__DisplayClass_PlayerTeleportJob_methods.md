Type: <>c__DisplayClass_PlayerTeleportJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)

		if (constant15 <= 5)
		     += constant17

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (constant15 != 0)
		          = controller.

		        System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		        if (boolean != False)

		            T item = .Item
		              = .
		              = this.

		            System.Boolean isAllies = .IsAllies()
		              = controller.

		            System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		            if (boolean2 != False)

		                T item2 = .Item
		                  = .
		                  = this.

		                System.Boolean isAllies2 = .IsAllies()
		                System.Boolean local20 = isAllies2 == False

		                if (local20 != False)
		                      = controller.

		                    System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		                    if (boolean3 != False)

		                        T item3 = .Item
		                          = this.
		                          = this.
		                          = .

		                        .set_Item(entity, entity) //(Entity entity, T value)

		                        System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		                        if (boolean4 != False)

		                            T item4 = .Item

		                            .set_Item(entity, entity) //(Entity entity, T value)
		                        endif
                                

		                        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		                        if (boolean5 == False)
                                    goto INSN_180696A52
                                endif

		                        T item5 = .Item

		                        .set_Item(entity, entity) //(Entity entity, T value)

		                        INSN_180696A52:
		                    endif
                            
		                endif
                        
		                return
		                 += constant15
		                System.Int64 local27 =  * 0x6967C3
		                System.Int64 local28 =  * 0x696850



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.PlayerTeleportSystem/<>c__DisplayClass2_1& displayClass)
		  = displayClass.
		ProjectM.Network.FromCharacter fromCharacter = displayClass.fromCharacter
		this. = 
		this.fromCharacter = fromCharacter
		this.teamChecker = fromCharacter
		this.teamChecker = 
		this.teamChecker = fromCharacter
		this.teamChecker = 
		this.teamChecker = fromCharacter
		this.teamChecker = 
		this.teamChecker = fromCharacter
		this.teamChecker = 
		ProjectM.Team callerTeam = displayClass.callerTeam
		  = displayClass.
		this.callerTeam = callerTeam
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslationFromEntity = displayClass.getTranslationFromEntity
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslationFromEntity.m_Cache
		this. = 0
		this.getTranslationFromEntity = getTranslationFromEntity
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> getLastTranslation = displayClass.getLastTranslation
		this.getTranslationFromEntity.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getLastTranslation.m_Cache
		this.getLastTranslation = getLastTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = displayClass.getPlayerCharacter
		this.getLastTranslation.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getPlayerCharacter.m_Cache
		this.getPlayerCharacter = getPlayerCharacter
		this.getPlayerCharacter.m_Cache = m_Cache3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.PlayerTeleportSystem/<>c__DisplayClass2_1& displayClass)
		  = this.
		ProjectM.Network.FromCharacter fromCharacter = this.fromCharacter
		displayClass. = 
		displayClass.fromCharacter = fromCharacter
		displayClass.CS$<>8__locals1.teamChecker = fromCharacter
		displayClass.CS$<>8__locals1.teamChecker = 
		displayClass.CS$<>8__locals1.teamChecker = fromCharacter
		displayClass.CS$<>8__locals1.teamChecker = 
		displayClass.CS$<>8__locals1.teamChecker = fromCharacter
		displayClass.CS$<>8__locals1.teamChecker = 
		displayClass.CS$<>8__locals1.teamChecker = fromCharacter
		displayClass.CS$<>8__locals1.teamChecker = 
		ProjectM.Team callerTeam = this.callerTeam
		  = this.
		displayClass.callerTeam = callerTeam
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslationFromEntity = this.getTranslationFromEntity
		Unity.Entities.LookupCache m_Cache = this.getTranslationFromEntity.m_Cache
		displayClass. = constant2
		displayClass.getTranslationFromEntity = getTranslationFromEntity
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> getLastTranslation = this.getLastTranslation
		displayClass.getTranslationFromEntity.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getLastTranslation.m_Cache
		displayClass.getLastTranslation = getLastTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter = this.getPlayerCharacter
		displayClass.getLastTranslation.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getPlayerCharacter.m_Cache
		displayClass.getPlayerCharacter = getPlayerCharacter
		displayClass.getPlayerCharacter.m_Cache = m_Cache3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.PlayerTeleportSystem componentSystem, ProjectM.Gameplay.Systems.PlayerTeleportSystem/<>c__DisplayClass2_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PlayerTeleportSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_1& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant10
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000168D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob <>c__DisplayClass_PlayerTeleportJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.PlayerTeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayerTeleportJob>()
		return


