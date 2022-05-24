Type: <>c__DisplayClass_TravelToTargetJob


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TravelToTarget& travelToTarget, ProjectM.LifeTime& buffLifeTime, ProjectM.Buff& buff, ProjectM.Age& age)

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean boolean = .HasComponent(syncedEntityOrNull) //(Entity entity)
		ulong local9 = 0

		System.Boolean boolean2 = .HasComponent(local9) //(Entity entity)

		if (boolean2 != False)

		    System.Boolean boolean3 = .HasComponent(local9) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Transforms.Rotation item = .Item
		          = item.

		        Unity.Transforms.Rotation item2 = .Item
		        ulong local14 = 0
		        System.Single single = travelToTarget.EndPositionTarget.z

		        T item3 = .Item
		          = .

		        T item4 = .Item

		        if (travelToTarget.OffsetType == 3)

		            if (travelToTarget.OffsetType != 3)
                        goto INSN_180728CAA
                    endif

		            if (travelToTarget.OffsetType != 3)
                        goto INSN_180728CAA
                    endif

		            if (travelToTarget.OffsetType != 3)
                        goto INSN_180728CAA
                    endif
		        endif
                
		        travelToTarget.EndPositionTarget.z = single

		        INSN_180728CAA:
		        System.Single travelSpeedBasedOnDistance = travelToTarget.TravelSpeedBasedOnDistance
		        System.Single single2 = travelToTarget.EndPositionTarget.z
		        travelToTarget.TargetRotation = constant48

		        if (travelSpeedBasedOnDistance <= local14)
                    goto INSN_180728D28
                endif

		        if (travelSpeedBasedOnDistance != local14)
                    goto INSN_180728D28
                endif

		        System.Single single3 = UnityEngine.Vector2.Distance()
		        travelToTarget.BuffLifetime = single3
		        buffLifeTime.Duration = single3

		        INSN_180728D28:

		        if ( != 0)
                    goto INSN_180728D6A
                endif
		        ulong local28 = 0

		        ..ctor()
		        travelToTarget.StartPosition = local28

		        INSN_180728D6A:
		        Unity.Mathematics.quaternion startRotation = travelToTarget.StartRotation

		        [instruction error - managed method being called is null]

		        UnityEngine.Vector3 down = UnityEngine.Vector3.down
		        System.Single single4 = down.z

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		        System.Boolean boolean4 = UnityEngine.Quaternion.op_Equality()

		        if (boolean4 == False)
                    goto INSN_180728E19
                endif

		        T item5 = .Item
		        travelToTarget.StartRotation = constant73

		        INSN_180728E19:

		        T value = .Value
		        ProjectM.TravelToTargetOffsetType offsetType = travelToTarget.OffsetType
		          = .

		        if (offsetType == 2)
                    goto INSN_18072901A
                endif

		        if (offsetType == 1)
                    goto INSN_180728F3F
                endif

		        if (value == 0)
                    goto INSN_180729113
                endif

		        T item6 = .Item
		          = .

		        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.forward()
		        System.Single single5 = float3.z

		        INSN_180728F3F:
		        Unity.Mathematics.quaternion startRotation2 = travelToTarget.StartRotation

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.Single single6 = travelToTarget.Evaluate()
		        ulong local58 = 0

		        System.Single single7 = Unity.Mathematics.math.clamp(single6, local58, 0x3F800000) //(Single x, Single a, Single b)

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()

		        [instruction error - managed method being called is null]

		        INSN_18072901A:

		        Unity.Mathematics.float3 float32 = Unity.Mathematics.math.forward()
		        System.Single single8 = float32.z

		        Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		        System.Single single9 = float33.z

		        Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.LookRotationSafe()

		        INSN_180729113:
		        System.Single single10 = travelToTarget.Offset.z

		        [instruction error - managed method being called is null]
		          = single10.

		        if (travelToTarget.UseVisualOffset != False)
                    goto INSN_18072919E
                endif

		        INSN_18072919E:

		        if (travelToTarget.UseVisualOffset == False)
                    goto INSN_1807291D6
                endif

		        INSN_1807291D6:

		        if (travelToTarget.FetchLocationFirstFrame == False)
                    goto INSN_180729216
                endif

		        if (travelToTarget.FetchLocationFirstFrame != False)
                    goto INSN_180729200
                endif

		        if (travelToTarget.FetchLocationFirstFrame != False)
                    goto INSN_180729200
                endif
		        travelToTarget.TargetStartPosition.z = single2

		        INSN_180729200:
		        System.Single single11 = travelToTarget.TargetStartPosition.z

		        INSN_180729216:

		        System.Single single12 = travelToTarget.Evaluate()

		        [instruction error - managed method being called is null]

		        if (single10 != 0)
                    goto INSN_180729252
                endif

		        if (single12 <= 0x3F800000)
                    goto INSN_180729256
                endif

		        INSN_180729252:

		        INSN_180729256:

		        [instruction error - managed method being called is null]

		        if (single10 != 0)
                    goto INSN_180729273
                endif

		        if (local14 <= 0x3F800000)
                    goto INSN_180729276
                endif

		        INSN_180729273:

		        INSN_180729276:

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_180729308
                endif

		        ProjectM.PrefabGUID item7 = .Item
		        System.Int32 local95 = item7.GuidHash

		        INSN_180729308:

		        ProjectM.DebugHelper.LogIfNaN()
		        ulong local99 = 0
		        System.Int32 8 = 8

		        ProjectM.DebugHelper.LogIfNaN()
		        System.Int32 6 = 6

		        ProjectM.DebugHelper.LogIfNaN()
		        ulong local101 = 0

		        if (constant149 > 0x7F800000)
                    goto INSN_180729433
                endif

		        if (local103 != 0)
                    goto INSN_180729433
                endif

		        if (6 > 0x7F800000)
                    goto INSN_180729433
                endif

		        INSN_180729433:
		        System.Int32 local104 = entity.Index

		        .set_Item()

		        .set_Item()

		        .set_Item()

		        if (travelToTarget.UseVisualOffset == local99)
                    goto INSN_180729522
                endif

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_180729522
                endif

		        ProjectM.Hybrid.HybridModelOffset item8 = .Item

		        .set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob
	System.Void ReadFromDisplayClass(ProjectM.TravelToTargetSystem/<>c__DisplayClass3_0& displayClass)
		ProjectM.CurveCollection curveMap = displayClass.curveMap
		System.Boolean isServer = displayClass.isServer
		this.isServer = isServer
		this.curveMap = curveMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LifeTime> runtime_buffLifeTime = runtimes.runtime_buffLifeTime
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TravelToTarget travelToTarget = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob
	System.Void ScheduleTimeInitialize(ProjectM.TravelToTargetSystem componentSystem, ProjectM.TravelToTargetSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TravelToTargetSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant14
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant17
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LastTranslation_2 = constant21
		this._ComponentDataFromEntity_LastTranslation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_3 = constant24
		this._ComponentDataFromEntity_PrefabGUID_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelOffset> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelOffset>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_HybridModelOffset_4 = constant26
		this._ComponentDataFromEntity_HybridModelOffset_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()


