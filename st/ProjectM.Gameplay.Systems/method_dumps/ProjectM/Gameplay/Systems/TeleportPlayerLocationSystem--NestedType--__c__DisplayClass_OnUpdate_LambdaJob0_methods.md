Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.TeleportPlayerToLocationDebugEvent& teleportEvent, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            ProjectM.Controller item = .Item

		            ProjectM.Controller item2 = .Item
		            System.Int32 version = item2.PreviouslyControlled.Version

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 != False)

		                T item3 = .Item
		                Unity.Mathematics.float2 position = teleportEvent.Position
		                System.Single single = teleportEvent.Position.y
		                  = .

		                .set_Item()

		                System.Boolean boolean5 = .HasComponent()

		                if (boolean5 != False)

		                    T item4 = .Item

		                    .set_Item()
		                endif
                        

		                System.Boolean boolean6 = .HasComponent()

		                if (boolean6 == False)
                            goto INSN_18071AA6A
                        endif

		                T item5 = .Item

		                .set_Item()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslationFromEntity.m_Cache
		this.networkIdToEntityMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslationFromEntity = displayClass.getTranslationFromEntity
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

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.LookupCache m_Cache = this.getTranslationFromEntity.m_Cache
		displayClass.networkIdToEntityMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslationFromEntity = this.getTranslationFromEntity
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

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.TeleportPlayerToLocationDebugEvent teleportPlayerToLocationDebugEvent = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem componentSystem, ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportPlayerLocationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_User_0 = constant13
		this._ComponentDataFromEntity_User_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Controller>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Controller_1 = constant15
		this._ComponentDataFromEntity_Controller_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000016AD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.TeleportPlayerLocationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


