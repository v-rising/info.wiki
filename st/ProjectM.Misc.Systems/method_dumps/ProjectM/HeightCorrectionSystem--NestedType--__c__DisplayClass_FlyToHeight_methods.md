Type: <>c__DisplayClass_FlyToHeight


	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.FallToHeight& fallToHeight, ProjectM.CanFly& canFly, ProjectM.Height& height)

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean2 == False)

		    System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		    if (boolean3 != False)

		        T item = .Item
		          = .

		        if (item != 0)
		        else
		            ulong local12 = 0

		            if ( == local12)
		                  = translation.

		                if ( <= )

		                    if ( > )
		                        translation. = 
		                    else
		                        System.Int64 local14 = 0x38000000

		                        if (fallToHeight.IsGrounded != local12)
		                            Unity.Mathematics.half fallSnapDistance = fallToHeight.FallSnapDistance
		                            System.UInt16 local16 = fallSnapDistance.value
		                            local14 += local16

		                            if ( > )
		                                translation. = 
		                            else
		                                Unity.Mathematics.half gravity = fallToHeight.Gravity
		                                System.UInt16 local18 = gravity.value
		                                fallToHeight.IsGrounded = local12
		                                local14 += local18
		                                fallToHeight.Speed = 
		                                  = translation.

		                                System.Single single = Unity.Mathematics.math.max()
		                                translation. = single
		                            endif
                                    
		                        else
		                              = translation.

		                            System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		                            if (height <= )

		                                [instruction error - managed method being called is null]
		                                  = translation.

		                                System.Single height2 = ProjectM.Physics.Raycasting.GetHeight()

		                                if (height2 <= 50)
                                            goto INSN_180AAFBC4
                                        endif

		                                [instruction error - managed method being called is null]
		                            else
		                            endif
                                    
		                              = translation.

		                            if (constant19 > )
                                        goto INSN_180AAFD0D
                                    endif

		                            if ( <= constant19)
                                        goto INSN_180AAFE2E
                                    endif
		                            ulong local28 = 0

		                            if (constant32 <= local28)
                                        goto INSN_180AAFC00
                                    endif
		                            fallToHeight.Speed = local12
		                              = translation.

		                            INSN_180AAFC00:
		                            Unity.Mathematics.half fallSnapDistance2 = fallToHeight.FallSnapDistance
		                            System.UInt16 local30 = fallSnapDistance2.value
		                            System.Int64 local32 = 0x38000000
		                            local32 += local30

		                            if (constant32 > )
                                        goto INSN_180AAFC78
                                    endif
		                            translation. = 

		                            INSN_180AAFC78:

		                            System.Single single2 = Unity.Mathematics.math.clamp()
		                            System.Single deltaTime = this.deltaTime
		                            fallToHeight.IsGrounded = local12
		                            fallToHeight.Speed = constant36
		                            ProjectM.CurveCollection curveMap = this.curveMap
		                            deltaTime = single2

		                            System.Single single3 = local30.Evaluate(deltaTime, curveMap) //(Single t, CurveCollection curveCollection)
		                            fallToHeight.Speed = single3
		                              = translation.

		                            System.Single single4 = Unity.Mathematics.math.min(single3, deltaTime) //(Single x, Single y)

		                            INSN_180AAFD0D:
		                            ulong local43 = 0

		                            if (local43 <= constant38)
                                        goto INSN_180AAFD17
                                    endif
		                            fallToHeight.Speed = local12

		                            INSN_180AAFD17:

		                            if (fallToHeight.IsGrounded == local12)
                                        goto INSN_180AAFD9A
                                    endif
		                            Unity.Mathematics.half fallSnapDistance3 = fallToHeight.FallSnapDistance
		                              = translation.
		                            System.UInt16 local45 = fallSnapDistance3.value
		                            local30 = local45
		                            System.Int64 local47 = 0x38000000
		                            local47 += local45

		                            if (single4 <= deltaTime)
                                        goto INSN_180AAFD9A
                                    endif
		                            translation. = 

		                            INSN_180AAFD9A:
		                              = translation.
		                            ulong local49 = 0

		                            System.Single single5 = Unity.Mathematics.math.clamp(single4, local49, 1) //(Single x, Single a, Single b)
		                            fallToHeight.IsGrounded = local12
		                            single5 = local51
		                            fallToHeight.Speed = single5
		                            ProjectM.CurveCollection curveMap2 = this.curveMap

		                            System.Single single6 = local30.Evaluate(single5, curveMap2) //(Single t, CurveCollection curveCollection)
		                            fallToHeight.Speed = single6
		                              = translation.

		                            System.Single single7 = Unity.Mathematics.math.max(single6, single5) //(Single x, Single y)
		                            translation. = single7

		                            INSN_180AAFE2E:
		                              = translation.
		                        endif
                                
		                        fallToHeight.IsGrounded = True
		                        fallToHeight.Speed = local12
		                    endif
                            
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight
	System.Void ReadFromDisplayClass(ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		this. = collisionWorld
		  = displayClass.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		System.Single deltaTime = displayClass.deltaTime
		il2cppMethodInfo. = collisionWorld
		this.deltaTime = deltaTime
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		il2cppMethodInfo. = broadphase
		this.curveMap = curveMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.FallToHeight> runtime_fallToHeight = runtimes.runtime_fallToHeight
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.FallToHeight fallToHeight = .For(local5) //(Int32 i)

		    ProjectM.CanFly canFly = .For(local5) //(Int32 i)

		    ProjectM.Height height = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight
	System.Void ScheduleTimeInitialize(ProjectM.HeightCorrectionSystem componentSystem, ProjectM.HeightCorrectionSystem/<>c__DisplayClass8_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem) //(HeightCorrectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffs> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.JumpFromCliffs>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffs_0 = constant10
		this._ComponentDataFromEntity_JumpFromCliffs_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()


