Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.InputCommandState& inputCommandState)
		Unity.Entities.Entity controllerEntity = inputCommandState.ControllerEntity
		ulong local3 = 0

		System.Boolean boolean = .HasComponent(controllerEntity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    System.Boolean boolean2 = .TryGetSyncedEntity(local3) //(Entity& entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = this.HasComponent(local3) //(Entity entity)

		        if (boolean3 != False)

		            T item2 = .Item
		              = .
		            inputCommandState. = 0
		        endif
                

		        System.Boolean boolean4 = .HasComponent(local3) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1846805BF
                endif

		        T item3 = .Item
		        inputCommandState.Rotation = constant33

		        INSN_1846805BF:

		        System.Boolean boolean5 = .HasComponent(local3) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_184680601
                endif

		        T item4 = .Item
		          = .
		        inputCommandState. = item4

		        INSN_184680601:

		        System.Boolean boolean6 = .HasComponent(local3) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_184680643
                endif

		        T item5 = .Item
		          = .
		        inputCommandState. = item5
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.InputCommandStateCopySystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> translationData = displayClass.translationData
		Unity.Entities.LookupCache m_Cache = displayClass.translationData.m_Cache
		this.translationData = translationData
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> rotationData = displayClass.rotationData
		this. = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.rotationData.m_Cache
		this.rotationData = rotationData
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> velocityData = displayClass.velocityData
		this.rotationData.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.velocityData.m_Cache
		this.velocityData = velocityData
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> lastTranslationData = displayClass.lastTranslationData
		this.velocityData.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.lastTranslationData.m_Cache
		this.lastTranslationData = lastTranslationData
		this.lastTranslationData.m_Cache = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.InputCommandState inputCommandState = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputCommandStateCopySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.InputCommandStateCopySystem componentSystem, ProjectM.InputCommandStateCopySystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InputCommandStateCopySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Controller>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Controller_0 = constant10
		this._ComponentDataFromEntity_Controller_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()


