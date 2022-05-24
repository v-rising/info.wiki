Type: <>c__DisplayClass_UpdateSeekDistance


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance
	System.Void OriginalLambdaBody(ProjectM.AiMove_Server& aiMoveServer, ProjectM.AiMove_Shared& aiMoveShared, Unity.Transforms.Translation& translation)
		ProjectM.AiTargettingMode targettingMode = aiMoveServer.TargettingMode

		if (targettingMode == constant1)
		      = this.

		    System.Boolean boolean = ProjectM.AiMoveSystem_Server.TryGetTargetPositionFromPositionOrEntity()
		      = translation.
		    ProjectM.AiMovePattern movePattern = aiMoveServer.MovePattern

		    if (movePattern != constant6)

		        if (movePattern == constant7)
		        endif
                
		        System.Single maxDistance = aiMoveServer.MaxDistance

		        if (local5 <= maxDistance)
		            System.Single minDistance = aiMoveServer.MinDistance

		            if (minDistance <= local5)
                        goto INSN_18470C2AD
                    endif
		            aiMoveServer.SeekOutwards = True
		            aiMoveServer.IsSeekingGoalPosition = True
		            return
		        endif
                
		        aiMoveServer.SeekOutwards = False
		        aiMoveServer.IsSeekingGoalPosition = True
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance
	System.Void ReadFromDisplayClass(ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AiMove_Server aiMove_Server = runtimes.For(local5) //(Int32 i)

		    ProjectM.AiMove_Shared aiMove_Shared = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(aiMove_Server, aiMove_Shared, translation) //(AiMove_Server& aiMoveServer, AiMove_Shared& aiMoveShared, Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance
	System.Void ScheduleTimeInitialize(ProjectM.AiMoveSystem_Server componentSystem, ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiMoveSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return


