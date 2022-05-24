Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ModifyRotation& modifyRotation, ProjectM.EntityOwner& entityOwner)
		System.Int32 80 = 80

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		endif
        

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_1806B0123
        endif

		T item2 = .Item
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = 
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = 
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = 
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		this._ComponentDataFromEntity_EntityInput_1 = constant49
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant49
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant49
		  = .
		this._ComponentDataFromEntity_EntityInput_1 = constant48

		T item3 = .Item
		  = .

		T item4 = .Item
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 != False)
            goto INSN_1806AF1B6
        endif

		System.Boolean boolean4 = .TryGetAimDirectionPlane()

		INSN_1806AF1B6:
		ulong local18 = 0
		  =  * .
		  =  * .
		  =  * .

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_1806AF339
        endif

		ProjectM.LifeTime item5 = .Item

		INSN_1806AF339:

		System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1806AF36E
        endif

		ProjectM.Age item6 = .Item

		INSN_1806AF36E:
		ProjectM.MinMaxValue local32 =  * modifyRotation.ActiveTimeline
		System.Single local34 =  * modifyRotation.ActiveTimeline.MaxPadding

		[instruction error - managed method being called is null]

		if (item6 != 0)
            goto INSN_1806AF3B3
        endif

		if (0x3F800000 <= 0x3F800000)
            goto INSN_1806AF3B7
        endif

		INSN_1806AF3B3:

		INSN_1806AF3B7:

		[instruction error - managed method being called is null]

		if (item6 != 0)
            goto INSN_1806AF3CC
        endif

		if (local18 <= 0x3F800000)
            goto INSN_1806AF3D0
        endif

		INSN_1806AF3CC:
		ulong local36 = 0

		INSN_1806AF3D0:

		if (constant83 == 1)
            goto INSN_1806AF437
        endif

		if (constant83 != 0)
            goto INSN_1806AF483
        endif

		if (modifyRotation.Curve == constant83)
            goto INSN_1806AF42C
        endif
		ProjectM.CurveCollection curveMap = this.curveMap

		System.Single single = .Evaluate(local36, curveMap) //(Single t, CurveCollection curveCollection)

		if (modifyRotation.UseZeroAsDefaultForCurveRotation != False)
            goto INSN_1806AF41D
        endif

		INSN_1806AF41D:

		INSN_1806AF42C:

		INSN_1806AF437:

		if (modifyRotation.Curve == 0)
            goto INSN_1806AF480
        endif
		ProjectM.CurveCollection curveMap2 = this.curveMap

		System.Single single2 = .Evaluate(local36, curveMap2) //(Single t, CurveCollection curveCollection)

		if (modifyRotation.UseZeroAsDefaultForCurveRotation != False)
            goto INSN_1806AF471
        endif

		INSN_1806AF471:

		INSN_1806AF480:

		INSN_1806AF483:

		if (modifyRotation.TargetDirectionType != 1)
            goto INSN_1806AF5F4
        endif
		  = modifyRotation.

		if (constant83 != 0)
            goto INSN_1806AF54E
        endif

		if (modifyRotation.SnapToDirection == constant83)
            goto INSN_1806AF54E
        endif

		if (0x3F800000 > local18)
            goto INSN_1806AF4E6
        endif

		INSN_1806AF4E6:

		..ctor()

		T value = .Value
		  = .

		INSN_1806AF54E:

		if (value > local18)
            goto INSN_1806AF5DC
        endif

		if (value == 0)
            goto INSN_1806AF5DC
        endif

		T value2 = .Value
		  = .

		[instruction error - managed method being called is null]
		  = .

		INSN_1806AF5DC:

		INSN_1806AF5F4:
		ProjectM.TargetDirectionType targetDirectionType = modifyRotation.TargetDirectionType

		if (targetDirectionType == 0)
            goto INSN_1806AF624
        endif

		if (targetDirectionType != 2)
            goto INSN_1806AF636
        endif

		INSN_1806AF624:
		System.Single value3 = modifyRotation.Value

		if (targetDirectionType != 2)
            goto INSN_1806AF636
        endif

		INSN_1806AF636:

		if (targetDirectionType != 3)
            goto INSN_1806AF6F4
        endif

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		System.Single single3 = float3.z
		ProjectM.TargetDirectionType targetDirectionType2 = modifyRotation.TargetDirectionType

		INSN_1806AF6F4:

		if (targetDirectionType2 != 4)
            goto INSN_1806AF7BE
        endif

		System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		if (boolean7 == False)
            goto INSN_1806AF7BE
        endif

		T item7 = .Item

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean boolean8 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1806AF7BE
        endif

		T item8 = .Item
		  = .

		INSN_1806AF7BE:

		if (modifyRotation.TargetDirectionType != 6)
            goto INSN_1806AF8F6
        endif

		System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		if (boolean9 == False)
            goto INSN_1806AF8F6
        endif

		T item9 = .Item
		  = .

		System.Boolean boolean10 = .HasComponent()

		if (boolean10 == False)
            goto INSN_1806AF8F6
        endif

		T item10 = .Item
		  = .

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		System.Single single4 = float32.z

		INSN_1806AF8F6:

		if (modifyRotation.TargetDirectionType != 7)
            goto INSN_1806AFA2D
        endif

		System.Boolean boolean11 = .HasComponent(entity) //(Entity entity)

		if (boolean11 == False)
            goto INSN_1806AFA2D
        endif

		T item11 = .Item

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		System.Boolean boolean12 = .HasComponent(syncedEntityOrNull2) //(Entity entity)

		if (boolean12 == False)
            goto INSN_1806AFA2D
        endif

		T item12 = .Item

		[instruction error - managed method being called is null]
		  = local90.

		INSN_1806AFA2D:

		if (modifyRotation.TargetDirectionType != 8)
            goto INSN_1806AFB53
        endif

		System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		if (boolean13 == False)
            goto INSN_1806AFB53
        endif

		T item13 = .Item
		  = .

		System.Boolean boolean14 = .HasComponent()

		if (boolean14 == False)
            goto INSN_1806AFB53
        endif

		T item14 = .Item

		[instruction error - managed method being called is null]
		  = local98.

		INSN_1806AFB53:

		if (modifyRotation.TargetDirectionType != 9)
            goto INSN_1806AFC78
        endif

		System.Boolean boolean15 = .HasComponent(entity) //(Entity entity)

		if (boolean15 == False)
            goto INSN_1806AFC78
        endif

		ProjectM.EntityOwner item15 = .Item

		System.Boolean boolean16 = .HasComponent()

		if (boolean16 == False)
            goto INSN_1806AFC78
        endif

		T item16 = .Item
		  = .

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		System.Single single5 = float33.z

		INSN_1806AFC78:

		if ( == 0)
            goto INSN_1806AFD99
        endif

		T value4 = .Value
		  = .

		[instruction error - managed method being called is null]
		  = .

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.EulerXYZ()

		[instruction error - managed method being called is null]
		  = quaternion.

		INSN_1806AFD99:

		if (modifyRotation.TargetDirectionType != 5)
            goto INSN_1806AFE30
        endif

		System.Boolean boolean17 = .HasComponent(entity) //(Entity entity)

		if (boolean17 == False)
            goto INSN_1806AFE30
        endif

		T item17 = .Item

		[instruction error - managed method being called is null]
		  = .

		INSN_1806AFE30:

		if ( != 0)
            goto INSN_1806AFE75
        endif

		if (modifyRotation.SnapToDirection == False)
            goto INSN_1806AFE75
        endif

		..ctor()

		INSN_1806AFE75:

		[instruction error - managed method being called is null]
		  = local123.
		ulong local130 = 0

		..ctor()
		modifyRotation.PreviousTargetDirection = local130

		Unity.Entities.DynamicBuffer`1<T> item18 = .Item

		T value5 = .Value
		  = .

		T value6 = .Value
		  = .

		Unity.Mathematics.float3 float34 = Unity.Mathematics.math.normalizesafe()
		System.Single single6 = float34.z

		.Set()

		.set_Item()

		INSN_1806B0123:
		ulong local142 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (single6 == 0)
            goto INSN_1806B0158
        endif

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_1806B0158:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		  = displayClass.
		this.commandBuffer = commandBuffer
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		this.curveMap = curveMap
		Unity.Entities.BufferFromEntity`1<ProjectM.Float3ModificationBuffer> getForcedDirectionModification = displayClass.getForcedDirectionModification
		this.getForcedDirectionModification = getForcedDirectionModification
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.commandBuffer = constant1
		ProjectM.CurveCollection curveMap = this.curveMap
		displayClass.curveMap = curveMap
		Unity.Entities.BufferFromEntity`1<ProjectM.Float3ModificationBuffer> getForcedDirectionModification = this.getForcedDirectionModification
		displayClass.getForcedDirectionModification = getForcedDirectionModification
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ModifyRotation modifyRotation = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyRotationDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyRotationDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buff_0 = constant22
		this._ComponentDataFromEntity_Buff_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityInput_1 = constant26
		this._ComponentDataFromEntity_EntityInput_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant29
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_TargetDirection_3 = constant33
		this._ComponentDataFromEntity_TargetDirection_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiMove_Shared> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.AiMove_Shared>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_AiMove_Shared_4 = constant37
		this._ComponentDataFromEntity_AiMove_Shared_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_LifeTime_5 = constant41
		this._ComponentDataFromEntity_LifeTime_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Age> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Age>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Age_6 = constant45
		this._ComponentDataFromEntity_Age_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityTarget> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.AbilityTarget>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_AbilityTarget_7 = constant49
		this._ComponentDataFromEntity_AbilityTarget_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_SpellTarget_8 = constant50
		this._ComponentDataFromEntity_SpellTarget_8.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity10 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_Rotation_9 = constant57
		this._ComponentDataFromEntity_Rotation_9.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		this._ComponentDataFromEntity_EntityOwner_10 = constant59
		this._ComponentDataFromEntity_EntityOwner_10.m_Cache = m_Cache11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_000000ED$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


