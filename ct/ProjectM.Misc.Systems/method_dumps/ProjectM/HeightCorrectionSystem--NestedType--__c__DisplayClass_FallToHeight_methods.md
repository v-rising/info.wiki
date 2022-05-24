Type: <>c__DisplayClass_FallToHeight


	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.FallToHeight& fallToHeight, ProjectM.Height& height)

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item
		          = .

		        if (item != 0)
		        else
		              = translation.

		            if ( <= )

		                if ( > )
		                    translation. = 
		                else
		                    System.Int64 local10 = 0x38000000

		                    if (fallToHeight.IsGrounded != False)
		                        Unity.Mathematics.half fallSnapDistance = fallToHeight.FallSnapDistance
		                        System.UInt16 local12 = fallSnapDistance.value
		                        local10 += local12

		                        if (fallSnapDistance > )
		                            translation. = 
		                        else
		                            Unity.Mathematics.half gravity = fallToHeight.Gravity
		                            System.UInt16 local14 = gravity.value
		                            fallToHeight.IsGrounded = False
		                            local10 += local14
		                              =  * .
		                            fallToHeight.Speed = constant20
		                              = translation.

		                            [instruction error - managed method being called is null]

		                            if (local14 == constant21)

		                                if ( > )
		                                endif
                                        
		                            endif
                                    
		                            translation. = 
		                        endif
                                

		                        if ( != null)
                                    goto INSN_1821DC522
                                endif
		                        fallToHeight.IsGrounded = True
		                    endif
                            
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight
	System.Void ReadFromDisplayClass(ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.FallToHeight> runtime_fallToHeight = runtimes.runtime_fallToHeight
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.FallToHeight fallToHeight = .For(local5) //(Int32 i)

		    ProjectM.Height height = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight
	System.Void ScheduleTimeInitialize(ProjectM.HeightCorrectionSystem componentSystem, ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HeightCorrectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_0 = constant10
		this._ComponentDataFromEntity_JumpFromCliffs_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()


