Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.CharacterRespawnEvent& respawn, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean boolean = .HasComponent<ProjectM.RespawnCharacter>(character) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		    Unity.Entities.Entity character2 = fromCharacter.Character

		    System.Boolean boolean2 = .HasComponent<ProjectM.Dead>(character2) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        ProjectM.RespawnCharacter componentData = .GetComponentData<ProjectM.RespawnCharacter>()
		        System.Int32 version = componentData.FadeEntity.Version
		        System.Single minTimeToRespawn = componentData.MinTimeToRespawn
		        System.Single minTimeToRespawn2 = componentData.MinTimeToRespawn

		        if (componentData == 0)

		            if (constant25 != 0)

		                if (constant25 != 3)
		                else
		                endif
                        

		                if (constant25 == 0)
                            goto INSN_180642BE2
                        endif

		                if (constant25 != 3)
                            goto INSN_180642BE6
                        endif

		                INSN_180642BE2:
		                ProjectM.Network.NetworkId spawnLocationIcon = respawn.SpawnLocationIcon

		                INSN_180642BE6:

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                .SetComponentData<ProjectM.RespawnCharacter>()
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RespawnCharacterSystem/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RespawnCharacterSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.CharacterRespawnEvent characterRespawnEvent = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RespawnCharacterSystem componentSystem, ProjectM.RespawnCharacterSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RespawnCharacterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


