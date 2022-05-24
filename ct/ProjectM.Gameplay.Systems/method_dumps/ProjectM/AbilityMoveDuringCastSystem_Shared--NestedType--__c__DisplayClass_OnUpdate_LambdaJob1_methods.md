Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MoveDuringCastActive& moveDuringCastActive)
		System.Int32 120 = 120
		System.Int32 120 = 120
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
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                if (item3 != 0)
		                endif
                        
		                Unity.Entities.Entity character2 = moveDuringCastActive.Character

		                System.Boolean boolean5 = .HasComponent(character2) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_181BDFA52
                        endif
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant60
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant60
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant60
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant60
		                this._ComponentDataFromEntity_UnitStats_4 = constant52

		                if (boolean5 != False)
                            goto INSN_181BDF8E0
                        endif
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant61
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant61
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant61
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                this._ComponentDataFromEntity_UnitStats_4 = boolean5
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant62
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant62
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant62
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant62
		                this._ComponentDataFromEntity_UnitStats_4 = constant52

		                if (boolean5 != False)
                            goto INSN_181BDF970
                        endif
		                  = boolean5.
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant63
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant63
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                  = boolean5.
		                this._ComponentDataFromEntity_UnitStats_4 = constant63
		                this._ComponentDataFromEntity_UnitStats_4 = constant52
		                this._ComponentDataFromEntity_UnitStats_4 = boolean5

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                INSN_181BDFA52:

		                if (boolean5 == False)
                            goto INSN_181BDFA63
                        endif

		                INSN_181BDFA63:

		                if ( > totalCastTime)
                            goto INSN_181BE01CB
                        endif
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.
		                  = boolean5.

		                T item4 = .Item
		                  = .
		                  = .
		                  = .
		                  = .

		                T item5 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                [instruction error - managed method being called is null]

		                if (item5 == 0)
                            goto INSN_181BDFC83
                        endif

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item
		                Unity.Entities.Entity character3 = moveDuringCastActive.Character

		                ProjectM.ModificationId modificationId = character3.ApplyModification()
		                moveDuringCastActive.CanMoveModificationId = modificationId

		                INSN_181BDFC83:

		                if (modificationId == 0)
                            goto INSN_181BDFD7D
                        endif

		                if (modificationId == 0)
                            goto INSN_181BE0171
                        endif

		                [instruction error - managed method being called is null]
		                  = modificationId.

		                [instruction error - managed method being called is null]
		                  = modificationId.

		                System.Single single = UnityEngine.Vector3.Angle()

		                if (single <= 90)
                            goto INSN_181BDFD6B
                        endif
		                ulong local46 = 0

		                INSN_181BDFD6B:

		                INSN_181BDFD7D:

		                if (local46 != 0)
                            goto INSN_181BE0074
                        endif

		                if (local46 == 0)
                            goto INSN_181BDFDAF
                        endif

		                if (local46 <= 0)
                            goto INSN_181BE00E7
                        endif

		                INSN_181BDFDAF:

		                if (local46 == 3)
                            goto INSN_181BDFE8B
                        endif

		                if (local46 == 4)
                            goto INSN_181BDFE85
                        endif

		                T item7 = .Item

		                [instruction error - managed method being called is null]
		                ulong local50 = 0

		                ..ctor()

		                INSN_181BDFE85:

		                INSN_181BDFE8B:

		                ..ctor()

		                [instruction error - managed method being called is null]

		                ..ctor()
		                Unity.Entities.Entity character4 = moveDuringCastActive.Character

		                System.Boolean boolean6 = .HasComponent(character4) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_181BE0045
                        endif
		                Unity.Entities.Entity character5 = moveDuringCastActive.Character

		                T item8 = .Item
		                ProjectM.CurveCollection curveMap = this.curveMap

		                Unity.Mathematics.float3 float3 = .EvaluateModelOffsetCurves()
		                Unity.Entities.Entity character6 = moveDuringCastActive.Character
		                  =  * .

		                .set_Item(character6, character5) //(Entity entity, T value)

		                INSN_181BE0045:

		                INSN_181BE0074:

		                if (modificationId != 1)
                            goto INSN_181BE00E7
                        endif
		                Unity.Entities.Entity character7 = moveDuringCastActive.Character

		                T item9 = .Item
		                  = .

		                System.Boolean boolean7 = .TryGetAimDirectionPlane()

		                if (boolean7 == False)
                            goto INSN_181BE00E7
                        endif

		                if (boolean7 == True)
                            goto INSN_181BE00D2
                        endif

		                if (boolean7 != True)
                            goto INSN_181BE00E7
                        endif

		                INSN_181BE00D2:

		                INSN_181BE00E7:
		                Unity.Entities.Entity character8 = moveDuringCastActive.Character

		                .set_Item(character8, character7) //(Entity entity, T value)

		                INSN_181BE0171:
		                return
		            endif
                    

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_181BE0318
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item10 = .Item
		            Unity.Entities.Entity character9 = moveDuringCastActive.Character

		            T item11 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            System.Boolean boolean8 = .RemoveModification()
		            Unity.Entities.Entity character10 = moveDuringCastActive.Character

		            .set_Item(character10, character9) //(Entity entity, T value)
		        endif
                

		        ProjectM.Shared.DestroyUtility.Destroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		System.Double serverTime = displayClass.serverTime
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.serverTime = serverTime
		this.modificationStruct = modificationStruct
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		this.modificationStruct.ModificationReferences = modificationReferences
		this.curveMap = curveMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.serverTime = constant1
		displayClass.modificationStruct = modificationStruct
		ProjectM.CurveCollection curveMap = this.curveMap
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.curveMap = curveMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.MoveDuringCastActive moveDuringCastActive = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.AbilityMoveDuringCastSystem_Shared componentSystem, ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityMoveDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Movement_0 = constant21
		this._ComponentDataFromEntity_Movement_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityState_1 = constant25
		this._ComponentDataFromEntity_AbilityState_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveDuringCastData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.MoveDuringCastData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_MoveDuringCastData_2 = constant29
		this._ComponentDataFromEntity_MoveDuringCastData_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastTimeData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityCastTimeData>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AbilityCastTimeData_3 = constant33
		this._ComponentDataFromEntity_AbilityCastTimeData_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_UnitStats_4 = constant37
		this._ComponentDataFromEntity_UnitStats_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_EntityInput_5 = constant41
		this._ComponentDataFromEntity_EntityInput_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_TargetDirection_6 = constant44
		this._ComponentDataFromEntity_TargetDirection_6.m_Cache = m_Cache7

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_BoolModificationBuffer_7 = constant48
		this. = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity8 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		this._ComponentDataFromEntity_Rotation_8 = constant49
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_Rotation_8.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelOffset> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelOffset>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_HybridModelOffset_9 = constant55
		this._ComponentDataFromEntity_HybridModelOffset_9.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity10 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_Translation_10 = constant57
		this._ComponentDataFromEntity_Translation_10.m_Cache = m_Cache10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_0000015C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


