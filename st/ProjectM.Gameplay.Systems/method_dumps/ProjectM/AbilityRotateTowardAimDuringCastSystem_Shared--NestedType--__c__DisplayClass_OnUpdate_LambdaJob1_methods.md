Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RotateTowardsAimDirectionDuringCastActive& moveDuringCastActive)
		ulong local3 = 0
		Unity.Entities.Entity character = moveDuringCastActive.Character

		System.Boolean boolean = .HasComponent(character) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 != False)

		                T item = .Item
		                  = .

		                T item2 = .Item
		                  = .

		                System.Single totalCastTime = .TotalCastTime

		                T item3 = .Item
		                  = .
		                  = .

		                if (item3 != 0)
		                endif
                        
		                Unity.Entities.Entity character2 = moveDuringCastActive.Character

		                System.Boolean boolean5 = .HasComponent(character2) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_1806AD292
                        endif
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant53
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant53
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant53
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant53
		                this._ComponentDataFromEntity_UnitStats_4 = constant45

		                if (boolean5 != False)
                            goto INSN_1806AD120
                        endif
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant54
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant54
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant54
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                this._ComponentDataFromEntity_UnitStats_4 = boolean5
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant55
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant55
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant55
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant55
		                this._ComponentDataFromEntity_UnitStats_4 = constant45

		                if (boolean5 != False)
                            goto INSN_1806AD1B0
                        endif
		                  = boolean5.
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant56
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant56
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant56
		                this._ComponentDataFromEntity_UnitStats_4 = constant45
		                this._ComponentDataFromEntity_UnitStats_4 = boolean5

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                INSN_1806AD292:

		                if ( == 0)
                            goto INSN_1806AD29F
                        endif

		                INSN_1806AD29F:

		                if ( > constant62)
                            goto INSN_1806AD6D8
                        endif

		                System.Single single = .Evaluate()
		                Unity.Mathematics.quaternion initialRotation = moveDuringCastActive.InitialRotation
		                ulong local30 = 0

		                [instruction error - managed method being called is null]
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.
		                  = local26.

		                T item4 = .Item
		                  = .

		                System.Double double = ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared.VectorAngle()
		                ulong local36 = 0

		                if ( != 0)
                            goto INSN_1806AD45F
                        endif

		                if ( != 0)
                            goto INSN_1806AD535
                        endif

		                INSN_1806AD45F:
		                System.Single local38 =  * 0.017453292
		                System.Single local39 = local3 * 0.017453292

		                if (local3 == 0)
                            goto INSN_1806AD4D4
                        endif

		                if (local3 == 1)
                            goto INSN_1806AD4BB
                        endif

		                if (local3 != 2)
                            goto INSN_1806AD4EF
                        endif
		                ulong local40 = 0

		                if (local40 != 0)
                            goto INSN_1806AD4D7
                        endif

		                INSN_1806AD4BB:

		                INSN_1806AD4D4:

		                INSN_1806AD4D7:
		                local39 = local38
		                local38 = local39

		                System.Single single2 = Unity.Mathematics.math.clamp(local36, local39, local38) //(Single x, Single a, Single b)
		                local38 = single2

		                INSN_1806AD4EF:

		                .set_Item()

		                INSN_1806AD535:

		                T item5 = .Item
		                Unity.Mathematics.quaternion initialRotation2 = moveDuringCastActive.InitialRotation
		                  = .
		                  = .
		                  = .
		                  = .

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.RotateY()

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.math.mul()

		                [instruction error - managed method being called is null]
		                ulong local55 = 0
		                  = quaternion2.

		                .SetAllAimPositions()
		                Unity.Entities.Entity character3 = moveDuringCastActive.Character

		                .set_Item(character3, local55) //(Entity entity, T value)
		            else

		                ProjectM.Shared.DestroyUtility.Destroy()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/<>c__DisplayClass4_0& displayClass)
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.curveMap = curveMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/<>c__DisplayClass4_0& displayClass)
		ProjectM.CurveCollection curveMap = this.curveMap
		displayClass.serverTime = constant1
		displayClass.curveMap = curveMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RotateTowardsAimDirectionDuringCastActive rotateTowardsAimDirectionDuringCastActive = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared componentSystem, ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityRotateTowardAimDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_TargetDirection_0 = constant17
		this._ComponentDataFromEntity_TargetDirection_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityState_1 = constant20
		this._ComponentDataFromEntity_AbilityState_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RotateTowardsAimDirectionDuringCastData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.RotateTowardsAimDirectionDuringCastData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_RotateTowardsAimDirectionDuringCastData_2 = constant24
		this._ComponentDataFromEntity_RotateTowardsAimDirectionDuringCastData_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastTimeData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityCastTimeData>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AbilityCastTimeData_3 = constant28
		this._ComponentDataFromEntity_AbilityCastTimeData_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_UnitStats_4 = constant32
		this._ComponentDataFromEntity_UnitStats_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_EntityInput_5 = constant36
		this._ComponentDataFromEntity_EntityInput_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity7 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Translation_6 = constant38
		this._ComponentDataFromEntity_Translation_6.m_Cache = m_Cache7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00000178$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


