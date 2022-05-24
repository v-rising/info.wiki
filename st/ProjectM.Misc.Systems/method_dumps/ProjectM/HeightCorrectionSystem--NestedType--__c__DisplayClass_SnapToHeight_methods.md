Type: <>c__DisplayClass_SnapToHeight


	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.Height& height)

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean == False)

		    System.Boolean boolean2 = this.HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean3 != False)
                    goto INSN_180ABCF52
                endif
		    endif
            
		    System.Single value = height.Value
		    translation. = value
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight
	System.Void ReadFromDisplayClass(ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Height height = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight
	System.Void ScheduleTimeInitialize(ProjectM.HeightCorrectionSystem componentSystem, ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HeightCorrectionSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanFly> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CanFly>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CanFly_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()


